# 平方分割

今回は、paiza のクエリで「平方分割」の問題に挑戦！

前回は 平方分割の前処理の段階を練習したから、いよいよ今日は平方分割のアルゴリズムの本番に挑む！！

<br>

# 問題概要

 🔹 問題の目的

長さ 10,000 の整数列 A に対して、K 回の区間クエリ
「A[l_i] ~ A[r_i] の中で最大の値は何か？」を効率的に求めること。

<br>

🔹 問題の課題点

各クエリごとに A[l_i] ~ A[r_i] の要素を全て調べる方法では、
計算量が O(NK) になり、K が多いと非常に非効率。

<br>

🔹 解決策：平方分割

平方分割とは、配列を「√N くらいの長さのブロック」に分けて処理を高速化するアルゴリズム。

<br><br>


入力される値

    K           // クエリの数
    A_1         //整数列A（長さ10,000）
    A_2                      
    ...
    A_10000
    l_1 r_1     // K個のクエリ（1-based index）
    ...
    l_K r_K



期待する出力

    ans_1
    ...
    ans_K

<br>

https://paiza.jp/works/mondai/query_primer/query_primer__square_division

<br><br><br><br><br>

# ✨ OK例：平方分割
```js
const rl = require('readline').createInterface({input:process.stdin});
const lines = [];
rl.on('line', (input) => lines.push(input));


rl.on('close', () =>{
    const K = Number(lines[0]);
    const arrA = lines.slice(1, 10001).map(Number);
    const queries = lines.slice(10001);
    
    const blockSize = 100;
    const blockMax = [];
    const numBlocks = Math.ceil(arrA.length / blockSize);

    // ブロック毎の最大値を計算
    for(let i = 0; i < numBlocks; i++){
        const temp = arrA.slice(i * blockSize, (i + 1) * blockSize);
        blockMax.push(Math.max(...temp));
    }
    
    for(const q of queries){
        const [start, end] = q.split(' ').map(Number);
        const startIdx = start - 1;
        const endIdx = end - 1;
        
        const startBlockIdx = Math.floor(startIdx / blockSize);
        const endBlockIdx = Math.floor(endIdx / blockSize);
        
        // 同じブロック内に収まる場合は、その区間だけを全探索
        if(startBlockIdx === endBlockIdx){
            const segment = arrA.slice(startIdx, endIdx + 1);
            console.log(Math.max(...segment));
            continue;
        }
        
        // 完全に含まれるブロックの最大値を取得
        const blockRange = blockMax.slice(startBlockIdx + 1, endBlockIdx);
        
        // 端の不完全区間は個別に検索
        const uncoveredStart = arrA.slice(startIdx, (startBlockIdx + 1) * blockSize);
        const uncoveredEnd = arrA.slice(endBlockIdx * blockSize, endIdx + 1);
        
        // blockRangeは配列なので、Math.maxに展開できるように工夫する
        const candidates = [...blockRange, ...uncoveredStart, ...uncoveredEnd];
        const max = Math.max(...candidates);
        
        console.log(max);
    }
});
```

<br>

## 🔍 コードの概要

与えられた長さ10,000の整数列 `arrA` に対して、複数の区間 `[l, r]` の最大値を高速に求める処理。
区間の最大値を単純に毎回全探索すると、計算量が最大で O(NK) となり非効率。

そこで「平方分割」という手法を使って、ある程度まとめて計算済みの情報を使い、計算量を削減する。

<br><br>

## 🔍 平方分割とは

- 配列を長さ √N のブロックに分割する
- 各ブロックごとに最大値を計算・保存しておく
- 区間の最大値は、
    - 完全に区間に含まれるブロックの最大値を事前に求めているのでそれを使い、
    - 区間の端にある不完全なブロックは直接部分配列を検索して最大値を取る。

<br>

これにより、1区間の最大値計算は、最大で「√N + 2×√N」（端の2つの不完全区間と中央の完全区間）くらいの要素数を探索すればよく、
全体の計算量を大幅に減らせる。

<br><br><br><br><br>

## 🔍 コードの説明
<br>

```js
const blockSize = 100;
```
    
- 配列長 10,000 の平方根に近い 100 を ブロックサイズ に決めている。
- 10,000 / 100 = 100 ブロックに分割される。

<br><br><br>


```js
const numBlocks = Math.ceil(arrA.length / blockSize);
```
- `arrA.length` は、元の配列の長さ（この問題では 10,000）。
- `arrA.length / blockSize` は、「ブロックが何個必要か」の小数の計算。
- `Math.ceil(...)` で 切り上げることで、最後に余った要素も含めてブロック数を数える。

<br><br><br>

```js
const blockMax = [];
for(let i = 0; i < numBlocks; i++){
    const temp = arrA.slice(i * blockSize, (i + 1) * blockSize);
    blockMax.push(Math.max(...temp));
}
```
- 各ブロックごとに、ブロック内の最大値を計算し `blockMax` に保存している。
- 例えば、1つ目のブロックは配列の0〜99番目の要素の最大値、2つ目は100〜199番目の最大値、という感じ。

<br><br><br>

```js
for(const q of queries){
    const [start, end] = q.split(' ').map(Number);
    const startIdx = start - 1;
    const endIdx = end - 1;
    
    const startBlockIdx = Math.floor(startIdx / blockSize);
    const endBlockIdx = Math.floor(endIdx / blockSize);
```

- 各クエリ（区間 `[start, end]`）の0-basedインデックスを計算。
- 開始・終了位置が「どのブロックに属するか」を算出。


<br><br><br>

```js
if(startBlockIdx === endBlockIdx){
    const segment = arrA.slice(startIdx, endIdx + 1);
    console.log(Math.max(...segment));
    continue;
}
```

- クエリの区間が同じブロック内に収まる場合は、ブロックをまたがないので単純に区間内を全探索して最大値を出す。
- これは最悪でも100要素以内の探索なので高速。

<br><br><br>

```js
const blockRange = blockMax.slice(startBlockIdx + 1, endBlockIdx);
const uncoveredStart = arrA.slice(startIdx, (startBlockIdx + 1) * blockSize);
const uncoveredEnd = arrA.slice(endBlockIdx * blockSize, endIdx + 1);

const candidates = [...blockRange, ...uncoveredStart, ...uncoveredEnd];
const max = Math.max(...candidates);

console.log(max);
```
    
- 区間が複数ブロックにまたがる場合の処理：


    - `blockRange` には「完全に区間に含まれるブロックの最大値」の配列を取り出す
    - `uncoveredStart` は区間の開始位置から開始ブロックの終わりまでの要素
    - `uncoveredEnd` は終了ブロックの先頭から区間の終了位置までの要素

<br>

- これら3つを展開して、一気に `Math.max()` をかけて区間の最大値を求めている。
-  `blockRange` はあらかじめ計算済みなので、端の不完全区間だけ直接探索するのに比べて効率的。

<br><br><br><br><br>

# 🗒️ まとめ

- 配列を「ブロック」に分割し、各ブロックの最大値を事前計算しておく。
    
- 区間の最大値は、完全に含まれるブロックの最大値を使い、端の部分だけ個別に調べる。
    
- こうすることで区間最大値検索を高速化し、計算量を大幅に減らす。

<br>

この「平方分割」は区間クエリの高速化でよく使われる基本的なアルゴリズム。


<br><br><br>[僕の失敗談(´;ω;｀)と解決法🐈](https://paizabeginner.wordpress.com/about/)
