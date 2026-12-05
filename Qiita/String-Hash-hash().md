# 文字列のハッシュ

今回は paiza の「文字列のハッシュ」の問題に挑戦！

<br>

# 問題概要
- 目的：文字列を入力として扱うハッシュ関数を実装する
- 入力：
  - 1行目：文字列の個数 `n`
  - 2行目以降：`x_1, x_2, ..., x_n`
- 出力：
    - 各文字列に対してハッシュ値 `H(x_i)` を1行ずつ出力
- ハッシュ関数：
```
H(x) = x.count('p') + x.count('a') + x.count('i') + x.count('z')
```
※ 文字列中の `p`, `a`, `i`, `z` の出現回数を合計した数値をハッシュ値とする
<br><br>

入力例:
```
5
paiza
pizza
kirishima
aizap
neko
```
出力例:
```
5
5
4
5
0
```
<br>

https://paiza.jp/works/mondai/hash_problems/hash_problems__basic_step2

<br><br><br><br><br>

# ✅OK例：
```js
const rl = require('readline').createInterface({ input: process.stdin });

const lines = [];
rl.on('line', line => lines.push(line));

rl.on('close', () =>{
    const n = Number(lines[0])
    const x = lines.slice(1);
    
    // ハッシュ関数
    function hash(s, c) {
        let count = 0;
        for (let i = 0; i < s.length; i++) {
            if (s[i] === c) {
                count++;
            }
        }
        return count;
    }
    
    // メイン
    for (let i = 0; i < n; i++) {
        const str = x[i];
        const ans = hash(str, 'p') + hash(str, 'a') + hash(str, 'i') + hash(str, 'z');
        console.log(ans);
    }
});
```
<br>

## 🔍コードの流れ
- 標準入力を受け取るために `readline` を用意し、入力行を配列 `lines` に保存する
- 入力の読み込みが終了したら処理を開始する
- 1行目から文字列の個数 `n` を取得
- 2行目以降を文字列の配列 `x` として取得
- ハッシュ関数 `hash(s, c)` を定義
  - 引数 `s` の文字列の中で指定文字 `c` が何回出現するか数えて返す
- 各文字列に対して、`p`, `a`, `i`, `z` の出現回数を `hash` で合計し、ハッシュ値として計算
- 計算したハッシュ値を順番に出力

<br><br><br><br><br>

# 📝まとめ
- ハッシュ関数は 入力（整数・文字列など）を数値に変換する関数
- 文字列ハッシュの例として、特定文字の出現回数を合計する方法を学んだ
- 前問までの `整数 % mod` と異なり、入力の型は整数でなくてもよい
- 文字列を数値化することで、ハッシュテーブルや同一性判定などに応用できる

