# クラスの継承 (追記：ブラケット記法)

今回は、「クラスの継承」の問題に挑戦！

初めは前回までの知識でなんとか解いた。初めてBランクの問題に挑戦したけど、自力で解けて嬉しい！

でも、今回のテーマは「クラスの継承」なので、新しいことを学んで効率よく解いていく！

<br>

# 問題概要

- 舞台: paiza国の居酒屋での注文管理システム
- お客さんの年齢: 20歳未満（未成年）と20歳以上（成人）に分類
- 注文可能なメニュー: ソフトドリンク、食事、アルコール

<br>

## ルール

- 20歳以上の成人は「アルコール」「ソフトドリンク」「食事」を注文できる

- 20歳未満の未成年は「アルコール」の注文は取り消される（無効）
    
- 20歳以上のお客さんがアルコールを注文すると、その後の「食事」の注文は毎回200円引きされる

<br>

## 目的

各お客さんの注文内容と年齢情報をもとに、それぞれの合計の会計金額を計算し、出力する

<br>

## 入力仕様

- 1行目:
        お客さんの人数 N と注文の回数 K が空白区切りで与えられる。
        （例）2 5 → 2人のお客さん、5回の注文
<br>

- 続くN行（2行目〜N+1行目）:
        i行目にはi番目のお客さんの年齢が1つ与えられる。
        
（例）
```
59
5
```
→ 1人目は59歳、2人目は5歳

<br>

続くK行（N+2行目〜N+K+1行目）:

- 各行に「お客さん番号 n_i」「注文種類 s_i」「値段 m_i」が空白区切りで与えられる。
- 注文種類は `alcohol`, `food`, `softdrink` のいずれか。

（例）
```
2 food 1223
1 alcohol 4461
1 alcohol 4573
1 alcohol 1438
2 softdrink 1581
```
→ 2番目のお客さん(5歳)が食事を1223円で注文、1番目のお客さんがアルコールを3回注文…など


<br><br>

入力例1

    2 5
    59
    5
    2 food 1223
    1 alcohol 4461
    1 alcohol 4573
    1 alcohol 1438
    2 softdrink 1581

出力例1

    10472
    2804

<br>

https://paiza.jp/works/mondai/class_primer/class_primer__inheritance

<br><br><br><br><br>

# ✅OK例：クラスの継承なし
```js
class Customer {
    constructor (customerNum, category, price) {
        this.customerNum = Number(customerNum);
        this.category = category;
        this.price = Number(price)
    } 
    getNum() {
        return this.customerNum;
    }
    getCategory() {
        return this.category;
    }
    getPrice() {
        return this.price;
    }
}


function noDrinking(age){
        if (age < 20) {
            return false;
        }else{
            return true;
        }
    }



    
const rl = require('readline').createInterface({ input:process.stdin });

const lines = [];

rl.on('line', (input) => {
    lines.push(input);
});


rl.on('close', () => {
    const [N, K] = lines[0].split(' ').map(Number);
    const ages = lines.slice(1, N+1).map(Number);
    const orders = lines.slice(N+1);

    
    const customers = [];
    orders.forEach(order => {
        const [num, category, price] = order.split(' ');
        customers.push(new Customer(num, category, price));
    });
    
    
    
    const bills = [];
    
    for(let i = 0; i < N; i++){
        let  alcohol = false;
        let sum = 0;
        const customerNum = i + 1;
        
        for(let j = 0; j < K; j++){
            if(customerNum === customers[j].getNum()){
                if(customers[j].getCategory() === 'alcohol') {
                    if(noDrinking(ages[i])){
                        alcohol = true;
                    }else{
                        continue;
                    }
                }
                else if(customers[j].getCategory() === 'food'){
                    if(alcohol) sum -= 200;
                }  
                
                sum += customers[j].getPrice();
            }
        }
        
        bills.push(sum);
    }
    
    console.log(bills.join('\n'))
});
```
一応、クラスの継承なしでも、前回までの延長線上でいけた。

<br><br><br><br><br>

