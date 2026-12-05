# 連想配列(query) 　delete(),  clear()

今回もpaizaの「連想配列」の問題に挑戦！

昨日と違うのは、新たに「削除」が加わるところ！

<br>

# 問題概要

1️⃣ 初期状態

- 生徒の数 N と イベントの数 K が与えられる。
- 次に N 行で、生徒の 出席番号 と 識別 ID のペアが与えられる。

<br>

2️⃣ その後のイベント

K 行で、3種類のコマンド が順に与えられる。

<br><br>

- `join num id`
生徒番号 num , 識別ID id の生徒を新たに覚える
<br>

- `leave num`
生徒番号 num の生徒を忘れる
<br>

- `call num`
生徒番号 num の生徒の識別 ID を出力する
<br><br>

入力例：

    4 4
    1 Sin
    2 Sakura
    3 Kayo
    4 Yui
    call 4
    leave 2
    join 2 Sakuya
    call 2

出力例：

    Yui
    Sakuya

<br>

https://paiza.jp/works/mondai/query_primer/query_primer__map_normal

<br><br><br><br><br>

# ✅ OKコード例：Map()
```js
const rl = require('readline').createInterface({ input:process.stdin });

const lines = [];

rl.on('line', (input) => lines.push(input));


rl.on('close', () => {
    const [N, K] = lines[0].split(' ').map(Number);
    
    const students = new Map(lines
        .slice(1, N+1)
        .map(line => {
            const [num, id] = line.split(' ');
            return [Number(num), id];
        }));
        
    const events = lines.slice(N+1);
    
    events.forEach(e => {
        const [query, num, id] = e.split(' ');
        const studentNum = Number(num);
        
        if(query === 'join'){
            students.set(studentNum, id);
        }
        else if (query === 'leave'){
            students.delete(studentNum);
        }
        else if (query === 'call'){
            console.log(students.get(studentNum));
        }
    });
});
```

<br>
<br>
<br>
<br>

# ✅ OKコード例 2：オブジェクト
```js
  const students = {};

  // 初期データ
  lines.slice(1, N + 1).forEach(line => {
    const [num, id] = line.split(' ');
    students[num] = id; // ← ここがオブジェクト
  });

  const events = lines.slice(N + 1);

  events.forEach(e => {
    const [query, num, id] = e.split(' ');

    if (query === 'join') {
      students[num] = id;
    } 
    else if (query === 'leave') {
      delete students[num];
    } 
    else if (query === 'call') {
      console.log(students[num]);
    }
  });
```

<br><br><br>
<br>

# 💡 Map と {} （オブジェクト）の「要素削除」の方法
今回のコードでつかった `delete` についてまとめる！
 
<br>

## 1️⃣ Map の要素を削除する

### 🔹 基本構文
```js
map.delete(key)
```

<br>

### 🔹 動作例
```js
const map = new Map();
map.set(1, "Alice");
map.set(2, "Bob");

console.log(map); // Map(2) { 1 => 'Alice', 2 => 'Bob' }

map.delete(1);

console.log(map); // Map(1) { 2 => 'Bob' }
```
- 戻り値 は `true`（削除成功）または `false`（存在しないキー）

- `Map` は `.delete()` で1つのキーを削除するだけ。

<br><br><br>

### 🔍 Map をまるごと空にする
```js
map.clear();
```

<br><br><br>

## 3️⃣ オブジェクト {} の要素を削除する

### 🔹 基本構文
```js
delete obj[key]
```

<br>

### 🔹 動作例
```js
const obj = {
  1: "Alice",
  2: "Bob"
};

console.log(obj); // { '1': 'Alice', '2': 'Bob' }

delete obj[1]; // 👆 または delete obj["1"]

console.log(obj); // { '2': 'Bob' }
```
- 戻り値は `true`（ほぼ常に）

- 削除対象がなくてもエラーにならない（削除済みになるだけ）

<br><br><br>

### 🔍 オブジェクトをまるごと空にする方法

`delete` ではできないので：

```js
for (const key in obj) {
  delete obj[key];
}

// または
Object.keys(obj).forEach(key => delete obj[key]);

// あるいは
obj = {}; // 変数を新しい空オブジェクトに置き換える（constでは不可）
```

<br><br><br><br><br>

# 🗒️ まとめ

| 操作 | Map| {} (オブジェクト) |
|------|--------------------|---------------------------------------------|
| 1個削除 | map.delete(key) | delete obj[key] |
| 全削除 | map.clear() | for...in で delete する or 新しく作る |



<br><br><br>[僕の失敗談(´;ω;｀)と解決法🐈](https://paizabeginner.wordpress.com/about/)
