# 連結の判定

今回は paiza の「連結の判定」の問題に挑戦！

<br>

# 問題概要
- 無向グラフ が与えられる
- 頂点数 `N`、辺数 `M`
- 各辺は頂点 `a_i` と `b_i` を結ぶ
- 多重辺・自己ループは存在しない
- 連結グラフの定義
    - 任意の頂点 `i`, `j` について
    - `i` から `j` へ辺をたどって到達できる場合、そのグラフは連結
- やること
    - グラフが 連結であるかどうか を判定する
- 入力
    - 1 行目：`N, M`
    - 続く `M` 行：辺の情報 `a_i, b_i`
- 出力
    - 連結であれば `"YES"`
    - 連結でなければ `"NO"`
- 制約
    - 1 ≤ N ≤ 100
    - 1 ≤ M ≤ N × (N−1) / 2
    - 1 ≤ a_i, b_i ≤ N

<br><br>

入力例:
```
4 2
1 2
3 2
```

出力例:
```
NO
```
<br>

https://paiza.jp/works/mondai/a_rank_level_up_problems/a_rank_graph_boss

<br><br><br><br><br>

# ✅OK例：
```js
const rl = require('readline').createInterface({ input: process.stdin });

const lines = [];

rl.on('line', line => lines.push(line));

rl.on('close', () => {
    const [N, M] = lines[0].split(' ').map(Number);
    const points = lines.slice(1).map(p => p.split(' ').map(Number));
    
    const grapth = Array.from({ length: N }, () => []);
    for (const p of points) {
        const [a, b] = p;
        grapth[a-1].push(b-1);
        grapth[b-1].push(a-1);
    }
    
    const visited = Array(N).fill(false);
    const queue = [];
    
    visited[0] = true;
    queue.push(0);
    
    while (queue.length !== 0) {
        const now = queue.shift();
        
        for (const next of grapth[now]) {
            if (!visited[next]) {
                visited[next] = true;
                queue.push(next);
            }
        }
    }
    
    console.log(visited.includes(false) ? 'NO' : 'YES');
});
```
<br>

## 🔍 コードの流れ
- 標準入力をすべて `lines` 配列に読み込む
- 1行目から
    - 頂点数 `N`
    - 辺の数 `M`
        を取得する
- 続く行から辺の情報 (`a, b`) を読み取る
- 隣接リスト形式でグラフを作成する
    （無向グラフなので両方向に辺を追加）
- 各頂点が訪問済み・到達済みかどうかを管理する配列 `visited` を用意する
- 幅優先探索（BFS）用のキュー `queue` を用意する
- 任意の頂点（頂点`0`）を探索開始点として
    - `visited[0] = true`
    - `queue` に入れる
- キューが空になるまで以下を繰り返す
    - キューの先頭の頂点を取り出す
    - その頂点とつながっている頂点を順に調べる
    - まだ訪問していない頂点があれば
        - 訪問済みにする
        - キューに追加する
- 探索終了後、`visited` に `false` が残っているかを確認する
    - すべて `true` なら 連結グラフ → `"YES"`
    - 1つでも `false` があれば 非連結 → `"NO"`

<br><br><br><br><br>

# 📝まとめ
- 連結判定の基本
    - 1 つの頂点から探索して
        すべての頂点に到達できるか を確認すればよい
- 探索方法
    - DFS（深さ優先探索）または BFS（幅優先探索）を使う
    - 今回は BFS を使用
- 実装の要点
    - 隣接リストでグラフを表現する
    - `visited` 配列で「訪問済みか」を管理する
    - 探索開始点は 任意の 1 頂点でよい
- 判定方法
    - 探索後に
        - `visited` に `false` が残っていなければ → 連結
        - 1 つでも残っていれば → 非連結
- 重要な考え方
    - 「連結かどうか」は、グラフ全体を 1 回の探索で覆えるか という問題
