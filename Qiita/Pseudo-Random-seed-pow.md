# 【計算 2】疑似乱数

今回は paiza 「【計算 2】疑似乱数」の問題に挑戦！

<br>

# 問題概要

◯ 疑似乱数生成
乱数生成機の代わりに計算式で乱数を再現する手法が疑似乱数。
<br>

◯ 計算式
与えられた整数 `X` と `M` を用いて、`N` 個の乱数 `rnd_1` ～ `rnd_N` を次の式で生成する：
```
rnd_i = (X^i + X^{i-1} ... + X^1) mod M
```
- `i` = 1, 2, …, `N`
- `mod M` は `M` で割った余りを取る演算
<br>

◯ 入力

- 1行目：`X M N`
    （`X`：累乗の基数、`M`：modの値、`N`：生成する乱数の個数）
<br>

◯ 出力

- `rnd_1` ～ `rnd_N` をそれぞれ改行で出力
<br>

◯ 条件

- 1 ≤ X ≤ 1000
- 1 ≤ M ≤ 100000
- 1 ≤ N ≤ 20
<br><br>

入力例:

    2 1000 5

出力例:

    2
    6
    14
    30
    62

<br>

https://paiza.jp/works/mondai/b_rank_new_level_up_problems/b_rank_new_level_up_problems__similar_randamize

<br><br><br><br><br>

# ✅ OK例：
```js
const rl = require('readline').createInterface({ input: process.stdin });
const lines = [];

rl.on('line', input => lines.push(input));

rl.on('close', () => {
    const [X, M, N] = lines[0].split(' ').map(Number);

    let pow = 1;  // X^i を順に計算する
    let seed = 0; // 累積和 mod M

    for (let i = 0; i < N; i++) {
        pow = (pow * X) % M;   // X^i を mod M で計算
        seed = (seed + pow) % M; // 累積和も mod M
        console.log(seed);
    }
});
```
<br>
ポイント

- `pow` は前回の値に `X` を掛けるだけで `X^i` を順に計算。（初期値：`X^0=1`）

- 途中で `pow % M` を取るのでオーバーフローなし。

- `seed` に足すときも `mod M` をとって安全に累積。

- これで効率よく `rnd_1` 〜 `rnd_N` が計算できる！

<br><br><br><br><br>

# 🗒️ まとめ

- 累乗計算の順次利用
```js
pow = (pow * X) % M;
```
前の値に `X` を掛けるだけで X¹, X², … の累乗を順に計算できる。
<br>

- mod 演算の安全性
    - 累積和や累乗の途中で `mod M` を取ることで、オーバーフローを防げる。
    - `(a + b) % M = ((a % M) + (b % M)) % M` が利用できる。
<br>

- 初期値の意味
    - `pow = 1` は `X⁰` の値。累乗の最初のステップに必要。
<br>

- 効率的な累積和の計算
    - 二重ループで X^i + … + X¹ を計算するより効率的。
    - `N` ≤ 20 でもこの方法なら安全かつ高速。
<br>

- 出力方法
    - 逐次 `console.log(seed)` で `rnd_1`, …, `rnd_N` を出力。
<br><br>

◯ ポイントのまとめ

- 累乗を順に計算して mod を取る
- 累積和も mod を取る
- pow の初期値は 1（X⁰）
- これで安全に N 個の疑似乱数が生成できる


<br><br><br>[僕の失敗談(´;ω;｀)と解決法🐈](https://paizabeginner.wordpress.com/about/)
