# 部分和問題 3

今回は paiza のDPで「部分和問題 3」の問題に挑戦！

今日は、以前に書いた部分和問題1のコードを再利用して解くことができた！（前回はダメだった(´;ω;｀)）

<br>

# 問題概要

◯入力

- 整数 `n x` が与えられる。
    - n：おもりの個数
    - x：目標とする重さの和
- 続く n 行に、おもりの重さ a_1 ~ a_n が与えられる。

<br>

◯条件

- 1つのおもりは1回しか使えない。
- 同じ重さの別のおもりがあっても、それらは区別して扱う。

<br>

◯求めるもの

- おもりをいくつか選んで重さの和が ちょうど x になるようにしたときの、
- 選ぶおもりの個数の最小値 を求める。
- もし ちょうど x にできない場合は `−1`を出力する。

<br>

◯出力

- 重さの和が x になるときの 最小のおもりの個数。
- 不可能なら 「−1」。

<br><br>


入力例:

    5 10
    7
    3
    4
    3
    2

出力例:

    2

<br>

https://paiza.jp/works/mondai/dp_primer/dp_primer_partial_sums_step2

<br><br><br><br><br>

# ✅ OK例： はじめにかいた（よみとばして）
```js
const rl = require('readline').createInterface({ input:process.stdin });

const lines = [];

rl.on('line', (input) => lines.push(input));


rl.on('close', () => {
    const [n, x] = lines[0].split(' ').map(Number);
    const a = lines.slice(1).map(Number);
    a.unshift(0);
    
    const dp = Array(x+1).fill(false);
    const dp2 = Array(x+1).fill(Infinity);
    dp[0] = true;


    for (let i = 1; i <= n; i++) {
        for (let j = x; j >= a[i]; j--) {
            if (dp[j-a[i]]) {
                dp[j] = true;
                dp2[j] = dp2[j-a[i]] === Infinity ? 1 : Math.min(dp2[j], dp2[j-a[i]] + 1);
            }
        }
    }
    
    if (dp[x]) {
        console.log(dp2[x]);
    }
    else {
        console.log(-1);
    }
    
});
```

部分和問題1で書いた dp[j] を 重さの和を j とすることができるか？ のコードの、重さの和を j とすることができるときの処理に、dp2[j]のおもりの最小個数のDPを更新するのを付け足して解けた。

<br><br><br>


# ✨ OK例の最適化コード：
```js
const rl = require('readline').createInterface({ input: process.stdin });
const lines = [];

rl.on('line', (input) => lines.push(input));

rl.on('close', () => {
    const [n, x] = lines[0].split(' ').map(Number);
    const a = lines.slice(1).map(Number);

    // dp[j] = 重さ j を作るときの最小個数
    const dp = Array(x + 1).fill(Infinity);
    dp[0] = 0;  // 重さ0を作るのに必要な個数は0個

    for (let i = 0; i < n; i++) {
        for (let j = x; j >= a[i]; j--) {
            if (dp[j - a[i]] !== Infinity) {
                dp[j] = Math.min(dp[j], dp[j - a[i]] + 1);
            }
        }
    }

    console.log(dp[x] === Infinity ? -1 : dp[x]);
});
```

<br>


## 1️⃣ dp の意味

- `dp[j]` = 重さ `j` を作るのに必要な最小のおもりの個数
- 「作れない場合」は `Infinity`（未到達を表すダミー値）

<br>

## 2️⃣ 初期値

- `dp[0] = 0`
    → 重さ 0 は「何も使わない」で達成できる。

- それ以外は `Infinity`
    → まだ到達できない

<br>

## 3️⃣ 漸化式の考え方

### 🔍 おもり a[i] を使うか使わないかで分ける。
<br>

- 使わない場合（未到達 = `dp[j-a[i]] === Infinity`）
    → `dp[j]` はそのまま
<br>

- 使う場合
    → 「重さ `j` を作る」＝「重さ `j – a[i]` を作って、さらに `a[i]` を足す」
        `dp[j – a[i]]` がすでに作れるなら、それに `1` 個足して `j` を作れる。

<br>

### ◯ 漸化式：
```js
dp[j] = min(dp[j], dp[j - a[i]] + 1);
```
※ 以前に求めた最小値と比べて更新。

<br>

## 4️⃣ 逆順ループにする理由
```js
for (let j = x; j >= a[i]; j--) { … }
```
にしているのは「同じおもりを 2 回以上使わないため」。

<br>

## 5️⃣ 出力

最後に `dp[x]` を見て、

- `Infinity` なら組み合わせが存在しないので 「`-1`」
- そうでなければ最小個数(`dp[x]`)を出力

<br><br><br><br><br>

# 🗒️ まとめ

- `dp[j]` = 「重さ `j` を作るときに必要な最小個数」と定義。
<br>

- 初期値：`dp[0] = 0`（重さ0はおもりを使わず作れる）、その他は `Infinity`（未達成）。
<br>

- 漸化式（おもり `a[i]` を使う場合）：

```js
dp[j] = min(dp[j], dp[j - a[i]] + 1)
```

※「そのおもりを使わない場合」と「使う場合」を比べて最小値をとる。
<br>

- 同じおもりを複数回使わないために、ループ順序を工夫（`j` を大きい方から小さい方へ更新）。

- 最終的に `dp[x]` が `Infinity` のままなら解なし → `-1` を出力




<br><br><br>[僕の失敗談(´;ω;｀)と解決法🐈](https://paizabeginner.wordpress.com/about/)
