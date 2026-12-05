# 💡選択ソート

今回は paiza の「選択ソート」の問題に挑戦！
<br>

# 🧩 問題概要

・整数の配列が与えられる
→ 要素数 `n` と配列 `A`

・選択ソートで昇順に並び替える
→ 疑似コード通りに実装する

・配列を2つに分けて考える
→ 左：整列済み
→ 右：未整列

・未整列部分から「最小値」を探す

・その最小値を先頭（`A[i]`）と交換

・これを左から順に繰り返す
→ `i = 0 〜 n-2`

・各ループごとに配列を出力
→ 「交換が終わった直後」

・出力形式
→ スペース区切りで1行ずつ
→ 合計 `n-1` 行
<br><br>

入力例:
```
5
4 1 3 5 2
```
出力例:
```
1 4 3 5 2
1 2 3 5 4
1 2 3 5 4
1 2 3 4 5
```
<br>

https://paiza.jp/works/mondai/sort_naive/sort_naive__selection

<br><br><br><br><br>

# ✅OK例：
```js
const readline = require('readline');

const rl = readline.createInterface({ 
    input: process.stdin,
    output: process.stdout
});

const lines = [];
rl.on('line', line => lines.push(line));

rl.on('close', () => {
   const n = Number(lines[0]);
   const A = lines[1].split(' ').map(Number);
   
   
   function selection_sort(A, n) {
       for (let i = 0; i <= n-2; i++) {
           // A[i] ~ A[n-1] の最小値を見つけ、A[i]と交換する
           // つまり、整列済みとなっている A[0] ~ A[i-1] の末尾に、A[i] ~ A[n-1] の最小値を付け加える
           
           // A[i] ~ A[n-1] の最小値の位置を保存する変数 min_index を用意
           // 暫定的に A[i] を最小値とする
           let min_index = i;
           
           // 最小値を探す
           for (let j = i+1; j <= n-1; j++) {
               if (A[j] < A[min_index]) {
                   min_index = j;
               }
           }
           
           // A[i] と A[min_index]を交換
           [ A[i], A[min_index] ] = [ A[min_index], A[i] ];
           
           // A[0] ~ A[i] が整列済みになった
           // 出力
           console.log(A.join(' '));
       }
   }
   
   // 選択ソートを実行
   selection_sort(A, n);
});
```

<br>

## 🔍コードの流れ

・入力を受け取る
→ 1行目で要素数 `n`、2行目で配列 `A` を取得

・選択ソート関数を呼び出す
→ 配列 `A` と要素数 `n` を渡す

・左から順にループ（`i = 0 〜 n-2`）
→ 「先頭から順に確定させていく」

・最小値の位置を初期化
→ `min_index = i`（最初は自分を最小と仮定）

・右側（未整列部分）を走査
→ `j = i+1 〜 n-1`

・より小さい値を見つけたら更新
→ `A[j] < A[min_index]` のとき
→ `min_index = j` に変更

・最小値が見つかったら交換
→ `A[i]` と `A[min_index]` を入れ替える

・この時点で `A[0] 〜 A[i]` が整列済み

・その状態の配列を出力
→ 各ステップの途中経過を表示

・これを最後まで繰り返す
→ 配列全体が昇順に完成

<br><br><br><br><br>

# 📝まとめ

選択ソート (昇順) は、データ列を「整列済み」と「未整列」の2つに分け、「未整列な配列」の最小値を取り出し、「整列済み配列」の末尾に付け加えることを繰り返す手法。

「未整列な配列」の要素数が 1 になるまで処理を繰り返すと、1つの「整列済み配列」が得られる。
