# 五目並べ(横) .every()メソッド

今回は paiza の「五目並べ(横)」の問題に挑戦！

二次元配列を扱う練習をしていく！

<br>

# 問題概要

- 5×5 の盤面が与えられる。

- 各マスは "`O`", "`X`", "`.`" のいずれか。

- 横一列に同じ記号 "`O`" または "`X`" が 5つ連続していれば、その記号のプレイヤーが勝ち。

- 勝者がいない場合は "`D`" を出力する。

- 勝者が複数同時に存在する盤面は与えられない。

<br>

入力例:

    XXOXO
    OXOXX
    OOOOO
    OXOX.
    XOXXO

出力例:

    O

<br>

https://paiza.jp/works/mondai/prob60/tic_tac_toe_2

<br><br><br><br><br>

# ✅ OK例：
```js
const rl = require('readline').createInterface({ input:process.stdin });

const lines = [];

rl.on('line', (input) => lines.push(input));


rl.on('close', () => {
    const board = lines.map(line => line.split(''));
    
    let draw = true;
    
    for (let i = 0; i < 5; i++){
        let count = 1;
        
        for(let j = 1; j < 5; j++){
            if (board[i][j-1] === board[i][j]) count++
        }
        
        if (count === 5) {
            if (board[i][0] === 'X') console.log('X');
            if (board[i][0] === 'O') console.log('O');
            draw = false;
            break;
        }
    }
    
    if (draw) console.log('D');
});
```

<br>

- 各行を1文字ごとに分割し、`board`という2次元配列に変換。
  例: `["XOXO"]` → `["X","O","X","O"]`
<br>

- 変数初期化
  - `draw = true`（勝者が見つからない場合の判定用フラグ）。
<br>

- 横一列チェック

  - 外側ループ（`i`）で行を1つずつ取り出す（0〜4行目）。

  - 内側ループ（`j`）でその行の隣り合う文字を比較。

  - 同じ文字が続くごとに`count`を増やす。
<br>

- 勝利判定

  - `count === 5` → その行がすべて同じ文字。

  - 行頭の文字が`X`なら`X`勝ち、`O`なら`O`勝ちを出力。

  - 勝者が出たら`draw = false`にしてループを終了。
<br>

- 引き分け判定

  - 全行見ても勝者が出なかったら最後に`D`を出力。

<br><br><br><br><br>


# ✨ OK例 2：.every()メソッドで短縮
```js
const rl = require('readline').createInterface({ input: process.stdin });
const lines = [];

rl.on('line', (input) => lines.push(input));

rl.on('close', () => {
    const board = lines.map(line => line.split(''));

    for (let i = 0; i < 5; i++) {
        // 行の1文字目を基準にする
        const first = board[i][0];
        if (first !== '.' && board[i].every(cell => cell === first)) {
            console.log(first);
            return;
        }
    }

    console.log('D'); // 勝者なし
});
```
<br>

- `first = board[i][0]` で行の 1文字目 を取得。
    → 基準の駒（`X` か `O`）を決める。
<br>

- `first !== ‘.’`
    `.` 空マスでないことを、論理積のAND演算（`&&`）を使って条件とする。
    → 空マスの場合はスキップ。
<br>

- `board[i].every(cell => cell === first)`
    → その行の全ての要素(駒)が基準の駒と同じなら「勝ち」判定。
<br>

- 勝った駒（`X` または `O`）を出力して `return` で終了。
<br>

- すべての行をチェックしても勝者がいなければ、`D` を出力。

<br><br><br><br><br>

## 💡 every()メソッドとは？

- 配列の全要素が、指定した条件（コールバック関数）を 満たしているか確認するメソッド。

- 1つでも条件を満たさない要素があれば `false` を返す。

- すべて満たしていれば `true` を返す。

<br><br>

### 書き方
```js
array.every((element, index, array) => {
    // 判定条件（true または false を返す）
});
```
- `element`: 各要素
- `index`: その要素のインデックス番号
- `array`: 元の配列そのもの

<br><br>

### 例①（すべて偶数か？）
```js
const nums = [2, 4, 6, 8];
console.log(nums.every(n => n % 2 === 0)); 
// true（全部偶数だから）
```

<br>


### 例②（一部が違う場合）
```js
const nums = [2, 3, 6, 8];
console.log(nums.every(n => n % 2 === 0)); 
// false（3が偶数じゃないから）
```

<br><br>

### 🔍 今回の問題での使い方
```js
board[i].every(cell => cell === first)
```
    
- その行の全セルが `first` と同じかどうかをチェック。

- もし全部同じ記号（`X` または `O`）なら `true`。

→ つまり その行が揃っているかの判定をしている。

<br><br><br><br><br>

# 🗒️ まとめ
<br>

◯入力処理

- lines.map(line => line.split('')) で文字列を1文字ずつ配列化 → 2次元配列 board を作成。

<br>

◯勝者判定の方法

- 方法1（カウント方式）
  - 隣り合う文字を比較して `count` を増やし、同じ文字が`5`回続いたら勝利。
- 方法2（`every`方式）
  - 1文字目を基準にして、行全体がその文字と同じかどうかを `every()` で一発判定。
<br>

◯勝者が決まったら即出力

- `console.log(first);`  `return;` で処理を終了。
- 無駄に残りの行を調べる必要なし。
<br>

◯引き分け

- すべての行をチェックしても勝者がいなければ "`D`" を出力。

<br>

◯every() メソッド

- 配列の全要素が条件を満たすかどうかを判定する。
- 一つでも違えば `false`、すべて一致なら `true`。
- 今回は「行全体が同じ記号か？」を判定するのに活用。



<br><br><br>[僕の失敗談(´;ω;｀)と解決法🐈](https://paizabeginner.wordpress.com/about/)
