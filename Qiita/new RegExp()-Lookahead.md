# 変数を正規表現に組み込みたい場合・先読みアサーション （ new RegExp() ・ ?= ）

今回は paiza の「文字列の重複カウント」の問題に挑戦！

久しぶりに正規表現を使った！

<br>

# 問題概要

入力

- 1行目：文字列 `s`（探したいパターン）
- 2行目：文字列 `t`（検索対象の文字列）
- 両方とも半角アルファベットで構成される

<br>

目的

- 文字列 `t` の中で `s` が何回出現するかをカウントする
- 重なり部分も含めて数える（例えば "AA" が "AAA" に 2 回含まれる）

<br>
出力

- `s` が `t` に出現する回数を整数で出力

<br><br>


入力例:

    AA
    abdeeAAbAAAbfde

出力例:

    3

<br>

https://paiza.jp/works/mondai/prob60/count_string_9

<br><br><br><br><br>

# ❌ NG例：
```js
const rl = require('readline').createInterface({ input: process.stdin });

const lines = [];

rl.on('line', (input) => lines.push(input));

rl.on('close', () => {
    const s = lines[0]; 
    const t = lines[1]; 

    // ❌
    const result = t.match(/(?=${s})/g).length;
    
    console.log(result);
});
```
- `/…/` は 正規表現リテラル で、文字列展開（`${s}`）は効かない

- つまり `s` 変数の内容は反映されず、文字列 ${s} を探すことになる

<br><br><br><br><br>

# ✅ OK例：
```js
const rl = require('readline').createInterface({ input: process.stdin });

const lines = [];

rl.on('line', (input) => lines.push(input));

rl.on('close', () => {
    const s = lines[0]; // 探したいパターン
    const t = lines[1]; // 対象の文字列

    // 動的に正規表現を生成
    const regex = new RegExp('(?=${s})', 'g');
    const matches = t.match(regex);
    
    console.log(matches ? matches.length : 0);
});
```

<br>

## 1️⃣ 入力データの取り出し
```js
const s = lines[0]; // 探したいパターン
const t = lines[1]; // 対象の文字列
```
- `s` が検索する部分文字列。
- `t` がその中で何回出現するかをカウントする対象文字列。

<br><br>

## 2️⃣ 正規表現を動的に作成

```js
const regex = new RegExp(`(?=${s})`, 'g');
```
<br>

- `(?=…)` は 先読みアサーション（後ろに続く文字列が `s` である位置をマッチ）
<br>

- 先読みアサーションは文字を消さずにマッチ位置だけを検出できるので、重複して出現するパターンも正しく数えられる。
<br>

- `‘(?=${s})’` のように テンプレートリテラル を使うことで、変数 s を正規表現に組み込んでいる。
<br>

- `‘g’` フラグで 全体検索、マッチするすべての位置を取得。

<br><br>

## 3️⃣ マッチングしてカウント
```js
const matches = t.match(regex);
console.log(matches ? matches.length : 0);
```
- `t.match(regex)` は、マッチした全ての位置の配列を返す。

- `matches.length` が出現回数。
<br>

- マッチがなければ `matches` は `null` になるので、三項演算子で `0` を返している。

<br><br>

## 4️⃣ ポイント

- 先読みアサーションを使うことで、文字列を消さずに重なりも含めて数えられる

- `new RegExp` で動的に文字列を正規表現に組み込む

- `.match()` の戻り値は配列、ない場合は `null`

<br><br><br><br><br>


# 💡先読みアサーションとは
<br>

- 正規表現の中で `(?=pattern)` の形で使う。
<br>

- 「この位置の後ろに `pattern` があるかを確認する」という意味。

- 実際には文字を消費しない（マッチしても文字列自体は消えない）。

<br><br>

## 🔍 ポイント

- 普通の正規表現はマッチすると文字を「読んだ」とみなす。

- 先読みは文字を読まずに「ここから `pattern` が続いているか」をチェックするだけ。

- だから重なっているパターンも正しく数えられる。

<br><br>

## 🔍 例
```js
const t = "AAAA";
const regex = /(?=AA)/g;
const matches = t.match(regex);
console.log(matches.length); // 3
```
解説:

- t = “AAAA” の中で “AA” は重なりながら出現している：
    - 1文字目から: “AA”
    - 2文字目から: “AA”
    - 3文字目から: “AA”

<br>

- 📌 通常の `/AA/g` だとマッチした `“AA”` の文字を消費するので 2回しかカウントできない。

- 先読み `(?=AA)` は文字を消費しないので、すべての開始位置をカウントできる → `3`

<br><br><br><br><br>

# 🗒️ まとめ
<br>

- `/…/` の中では `${…}` は変数展開されない
<br>

- 変数を正規表現に組み込みたい場合は `new RegExp(s, “g”)` のように書く。
<br>

- 例えば：
```js
const regex = new RegExp(`(?=${s})`, "g");
const matches = t.match(regex);
```
これなら `s` の値が反映され、正しくマッチングできる

<br>

- 先読みアサーション `(?=pattern)` は「この位置の後ろに `pattern` があるかチェックするが文字は消費しない」ので、重なった部分も含めてマッチを数えられる。




<br><br><br>[僕の失敗談(´;ω;｀)と解決法🐈](https://paizabeginner.wordpress.com/about/)




<br><br><br><br><br>

# おまけ：正規表現を使わない
```js
const fs = require("fs");

// 入力を読み込み、改行で分割して s と t に代入
const input = fs.readFileSync("/dev/stdin", "utf-8").trim();
const [s, t] = input.split("\n");

let count = 0;

// t の先頭から順に s と同じ長さの部分文字列を比較
for (let i = 0; i + s.length <= t.length; i++) {
  if (t.substr(i, s.length) === s) {
    count++;
  }
}

// 出現回数を出力
console.log(count);
```
