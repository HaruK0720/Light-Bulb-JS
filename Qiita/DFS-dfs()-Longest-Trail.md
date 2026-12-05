# グラフの最長 s,t トレイル

今回は paiza の「グラフの最長 s,t トレイル」の問題に挑戦！
<br>

# 問題概要

- 無向グラフが与えられる
- 頂点は `1 ～ n` の番号がついている
- 自己ループなし・多重辺なし
<br>

〇 入力
- `n` : 頂点数
- `s` : スタート頂点
- `t` : ゴール頂点

その後、各頂点について

- 隣接している頂点の数 `v_i`
- 隣接している頂点の番号

が与えられ、隣接リスト形式でグラフが入力される
<br>

〇 求めるもの

次の条件を満たす トレイル を 1 つ出力する
<br>

トレイルの条件

- 始点は `s`
- 終点は `t`
- 同じ辺は2回使えない
- 頂点は何回通ってもよい

さらに重要な条件
- `s` と `t` は途中で再登場してもよい
- `t` に到達しても探索は終わらない
- 最終的に `t` で終わればOK

例：
```
s → ... → t → ... → t
```
のような経路も 有効
<br>

〇 出力
- `s` → `t` のトレイルのうち
- 通る頂点数が最大のもの

を1つ出力

<br><br>

入力例:
```
5 1 4
2
2 5
3
1 3 5
3
2 4 5
2
3 5
4
1 2 3 4
```
出力例:
```
1 5 3 2 5 4
```
<br>

https://paiza.jp/works/mondai/graph_dfs_problems/graph_dfs__trail_one_step3

<br><br><br><br><br>

# ✅OK例：
```js
const rl = require('readline').createInterface({ input: process.stdin });

const lines = [];
rl.on('line', line => lines.push(line));

rl.on('close', () => {
    const [n, s, t] = lines[0].split(' ').map(Number);
    
    const graph = [];
    
    for (let i = 2; i <= n * 2; i++) {
        if (i % 2 === 0) {
            graph.push(lines[i].split(' ').map(Number));
        }
    }
    
    const visit = Array.from({ length: n+1 }, () => Array(n+1).fill(false));
    const trails = [];
    
    function dfs(v, trail, edges) {
        for (const next of graph[v - 1]) {
            if (!edges[v][next]) {
                edges[v][next] = true;
                edges[next][v] = true;
                
                trail.push(next);
                
                if (next === t) {
                    trails.push([...trail]);
                    dfs(next, trail, edges); // t を通過して探索
                } else {
                    dfs(next, trail, edges);
                }
                
                edges[v][next] = false;
                edges[next][v] = false;
                
                trail.pop();
            }
        }
    }
    
    dfs(s, [s], visit);
    
    let ans;
    let max = -Infinity;
    
    for (const a of trails) {
        if (a.length > max) {
            max = a.length;
            ans = a.join(' ');
        }
    }
    
    console.log(ans);
});
```
<br>

## 🔍コードの流れ
① 入力を読み取る
- 1行目から
    - 頂点数 `n`
    - 始点 `s`
    - 終点 `t`
        を取得する
<br>

② グラフ（隣接リスト）を作る
- 各頂点の隣接頂点を配列に格納
- `graph[i]` に 頂点 `i+1` の隣接頂点が入る
<br>

③ 辺の使用状況を管理する配列を作る
- `visit[a][b]`
- 辺 `a` → `b` を使ったかを記録
- 無向グラフなので
    - `visit[a][b]`
    - `visit[b][a]`
        を両方更新する
<br>

④ トレイル保存用の配列を用意
- `trails`
- 見つかった `s` → `t` のトレイルを保存する
<br>

⑤ DFSを開始
- `dfs(s, [s], visit)` を呼び出す

引数の意味
- `v` → 現在の頂点
- `trail` → 通ってきた頂点の配列
- `edges` → 使用済みの辺
<br>

⑥ 現在の頂点の隣接頂点を調べる
- `graph[v - 1]` にある頂点を順番に見る
<br>

⑦ その辺がまだ使われていないか確認
- `edges[v][next]` が `false` のときだけ進める
<br>

⑧ 辺を使用済みにする
- `edges[v][next] = true`
- `edges[next][v] = true`
<br>

⑨ 次の頂点をトレイルに追加
- `trail.push(next)`
<br>

⑩ `t` に到達したか確認
- もし、`next === t` なら
- 現在の `trail` をコピーして保存
    - `trails.push([…trail])`
<br>

⑪ 探索を続ける

- この問題では `t` を通過点としても使える
- そのため、`t` に到達しても、さらに DFS を続ける
<br>

⑫ 探索後に状態を元に戻す
- 辺を未使用に戻す
    - `edges[v][next] = false`
    - `edges[next][v] = false`
- `trail` の最後の頂点を削除
    - `trail.pop()`
<br>

⑬ 見つかったトレイルの中から最長を探す
- `trails` を順番に調べる
- 配列の長さを比較する
<br>

⑭ 最長トレイルを出力
- `join(" ")` で
- スペース区切りの文字列にして出力
<br><br><br><br><br>

# 📝まとめ

前問と違い、`s` と `t` は端点だけでなく通過点としても扱える