# ✨ OK例：クラスの継承　
```js
// 未成年クラス
class MinorCustomer {
    constructor() {
      this.bill = 0; // 会計金額
    }

    orderSoftdrink(price) {
      this.bill += price;
    }

    orderFood(price) {
      this.bill += price;
    }

    orderAlcohol(price) {
      // 未成年はお酒注文は無効
    }

    getBill() {
      return this.bill;
    }
  }


// 成人クラス（未成年を継承）
class AdultCustomer extends MinorCustomer {
    constructor() {
      super();
      this.hasAlcohol = false; // お酒を注文したかどうか
    }

    orderAlcohol(price) {
      this.bill += price;
      this.hasAlcohol = true;
    }

    orderFood(price) {
      super.orderFood(price);   // 親クラスのorderFoodでprice加算
      if (this.hasAlcohol) {
        this.bill -= 200;      // お酒注文済なら200円引き
      }
    }
}

  
const rl = require('readline').createInterface({ input: process.stdin });
const lines = [];

rl.on('line', (line) => {
  lines.push(line);
});

rl.on('close', () => {
  // 入力解析
  const [N, K] = lines[0].split(' ').map(Number);
  const ages = lines.slice(1, N + 1).map(Number);
  const orders = lines.slice(N + 1);

  
  // 年齢に応じて適切なクラスのインスタンスを作る
  const customers = ages.map(age => (age >= 20 ? new AdultCustomer() : new MinorCustomer()));

  // 注文処理
  for (const orderLine of orders) {
    const [numStr, category, priceStr] = orderLine.split(' ');
    const num = Number(numStr) - 1; // 0-indexに調整
    const price = Number(priceStr);

    const customer = customers[num];

    if (category === 'softdrink') {
      customer.orderSoftdrink(price);
    } else if (category === 'food') {
      customer.orderFood(price);
    } else if (category === 'alcohol') {
      customer.orderAlcohol(price);
    }
  }

  // 会計出力
  const results = customers.map(c => c.getBill());
  console.log(results.join('\n'));
});
```
- 年齢を見て `MinorCustomer` か `AdultCustomer` のどちらかのインスタンスを作成

- `orderAlcohol` の処理が未成年では何もしない、成人では会計追加＋フラグセットに分かれる

- `orderFood` は成人の場合「お酒ありなら200円引き」ロジックをオーバーライド

<br><br>

## ✨クラスの継承の利点

- 子クラスのコンストラクタ内で、
    `super()` で親クラスのコンストラクタを呼び出せる

- 子クラスのメソッド内で、
    `super.メソッド名()` で、親クラスのメソッドを呼び出せる

- ソフトドリンクの処理は同じだから子クラスで書かなくても親クラスのメソッド呼び出しでそのまま使える

- 子クラスが親クラスのメソッドと同じ名前のメソッドを定義して、親クラスの動作を上書き・置き換え・追加している（オーバーライド）
    →親クラスの機能を活かしつつ、子クラスで必要な機能をプラス



<br><br><br><br>

# ✨OK例：クラスの継承 ver.2.0
```js
// ======= クラス定義 =======

  // 未成年クラス（共通部分）
  class MinorCustomer {
    constructor() {
      this.hasAlcohol = false; // 酒を頼んだかどうか
      this.bill = 0;           // 合計金額
    }

    // 注文処理
    order(category, price) {
      if (category === 'alcohol') {
        // 未成年は酒を頼めないのでスキップ
        return;
      }
      // 酒を飲んだ後のフードは割引になる（ただし未成年はそもそも飲めない）
      if (category === 'food' && this.hasAlcohol) {
        price -= 200;
      }
      this.bill += Number(price);
    }

    // 会計を取得
    getBill() {
      return this.bill;
    }
  }

  // 成人クラス（未成年を継承して酒OKに）
  class AdultCustomer extends MinorCustomer {
    // 注文処理をオーバーライド
    order(category, price) {
      if (category === 'alcohol') {
        // 酒を頼める！
        this.hasAlcohol = true;
        this.bill += Number(price);
        return;
      }
      // 食事で割引適用
      if (category === 'food' && this.hasAlcohol) {
        price -= 200;
      }
      this.bill += Number(price);
    }
  }

  
  
const rl = require('readline').createInterface({ input: process.stdin });
const lines = [];


rl.on('line', input => lines.push(input));

rl.on('close', () => {
  // 1行目：人数 N、注文数 K
  const [N, K] = lines[0].split(' ').map(Number);

  // 2行目〜N行目：各お客さんの年齢
  const ages = lines.slice(1, N + 1).map(Number);

  // 残り：注文データ
  const orders = lines.slice(N + 1);



  // ======= お客さんインスタンス生成 =======

  // お客さん番号 → インスタンス のマップ
  const customerMap = {};

  for (let i = 0; i < N; i++) {
    if (ages[i] >= 20) {
      // 20歳以上 → AdultCustomer
      customerMap[i + 1] = new AdultCustomer();
    } else {
      // 20歳未満 → MinorCustomer
      customerMap[i + 1] = new MinorCustomer();
    }
  }

  // ======= 注文を処理する =======

  orders.forEach(order => {
    const [num, category, price] = order.split(' ');
    // 対応するお客さんインスタンスに処理を渡す
    customerMap[Number(num)].order(category, Number(price));
  });

  // ======= 結果を出力する =======

  for (let i = 1; i <= N; i++) {
    console.log(customerMap[i].getBill());
  }
});
```
- お客さんの年齢で 未成年クラス（親）と成人クラス（子）を切り分ける

