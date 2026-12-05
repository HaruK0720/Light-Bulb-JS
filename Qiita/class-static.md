# 静的メンバ

今日はクラスの最終問題「静的メンバ」に挑戦！
前回のコードに一工夫するだけ！


<br>

# 問題概要

前回に引き続き、居酒屋でお客さんをクラスに見立てることで店内の情報を管理する。

- すべてのお客さんがソフトドリンクと食事を頼める
- 20歳以上はお酒も頼むことができる
- 20歳未満のお客さんがお酒を頼もうとした場合はその注文は取り消される
- お酒（ビールを含む）を頼んだ場合、以降のすべての食事の注文が200円引きになる
- ビールフェスで注文が相次いだので、ビールの注文の伝票に種類と値段を書かず「0」と記入することにした。値段は500円。

<br>

## 📌 前回と変わったこと、

- 退店したお客さんの番号が与えられること。
- お客さんが退店する場合はそのお客さんの会計を出力すること。
- 勤務時間中に退店した全てのお客さんの会計を出力したのち、勤務時間中に退店した客の人数を出力すること。

<br>

入力例:

    2 3
    20
    30
    1 0
    2 0
    1 A

出力例:

    500
    1

<br>

https://paiza.jp/works/mondai/class_primer/class_primer__static_member

<br><br><br><br><br>

# 🔺OK例：
```js
class MinorCustomer {
    constructor(){
        this.bill = 0;
    }
    getBill(){
        return this.bill;
    }
    orderSoftdrink(price) {
        this.bill += price;
    }
    orderFood(price) {
        this.bill += price;
    }
    orderAlcohol(price = 500) {
        //未成年はお酒禁止
    }
}
    
class AdultCustomer extends MinorCustomer {
    constructor(){
        super();
        this.hasAlcohol = false;
    }
    orderFood(price){
        super.orderFood(price);
        if(this.hasAlcohol) this.bill -= 200;
    }
    orderAlcohol(price = 500){
        this.bill += price;
        this.hasAlcohol = true;
    }
}


const rl = require('readline').createInterface({input:process.stdin});
const lines = [];

rl.on('line', (input) => {
    lines.push(input);
});


rl.on('close', () => {
    const [N, K] = lines[0].split(' ').map(Number);
    const ages = lines.slice(1, N+1).map(Number);
    const orders = lines.slice(N+1);
    
    
    const customers = ages.map(age => age >= 20 ? new AdultCustomer() : new MinorCustomer());
    
    let count = 0;
    
    for (const orderLine of orders){
        const [numStr, category, priceStr] = orderLine.split(' ');
        const num = Number(numStr) - 1;
        const price = Number(priceStr);
        
        const customer = customers[num];
        
        if (category === '0'){
            customer.orderAlcohol();
        }
        else if (category === 'A'){
            console.log(customer.getBill());
            count++;
        }
        else if (category === 'softdrink'){
            customer.orderSoftdrink(price);
        }
        else if (category === 'food'){
            customer.orderFood(price);
        }
        else if(category === 'alcohol'){
            customer.orderAlcohol(price);
        }
    }
    
    console.log(count);
});
```
  

`count`変数と条件分岐で退店時の処理を追加。

<br><br><br><br><br>

# ✨OKコード例（一部）：静的メンバ

退店者数はグローバル変数で管理することできるが、お客さんに関する情報なので、クラスの中で管理するのが良さそうだ。

そこでクラスの静的メンバを使う！

※コードが長いので要点のみ。基本のコードは昨日の記事で🙏
<br><br>

## ① クラスに static 変数を追加
```js
class MinorCustomer {
  static leaveCount = 0; // ✅ 店全体で共有する退店人数を追加
  ...
}
```

<br><br>


## ② 退店処理用のメソッドを追加
```js
class MinorCustomer {
  ...
  leave() {
    console.log(this.getBill());
    MinorCustomer.leaveCount++; // ✅ static変数を +1
  }
}
```

<br><br>

## ③ AdultCustomer は親クラスから leave をそのまま使えるので追加不要
```js
// AdultCustomer は変更なし
```

<br><br>

## ④ ループで「退店」の判定時に leave を呼ぶ
```js
for (const orderLine of orders) {
  ...
  if (category === 'A') {
    customer.leave(); // ✅ leave メソッドで会計出力とカウント
  }
  ...
}
```

<br><br>


## ⑤ 最後に static 変数を出力する
```js
console.log(MinorCustomer.leaveCount); // ✅ static 変数から退店人数を出力
```
  
<br><br>

## 🔍 まとめ

✔️ 追加したのは `static leaveCount` と `leave()` メソッド
✔️ カウントはクラス全体で一元管理
✔️ 退店ロジックをクラス内部に閉じた


<br><br><br><br>

# 📌 静的メンバとは？

- クラスに属するプロパティやメソッド
- インスタンス（`new` で作ったオブジェクト）ではなく、クラスそのものに属する
- `static` キーワードで宣言する

<br><br>

## ✏️ 基本構文
```js
class MyClass {
  static staticProperty = 'I am static!'; // 静的メンバ

  static staticMethod() {
    console.log('I am static method!');
  }

  instanceMethod() {
    console.log('I am instance method!');
  }
}

console.log(MyClass.staticProperty); // OK
MyClass.staticMethod();              // OK

const obj = new MyClass();
console.log(obj.staticProperty);     // ❌ undefined
obj.staticMethod();                  // ❌ エラー
```

<br><br>

## 🔍 特徴

1️⃣ インスタンスからは呼べない
　`static` はクラス単位で管理されるので、作ったオブジェクトからはアクセス不可。
<br>

2️⃣ 全インスタンスで共有
　`static` は全てのインスタンスで共通の情報として扱える。
　例：人数カウント、シリアル番号、自動ID生成など。
<br>

3️⃣ ユーティリティ関数にも使われる
　例えば `Math.random()` は `Math` クラスの `static` な関数。

 <br><br>
 
## 🔍 利点

- 共通データの管理が楽
    → 退店人数のカウントなど、個々のオブジェクトで持つ必要がない値を一箇所で管理できる。
<br>

- 便利メソッドをグローバルに提供
    → インスタンスに依存しないツール的処理（計算・変換など）をまとめられる。
<br>

- 名前空間代わりになる
    → 他の関数や変数と衝突しにくく整理しやすい。

<br><br>

## 🔑 今回の居酒屋問題での static

`MinorCustomer.leaveCount` は 「退店人数」 をクラスで一元管理


<br><br><br>[僕の失敗談(´;ω;｀)と解決法🐈](https://paizabeginner.wordpress.com/about/)
