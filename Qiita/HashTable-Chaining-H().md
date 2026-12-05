# ハッシュテーブル(チェイン法)

今回は paiza の「ハッシュテーブル(チェイン法)」の問題に挑戦！

<br>

# 問題概要
- 目的
    - ハッシュ関数を使って
    - チェイン法によるハッシュテーブルを実装する
- ハッシュ関数
    - `H(x) = x % 10`
- ハッシュテーブル
    - 要素数 `10` の配列（添字 `0〜9`）
    - 各要素は「データのリスト」
    - 初期状態はすべて空リスト
- 重要なルール
    - 同じ添字に入る場合（衝突）は同じリストに順番通りに追加する（チェイン法）

<br><br>

入力例:
```
4
17
188
38
77777
```

出力例:
```







17 77777
188 38
 
```
<br>

https://paiza.jp/works/mondai/hash_problems/hash_problems__hashtable_step1

<br><br><br><br><br>

# ✅OK例：
```js
const rl = require('readline').createInterface({ input: process.stdin });

const lines = [];
rl.on('line', line => lines.push(line));

rl.on('close', () => {
    const n = Number(lines[0]);
    const x = lines.slice(1).map(Number);
    
    const table = Array.from({ length: 10}, () => []);
    
    function H(x) {
        return x % 10;
    }
    
    for (let i = 0; i < n; i++) {
        const hash = H(x[i]);
        table[hash].push(x[i]);
    }
    
    table.forEach(t => console.log(t.join(' ')));
});
```
<br>

## 🔍コードの流れ
① ハッシュテーブルの準備
- 長さ `10` の配列を作る
- 各要素は 空配列（リスト）

② データの挿入
- 各 `x[i]` に対して
    - `x[i] % 10` でハッシュ値を計算
    - その添字の配列に `push` で追加

③ テーブルの出力
- 添字 `0〜9` を順番に
- 各リストを半角スペース区切りで出力
- 空なら空行

<br><br><br><br><br>

# 📝まとめ
- 配列の要素をデータそのものではなくデータのリストとする
- 衝突した複数のデータを同じ場所に格納する

というチェイン法でハッシュテーブルを実装。