- `MinorCustomer` は酒を注文できないロジックを持つ

- `AdultCustomer` は酒を注文できるように `order` をオーバーライドする

- お客さん番号をキーにしたマップ（オブジェクト）で各お客さんのインスタンスを素早く管理・参照できる

- 注文の振る舞い（条件分岐）はクラス内部に閉じるので外のループが超シンプルになる

<br><br><br><br>

# 🗒️まとめ：クラスの継承 基本構文（JavaScript）
```js
class 親クラス {
  // 親クラスの定義
  constructor() { ... }
  メソッド() { ... }
}

class 子クラス extends 親クラス {
  constructor() {
    super(); // 親クラスのコンストラクタを呼び出す
    // 子クラス独自の処理
  }
  
  メソッド() {
    // 必要に応じて親クラスのメソッドをオーバーライド
    super.メソッド();  // 親のメソッドを呼ぶことも可能
  }
}
```

<br>

## 🔍特徴:

- 子クラスは親クラスの機能を引き継ぐ
    → 親クラスのメンバ変数・メソッドを自動的に持つ。

- オーバーライドが可能
    → 子クラスで親クラスのメソッドを上書きして動作を変更できる。

- `super` キーワードで親クラスのメソッドやコンストラクタを呼べる
    → 既存の処理を利用しつつ拡張可能。

<br>

## 🔍利点:

- コードの再利用が進む
    → 共通処理を親クラスにまとめて、重複を減らせる。

- 保守性が高まる
    → 親クラスの変更が子クラスに反映され、修正が一箇所で済む。
    
- 拡張性が向上する
    → 新しい機能を持つクラスを簡単に作成できる。
    
- 設計がわかりやすくなる
    → 「○○の基本形」という親クラス、「○○の特殊形」という子クラスで整理できる。

<br>

## 🔍具体例:
```js
// 親クラス（基本形）
class Animal {
  constructor(name) {
    this.name = name;
  }

  speak() {
    console.log(`${this.name}は鳴きます。`);
  }
}

// 子クラス（親クラスを継承し、機能拡張）
class Dog extends Animal {
  constructor(name, breed) {
    super(name); // 親のコンストラクタ呼び出し
    this.breed = breed; // 子クラス独自の変数
  }

  // 親クラスのメソッドをオーバーライド（機能追加）
  speak() {
    super.speak(); // 親クラスのspeakも呼ぶ
    console.log(`${this.name}はワンワンと吠えます。`);
  }

  fetch() {
    console.log(`${this.name}がボールを取ってきました！`);
  }
}

const animal = new Animal('生き物');
animal.speak();
// 出力：生き物は鳴きます。

const dog = new Dog('ポチ', '柴犬');
dog.speak();
// 出力：ポチは鳴きます。
//      ポチはワンワンと吠えます。

dog.fetch();
// 出力：ポチがボールを取ってきました！
```
- 共通処理（speakなど）を親クラスにまとめている → 再利用できる

- 子クラスで `super` を使い親メソッドを呼びつつ機能追加している → オーバーライドの活用例
- 子クラスで独自の変数（`breed`）やメソッド（`fetch`）を追加している → 拡張性の高さ
- 親クラスの変更があれば子クラスに影響する → 保守しやすい設計



