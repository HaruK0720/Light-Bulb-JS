# 逆ポーランド記法

今回は paiza の「逆ポーランド記法」の問題に挑戦！
<br>

# 🟦 問題概要
🔹 テーマ
- 逆ポーランド記法（RPN） の計算
- スタックを使って評価する
<br>

🔹 逆ポーランド記法とは？

中置記法（普段の式）：
```
1 + 2
(1 + 2) - (3 + 4)
```
逆ポーランド記法：
```
1 2 +
1 2 + 3 4 + -
```
特徴：
- 演算子が「後ろ」に来る
- 括弧が不要
- 計算順序が自動的に決まる


[逆ポーランド記法](https://ja.wikipedia.org/wiki/%E9%80%86%E3%83%9D%E3%83%BC%E3%83%A9%E3%83%B3%E3%83%89%E8%A8%98%E6%B3%95)

<br><br>

入力例:
```
3
1 2 +
```
出力例:
```
3
```
<br>

https://paiza.jp/works/mondai/stack_queue/stack_queue__practice_step3

<br><br><br><br><br>

# ✅OK例：
```js
const rl = require('readline').createInterface({ input: process.stdin });

const lines = [];
rl.on('line', line => lines.push(line));

rl.on('close', () => {
    const N = Number(lines[0]);
    const A = lines[1].split(' ');
    
    const stack = [];

    for (let i = 0; i < N; i++) {

        if (A[i] !== '+' && A[i] !== '-') {
            stack.push(Number(A[i]));
        } else {

            const a = stack.pop();
            const b = stack.pop();

            if (A[i] === '+') {
                stack.push(b + a);
            } else {
                stack.push(b - a);
            }
        }
    }
    
    console.log(stack[0]);
});　
```
<br>

## 🔍コードの流れ

🔹 初期化
- `N`を取得
- 式を配列にする
- 空スタックを作る
<br>

🔹 ループ

各要素について：
- 数字 → `push`
- 演算子 →
    - `a = pop`
    - `b = pop`
    - `b 演算子 a` を計算
    - 結果を `push`
<br>

🔹 最後
- `stack[0]` を出力

<br><br><br><br><br>

# 📝まとめ

🔹 ① スタックの基本動作
- `push`
- `pop`
<br>

🔹 ② LIFO（スタック） の意味
- 後に入れた数が先に使われる
<br>

🔹 ③ 計算順序が超重要
```
b - a
```
であって
```
a - b
```
ではない。
<br>

### 🔹 やること
- 式を左から順番に読む
- 数字ならスタックに積む
- 演算子なら
    - スタックから2つ取り出す
    - 計算する
    - 結果をスタックに積む
- 最後にスタックに残る1つが答え