<br><br><br>[僕の失敗談(´;ω;｀)と解決法🐈](https://paizabeginner.wordpress.com/about/)




<br><br><br>

# 追記

コメントでいいことを教えてもらったので、取り入れてみました！(^▽^)/

## ✨コード例（一部）
```js
  // カテゴリをメソッド名にマップする
  const categoryMap = {
    softdrink: "orderSoftdrink",
    food: "orderFood",
    alcohol: "orderAlcohol"
  };

  // 注文処理
  for (const orderLine of orders) {
    const [numStr, category, priceStr] = orderLine.split(' ');
    const num = Number(numStr) - 1;
    const price = Number(priceStr);

    const customer = customers[num];
    const methodName = categoryMap[category];

    if (methodName && typeof customer[methodName] === "function") {
      customer[methodName](price);
    }
  }
  ```

1️⃣ `categoryMap` で文字列をメソッド名に変換する

2️⃣ `orders` から 1 行ずつ注文を読み込む

3️⃣ どのお客さんか特定して、その人の「カテゴリに対応するメソッド」を動的に呼ぶ



<br><br>


### ✏️ カテゴリ → メソッド名 のマッピング
```js
const categoryMap = {
  softdrink: "orderSoftdrink",
  food: "orderFood",
  alcohol: "orderAlcohol"
};
```
これは「注文の種類（文字列）」と「実際のメソッド名（文字列）」を対応付けてるだけ！

たとえば注文が `food` なら `orderFood` を呼びたいから、`"food": "orderFood"` って入れてる。

<br><br>

### ✏️  どのメソッドを呼ぶか決める
```js
const methodName = categoryMap[category];
```
入力の `category`（`softdrink` とか）をキーにして、`categoryMap` から `"orderSoftdrink"` を取得する。

✨これで呼びたいメソッドの名前を文字列として手に入れてる。

<br><br>

### ✏️ 安全にメソッド呼び出し
```js
if (methodName && typeof customer[methodName] === "function") {
  customer[methodName](price);
}
```
 一応の確認
- `methodName` が存在してるかチェック （値が入っていれば真、偽ならその時点でとばす)

- `typeof customer[methodName] === "function"` で、存在してるメソッドかチェック

- 両方 OK なら `customer[methodName](price)` で呼び出す

※ `typeof` は 「その値がどんな型かを文字列で返す」


<br><br>

## ✏️ ブラケット記法 で メソッド 呼び出し
```js
customer[methodName](price);
```
<br>

- 普通は `customer.orderFood(price)` みたいにメソッド名を直接書くけど、
文字列で動的に呼ぶ場合は `customer[methodName](price)` にする
<br>

- `[]` アクセスを使うことで、メソッドを文字列で呼び出せる
`インスタンス名 [ 文字列(＝メソッド名) ] ( 引数 );`
 `.メソッド()` の代わりに `["メソッド名"]()` が使える


<br><br>

### 🔍どういうこと？

`[]`（ブラケット記法、ブラケットアクセス）を使うと、文字列や変数を使って動的にプロパティ名にアクセスできる！

<br>

- よく見る ドット記法：
```js
const obj = { name: "Haru" };
console.log(obj.name);  // "Haru"
```

- ブラケット記法 だと：
```js
const key = "name";
console.log(obj[key]);  // "Haru"
```

<br>

#### 特徴：
- プロパティ名を文字列として変数で管理できる

- プロパティ名を動的に組み立てられる

- ドット記法では使えない記号やスペースを含むキーにもアクセスできる

<br><br>

### ✅ 例：今回のケース
```js
const methodName = categoryMap[category];
// category が 'softdrink' なら → categoryMap['softdrink'] → 'orderSoftdrink'

customer[methodName](price);
// → customer['orderSoftdrink'](price)
```

みたいに、メソッド名 を 文字列 として扱って、実際に呼び出す ことができる！

<br><br>

### 📝まとめ
- ドット記法 は 固定名 だけ
`obj.name`

<br>

- ブラケット記法 は 動的名 もOK
`obj["name"]`
`obj[key]` ← 変数OK

<br><br>

## 🎯 結局なにが便利？

- `if` を何回も書かなくていい！

```js
if (category === 'softdrink') { ... }
else if (category === 'food') { ... }
```
を全部省略できる。

<br>

- カテゴリが増えても `categoryMap` に追加するだけで OK。



<br><br>
最後に、教えてくれた方 ありがとうございます(^^ゞ
