# 💡Light-Bulb-JS
💡をタイトルにつけている自分のQiitaの記事を中心によく振り返って参照する記事の一覧を作成。

https://qiita.com/Haru_K0720

## 技術別に探す

記事名はQiitaの原題です。コード名から探すときは、このページ内で `constructor()` や `matchAll()` などを検索できます。

[クラス・オブジェクト](#クラスオブジェクト) · [配列・反復](#配列反復) · [文字列・正規表現](#文字列正規表現) · [Map・Set](#mapset) · [スタック・キュー・ヒープ・ハッシュ](#スタックキューヒープハッシュ) · [ソート・二分探索](#ソート二分探索) · [グラフ・探索・全探索](#グラフ探索全探索) · [DP・累積和・区間処理](#dp累積和区間処理) · [数値・ビット演算](#数値ビット演算) · [入出力・日付・表示](#入出力日付表示) · [全記事](#記事一覧)

### クラス・オブジェクト

`class` · `new` · `constructor()` · `extends` · `super()` · `static` · `this`

- [クラスって何？（構造体の作成）](Qiita/What%20Is%20a%20Class%3F%20%28Creating%20Structures%29.md)
- [コンストラクタ](Qiita/constructor%28%29.md)
- [クラスの継承 (追記：ブラケット記法)](Qiita/class-extends-super%28%29-Bracket-Notation.md)
- [静的メンバ](Qiita/class-static.md)
- [構造体の更新 💡カプセル化 ＋ #プライベートフィールド](Qiita/Class-Private-Fields-changeName%28%29.md)
- [構造体の整列 　 (mapで宣言＆配列生成） ＋💡おまけ：インスタンスメソッド](Qiita/class-map-array-Instance%20Methods.md)
- [オブジェクト と 配列・順番の保証、for…in（経理）](Qiita/for%E2%80%A6in-Object.entries%28%29-Key-Order.md)

### 配列・反復

`Array.from()` · `map()` · `filter()` · `reduce()` · `every()` · `splice()` · `slice()`

- [Array.from() でループ不要！ (A, B) をN回出力するスマートな方法](Qiita/Array-from%28%29.md)
- [平均以上の数を列挙　reduce()とfilter()](Qiita/reduce-filter.md)
- [五目並べ(横) .every()メソッド](Qiita/every%28%29-Gomoku.md)
- [指定の位置への要素の追加 ： splice()](Qiita/splice%28%29-slice%28%29-toSpliced%28%29.md)
- [なぜsort()で全部変わる？参照・アドレス・コピーをまとめて理解！](Qiita/reference-address-copy.md)
- [今風のJavaScriptコードを理解したい！：イテレータ、メソッドチェーン、アロー関数、そして新しい書き方](Qiita/iter.md)

### 文字列・正規表現

`includes()` · `RegExp` · `matchAll()` · `replace()` · `padStart()` · `padEnd()`

- [includes()で文字列検索をスッキリ解決！](Qiita/includes%28%29-String-Search.md)
- [文字列の抽出　RegExp・matchAll](Qiita/RegExp-matchAll.md)
- [変数を正規表現に組み込みたい場合・先読みアサーション （ new RegExp() ・ ?= ）](Qiita/new%20RegExp%28%29-Lookahead.md)
- [実験データの表記の訂正 0と.の大暴走を止めろ！](Qiita/replace%28%29-split%28%29-Decimal-Normalization.md)
- [padStart() でゼロ埋めをスマートに！](Qiita/padStart%28%29.md)
- [【条件判定 3】過剰コンプライアンス　padEnd()](Qiita/padEnd%28%29-String-Masking.md)

### Map・Set

`Map.get()` · `Map.keys()` · `Map.delete()` · `Map.clear()` · `Set`

- [📌 Set と Map の違いまとめ (JavaScript)  　初心者なりにまとめてみた！](Qiita/Set%26Map.md)
- [辞書検索をスマート化する　Map.get() ?? -1](Qiita/Map.get%28%29%20%3F%3F%20-1.md)
- [単語のカウントFINAL問題　Map.keys()でシンプルに！](Qiita/Map.keys%28%29-Word-Count.md)
- [連想配列(query) 　delete(),  clear()](Qiita/Map.delete%28%29-Map.clear%28%29.md)
- [2つの入力値を工夫して Map() のキーに？！　（銀行, find()）](Qiita/Map-Composite-Key-find%28%29.md)

### スタック・キュー・ヒープ・ハッシュ

`push()` · `pop()` · `shift()` · `MinHeap` · `hash`

- [括弧列](Qiita/Stack-push%28%29-pop%28%29-Brackets.md)
- [逆ポーランド記法](Qiita/Stack-pop%28%29-Reverse-Polish-Notation.md)
- [「ある数でつくられた数列」を解くために：part5　💡ヒープ (JSのクラスで再現/解説)](Qiita/MinHeap-_bubbleUp%28%29-_bubbleDown%28%29.md)
- [ハッシュテーブル(チェイン法)](Qiita/HashTable-Chaining-H%28%29.md)
- [ハッシュテーブル(オープンアドレス法)](Qiita/HashTable-Open-Addressing-H%28%29.md)

### ソート・二分探索

`bubble_sort()` · `selection_sort()` · `insertion_sort()` · `lowerBound()`

- [💡バブルソート](Qiita/bubble_sort%28%29.md)
- [💡選択ソート](Qiita/selection_sort%28%29.md)
- [💡挿入ソート](Qiita/insertion_sort%28%29.md)
- [アイドルグループ　>>1（ビットシフト）](Qiita/Binary-Search-lowerBound%28%29-splice%28%29.md)
- [文字列の出現回数をentries()とlocaleCompare()でスッキリ解決！](Qiita/entries%28%29-localeCompare%28%29.md)

### グラフ・探索・全探索

`DFS` · `BFS` · `隣接リスト` · `順列` · `ビットマスク`

- [グラフの s,t パス　💡DFS](Qiita/DFS-dfs%28%29-path.md)
- [💡幅優先探索（BFS） (paiza:陣取りの結末)](Qiita/BFS-queue.shift%28%29-grid.md)
- [重みあり有向グラフの隣接行列と隣接リスト](Qiita/Weighted-Graph-Adjacency-Matrix-List.md)
- [【全探索 4】ストラックアウト　順列](Qiita/Permutations-permute%28%29.md)
- [💡bit全探索　（【全探索 2】コップの水 ）](Qiita/Bitmask-Exhaustive-Search.md)

### DP・累積和・区間処理

`部分和` · `最長増加部分列` · `累積和` · `imos` · `しゃくとり法`

- [図(木構造)で理解する！「階段の上り方 1 」](Qiita/Staircase-DP.md)
- [部分和問題 2 💡](Qiita/Subset-Sum-dp-descending.md)
- [最長部分増加列](Qiita/Longest-Increasing-Subsequence-dp.md)
- [高速解法！累積和で「区間和」が一瞬に！？](Qiita/Prefix-Sum-rangeSum%28%29.md)
- [二次元累積和](Qiita/2D-Prefix-Sum-prefixSum%28%29.md)
- [💡imos法（区間への足し算）](Qiita/Imos-Difference-Array.md)
- [💡しゃくとり法（最短の区間）](Qiita/Sliding-Window-Min-Length.md)

### 数値・ビット演算

`BigInt()` · `XOR` · `基数変換` · `gcd()` · `繰り返し二乗法`

- [JavaScriptで超巨大数を扱う！　Number()で桁落ち？ BigInt()も罠？](Qiita/BigInt%28%29.md)
- [排他的論理和( XOR )の基本 ^](Qiita/XOR.md)
- [10 進数から M 進数に変換](Qiita/Convert%20from%20base%2010%20to%20base%20M.md)
- [ユークリッドの互除法 と 再帰 (最大公約数)](Qiita/Euclidean-Algorithm-gcd%28%29.md)
- [💡繰り返し二乗法 (べき乗の計算)](Qiita/Binary-Exponentiation-BigInt.md)

### 入出力・日付・表示

`fs.readFileSync()` · `process.stdout.write()` · `Date` · `toFixed()`

- [fs.readFileSync() + Math.max()　標準入力と最大値の求め方を学んだ！](Qiita/fs.readFileSync%28%29-Math.max%28%29.md)
- [process.stdout.write() vs repeat() 最適解はどっち？](Qiita/process-stdout-write%28%29-repeat%28%29.md)
- [曜日判定 Date](Qiita/date.md)
- [toFixed(3) で小数フォーマットを爆速攻略！](Qiita/toFixed%28%29-Math-round%28%29.md)

## 記事一覧

- 💡バブルソート
  [qiita](https://qiita.com/Haru_K0720/items/48fc48ccfb4f33c731e1)
  [git](Qiita/bubble_sort%28%29.md)

- 💡選択ソート
  [qiita](https://qiita.com/Haru_K0720/items/1bda19898d132ed5a37e)
  [git](Qiita/selection_sort%28%29.md)

- 💡挿入ソート
  [qiita](https://qiita.com/Haru_K0720/items/dae3c0dbabab709af20c)
  [git](Qiita/insertion_sort%28%29.md)

- グラフの最長 s,t トレイル
  [qiita](https://qiita.com/Haru_K0720/items/027ada1b598decc2315f)
  [git](Qiita/DFS-dfs%28%29-Longest-Trail.md)

- グラフの s,t パス　💡DFS
  [qiita](https://qiita.com/Haru_K0720/items/964a10732787649ed110)
  [git](Qiita/DFS-dfs%28%29-path.md)

- 括弧列
  [qiita](https://qiita.com/Haru_K0720/items/94daebc501040e87afb8)
  [git](Qiita/Stack-push%28%29-pop%28%29-Brackets.md)

- 逆ポーランド記法
  [qiita](https://qiita.com/Haru_K0720/items/ab38ea6122dc79bd99ed)
  [git](Qiita/Stack-pop%28%29-Reverse-Polish-Notation.md)

- ハッシュテーブル(チェイン法)
  [qiita](https://qiita.com/Haru_K0720/items/c4c98a2f8df4978232d5)
  [git](Qiita/HashTable-Chaining-H%28%29.md)

- ハッシュテーブル(オープンアドレス法)
  [qiita](https://qiita.com/Haru_K0720/items/22b236273123c6123f82)
  [git](Qiita/HashTable-Open-Addressing-H%28%29.md)

- 文字列のハッシュ
  [qiita](https://qiita.com/Haru_K0720/items/5806a95ed2db2859822b)
  [git](Qiita/String-Hash-hash%28%29.md)

- 💡ハッシュ関数とは
  [qiita](https://qiita.com/Haru_K0720/items/b7803d25ea80ce2939c1)
  [git](Qiita/Hash-function-mod.md)

- K ボナッチ数列
  [qiita](https://qiita.com/Haru_K0720/items/418065b496dee08de4fc)
  [git](Qiita/KBonacci-Prefix-Sum-Recurrence.md)

- 「ある数でつくられた数列」を解くために：part5　💡ヒープ (JSのクラスで再現/解説)
  [qiita](https://qiita.com/Haru_K0720/items/73d2937b0a35a37d9a76)
  [git](Qiita/MinHeap-_bubbleUp%28%29-_bubbleDown%28%29.md)

- 「ある数でつくられた数列」を解くために:part4　💡ヒープ
  [qiita](https://qiita.com/Haru_K0720/items/7ddd5a749230572d2bbf)
  [git](Qiita/MinHeap-Set.has%28%29-sequence.md)

- 「落ちものシミュレーション」を解くために : part2　※番兵値
  [qiita](https://qiita.com/Haru_K0720/items/78edee58cd67881294b6)
  [git](Qiita/Array.fill%28%29-Sentinel.md)

- 日別訪問者数の最大平均区間(large)　スライドウィンドウ
  [qiita](https://qiita.com/Haru_K0720/items/0da8a333db9298596c69)
  [git](Qiita/Sliding-Window-Fixed-Length.md)

- 連結の判定
  [qiita](https://qiita.com/Haru_K0720/items/ba813d8958e0daa1a69b)
  [git](Qiita/BFS-Connectivity-queue.shift%28%29.md)

- 重みあり有向グラフの隣接行列と隣接リスト
  [qiita](https://qiita.com/Haru_K0720/items/53e67b79eef55c66def6)
  [git](Qiita/Weighted-Graph-Adjacency-Matrix-List.md)

- ユークリッドの互除法 と 再帰 (最大公約数)
  [qiita](https://qiita.com/Haru_K0720/items/a99583be7c040c374874)
  [git](Qiita/Euclidean-Algorithm-gcd%28%29.md)

- 💡繰り返し二乗法 (べき乗の計算)
  [qiita](https://qiita.com/Haru_K0720/items/de8d8c1ea97fb3cb51d2)
  [git](Qiita/Binary-Exponentiation-BigInt.md)

- 💡imos法（区間への足し算）
  [qiita](https://qiita.com/Haru_K0720/items/cb5bea78b00ac1ae046e)
  [git](Qiita/Imos-Difference-Array.md)

- 💡しゃくとり法（最短の区間）
  [qiita](https://qiita.com/Haru_K0720/items/8b4fdcda613f0083ac8d)
  [git](Qiita/Sliding-Window-Min-Length.md)

- 💡幅優先探索（BFS） (paiza:陣取りの結末)
  [qiita](https://qiita.com/Haru_K0720/items/330881570299201e9d0f)
  [git](Qiita/BFS-queue.shift%28%29-grid.md)

- 移動が可能かの判定・幅のある移動
  [qiita](https://qiita.com/Haru_K0720/items/ccc2aa176f8702b7cf0a)
  [git](Qiita/Grid-Movement-Direction-Object.md)

- 3Dプリンタ
  [qiita](https://qiita.com/Haru_K0720/items/a26b3fe966d3f07fc738)
  [git](Qiita/3DArray-Array.from%28%29-fill%28%29.md)

- 【計算 2】疑似乱数
  [qiita](https://qiita.com/Haru_K0720/items/cd1cecc2f8f49241ba52)
  [git](Qiita/Pseudo-Random-seed-pow.md)

- 【全探索 4】ストラックアウト　順列
  [qiita](https://qiita.com/Haru_K0720/items/eaa0a096158d8134073c)
  [git](Qiita/Permutations-permute%28%29.md)

- 💡bit全探索　（【全探索 2】コップの水 ）
  [qiita](https://qiita.com/Haru_K0720/items/c179276c3b2d5466ddc4)
  [git](Qiita/Bitmask-Exhaustive-Search.md)

- 【条件判定 3】過剰コンプライアンス　padEnd()
  [qiita](https://qiita.com/Haru_K0720/items/e0841c700e742821d670)
  [git](Qiita/padEnd%28%29-String-Masking.md)

- 五目並べ(横) .every()メソッド
  [qiita](https://qiita.com/Haru_K0720/items/262d61d09cb72e618d06)
  [git](Qiita/every%28%29-Gomoku.md)

- 変数を正規表現に組み込みたい場合・先読みアサーション （ new RegExp() ・ ?= ）
  [qiita](https://qiita.com/Haru_K0720/items/be01420b609b9c62e666)
  [git](Qiita/new%20RegExp%28%29-Lookahead.md)

- 部分和問題 3
  [qiita](https://qiita.com/Haru_K0720/items/1845339ef8f2ee4b1fe8)
  [git](Qiita/Subset-Sum-dp-Math.min%28%29.md)

- 部分和問題 2 💡
  [qiita](https://qiita.com/Haru_K0720/items/7cf31b6af15947e88d27)
  [git](Qiita/Subset-Sum-dp-descending.md)

- 最長部分増加列
  [qiita](https://qiita.com/Haru_K0720/items/7eaf72c336466fa08263)
  [git](Qiita/Longest-Increasing-Subsequence-dp.md)

- 【最安値】最安値を達成するには 
  [qiita](https://qiita.com/Haru_K0720/items/c5916314a50827a90e3c)
  [git](Qiita/DP-Min-Cost-At-Least.md)

- 図(木構造)で理解する！「階段の上り方 1 」
  [qiita](https://qiita.com/Haru_K0720/items/569bfbf985da00095a5a)
  [git](Qiita/Staircase-DP.md)

- 平方分割
  [qiita](https://qiita.com/Haru_K0720/items/217b0c9a0363c79e8f8d)
  [git](Qiita/Sqrt-Decomposition-blockMax.md)

- 二次元累積和
  [qiita](https://qiita.com/Haru_K0720/items/e2d7549f385809d92023)
  [git](Qiita/2D-Prefix-Sum-prefixSum%28%29.md)

- 高速解法！累積和で「区間和」が一瞬に！？
  [qiita](https://qiita.com/Haru_K0720/items/9b8af121000d9ab304ed)
  [git](Qiita/Prefix-Sum-rangeSum%28%29.md)

- オブジェクト と 配列・順番の保証、for…in（経理）
  [qiita](https://qiita.com/Haru_K0720/items/0607abbd2ad92e92fedd)
  [git](Qiita/for%E2%80%A6in-Object.entries%28%29-Key-Order.md)

- 2つの入力値を工夫して Map() のキーに？！　（銀行, find()）
  [qiita](https://qiita.com/Haru_K0720/items/5709ec6c75501549ffa5)
  [git](Qiita/Map-Composite-Key-find%28%29.md)

- アイドルグループ　>>1（ビットシフト）
  [qiita](https://qiita.com/Haru_K0720/items/c66642fb9ee776a4f30e)
  [git](Qiita/Binary-Search-lowerBound%28%29-splice%28%29.md)

- 連想配列(query) 　delete(),  clear()
  [qiita](https://qiita.com/Haru_K0720/items/c6ba6aa48a1abc1f13c5)
  [git](Qiita/Map.delete%28%29-Map.clear%28%29.md)

- 先頭の要素の削除　shift()
  [qiita](https://qiita.com/Haru_K0720/items/8bc73c5f75b17f4e5e9f)
  [git](Qiita/shift%28%29-splice%28%29-slice%28%29.md)

- 指定の位置への要素の追加 ： splice()
  [qiita](https://qiita.com/Haru_K0720/items/36b9c7968101b0d98ddf)
  [git](Qiita/splice%28%29-slice%28%29-toSpliced%28%29.md)

- 静的メンバ
  [qiita](https://qiita.com/Haru_K0720/items/86427125fe26faf70b40)
  [git](Qiita/class-static.md)

- デフォルト引数
  [qiita](https://qiita.com/Haru_K0720/items/435a1c4fcbaf6a02fe70)
  [git](Qiita/Default-Parameters.md)

- クラスの継承 (追記：ブラケット記法)
  [qiita](https://qiita.com/Haru_K0720/items/fa04c029459e8207fb8e)
  [git](Qiita/class-extends-super%28%29-Bracket-Notation.md)

- コンストラクタ
  [qiita](https://qiita.com/Haru_K0720/items/51049234d27bf5c9fbf4)
  [git](Qiita/constructor%28%29.md)

- 構造体の更新 💡カプセル化 ＋ #プライベートフィールド
  [qiita](https://qiita.com/Haru_K0720/items/12510c980605058d7344)
  [git](Qiita/Class-Private-Fields-changeName%28%29.md)

- 曜日判定 Date
  [qiita](https://qiita.com/Haru_K0720/items/5130ba765431f0f62335)
  [git](https://github.com/HaruK0720/Light-Bulb-JS/blob/main/Qiita/date.md)

- 巨大な数のかけ算（文字列処理）
  [qiita](https://qiita.com/Haru_K0720/items/dadb333d90aac005b474)
  [git](Qiita/String-Multiplication-carry.md)

- 実験データの表記の訂正 0と.の大暴走を止めろ！
  [qiita](https://qiita.com/Haru_K0720/items/9a65a55414724442ce2c)
  [git](Qiita/replace%28%29-split%28%29-Decimal-Normalization.md)

- 単語のカウントFINAL問題　Map.keys()でシンプルに！
  [qiita](https://qiita.com/Haru_K0720/items/b0421e76204b4acc05e0)
  [git](Qiita/Map.keys%28%29-Word-Count.md)

- すべての "行の長さと値が不定" な 2 次元配列の出力
  [qiita](https://qiita.com/Haru_K0720/items/d2e5af29aa3503c5dbf6)
  [git](Qiita/values%28%29-next%28%29-slice%28%29-Jagged-Array.md)

- 🗝️ Map のキー、型変換でミスった！
  [qiita](https://qiita.com/Haru_K0720/items/6d7467dbc41c472dff36)
  [git](Qiita/Map-Key-Type-Number%28%29-sort%28%29.md)

- includes()で文字列検索をスッキリ解決！
  [qiita](https://qiita.com/Haru_K0720/items/84cdf5ad5576f0b38b3e)
  [git](Qiita/includes%28%29-String-Search.md)

- fs.readFileSync() + Math.max()　標準入力と最大値の求め方を学んだ！
  [qiita](https://qiita.com/Haru_K0720/items/d5019aeaab3f735871b3)
  [git](Qiita/fs.readFileSync%28%29-Math.max%28%29.md)

- 構造体の整列 　 (mapで宣言＆配列生成） ＋💡おまけ：インスタンスメソッド
  [qiita](https://qiita.com/Haru_K0720/items/59ecb1a1a3128f3cca96)
  [git](https://github.com/HaruK0720/Light-Bulb-JS/blob/main/Qiita/class-map-array-Instance%20Methods.md)

- 構造体の検索　（続 クラス・インスタンス）
  [qiita](https://qiita.com/Haru_K0720/items/e50fc092b99b719647bf)
  [git](https://github.com/HaruK0720/Light-Bulb-JS/blob/main/Qiita/Searching%20for%20Structures%20%28Continued%3A%20Classes%20and%20Instances%29.md)

- クラスって何？（構造体の作成）
  [qiita](https://qiita.com/Haru_K0720/items/813defd44fa2e2012227)
  [git](https://github.com/HaruK0720/Light-Bulb-JS/blob/main/Qiita/What%20Is%20a%20Class%3F%20%28Creating%20Structures%29.md)

- 背の順　　おまけ：オブジェクト
  [qiita](https://qiita.com/Haru_K0720/items/b5ab0e5b3c8984a38c76)
  [git](https://github.com/HaruK0720/Light-Bulb-JS/blob/main/Qiita/Object.md)

- reduceの使い方（荷物検査）
  [qiita](https://qiita.com/Haru_K0720/items/a3394425a2b1bcae5d51)
  [git](https://github.com/HaruK0720/Light-Bulb-JS/blob/main/Qiita/reduce-2.md)

- 文字列の抽出　RegExp・matchAll
  [qiita](https://qiita.com/Haru_K0720/items/eea8d058404ed74ddf4e)
  [git](https://github.com/HaruK0720/Light-Bulb-JS/blob/main/Qiita/RegExp-matchAll.md)

- 1を数えよ（2進数）
  [qiita](https://qiita.com/Haru_K0720/items/55fd00e0e0cd0e364f9a)
  [git](https://github.com/HaruK0720/Light-Bulb-JS/blob/main/Qiita/binary.md)

- 野球の審判　switch
  [qiita](https://qiita.com/Haru_K0720/items/ba1638015aa9e8f168fd)
  [git](https://github.com/HaruK0720/Light-Bulb-JS/blob/main/Qiita/switch.md)

- 論理演算子の優先順位
  [qiita](https://qiita.com/Haru_K0720/items/6a9e80593a83ff23716c)
  [git](https://github.com/HaruK0720/Light-Bulb-JS/blob/main/Qiita/Order%20of%20Operations%20for%20Logical%20Operators.md)

- 格子点
  [qiita](https://qiita.com/Haru_K0720/items/3531aadb9e32da79b805)
  [git](https://github.com/HaruK0720/Light-Bulb-JS/blob/main/Qiita/lattice%20point.md)

- log2　因数
  [qiita](https://qiita.com/Haru_K0720/items/c3c7fd3f72af5d1320d8)
  [git](https://github.com/HaruK0720/Light-Bulb-JS/blob/main/Qiita/log2%20factors.md)

- 素数の個数
  [qiita](https://qiita.com/Haru_K0720/items/8676cfa8aae818175218)
  [git](https://github.com/HaruK0720/Light-Bulb-JS/blob/main/Qiita/The%20Number%20of%20Prime%20Numbers.md)

- 転置行列
  [qiita](https://qiita.com/Haru_K0720/items/3903804d1c772644338f)
  [git](https://github.com/HaruK0720/Light-Bulb-JS/blob/main/Qiita/Inverse%20Matrix.md)

- 二重ループ：基本編　積の最大
  [qiita](https://qiita.com/Haru_K0720/items/610699ba1f24c28982c8)
  [git](https://github.com/HaruK0720/Light-Bulb-JS/blob/main/Qiita/Double%20Loops%3A%20Basics%E2%80%94Maximizing%20the%20Product.md)

- 約数の列挙
  [qiita](https://qiita.com/Haru_K0720/items/4a29cbca462123c7a774)
  [git](https://github.com/HaruK0720/Light-Bulb-JS/blob/main/Qiita/numberSort%20unshift.md)

- 約数の個数 と 平方根
  [qiita](https://qiita.com/Haru_K0720/items/b0fb9c4703af6b09d363)
  [git](https://github.com/HaruK0720/Light-Bulb-JS/blob/main/Qiita/Number%20of%20Divisors%20and%20Square%20Roots..md)

- 1 はどこにある？
  [qiita](https://qiita.com/Haru_K0720/items/70affb0e19c96ef25b02)
  [git](https://github.com/HaruK0720/Light-Bulb-JS/blob/main/Qiita/entries%28%29-index-value.md)

- 加算された数列の最大値　.entries()　-Infinity
  [qiita](https://qiita.com/Haru_K0720/items/ef91f02e976942bdc120)
  [git](https://github.com/HaruK0720/Light-Bulb-JS/blob/main/Qiita/entries%28%29%E3%80%80-Infinity.md)

- 階乗の末尾に 0 はいくつ付く？ 　正規表現 vs 5の因子
  [qiita](https://qiita.com/Haru_K0720/items/c43c370ea01b2b5886da)
  [git](https://github.com/HaruK0720/Light-Bulb-JS/blob/main/Qiita/regular%20expression%20-%205os.md)

- 10 進数から M 進数に変換
  [qiita](https://qiita.com/Haru_K0720/items/cd3061fb3b82eebd7f0c)
  [git](https://github.com/HaruK0720/Light-Bulb-JS/blob/main/Qiita/Convert%20from%20base%2010%20to%20base%20M.md)

- 10 進数から 2 進数に変換
  [qiita](https://qiita.com/Haru_K0720/items/34367def89c00629e3a9)
  [git](https://github.com/HaruK0720/Light-Bulb-JS/blob/main/Qiita/Convert%20from%20Decimal%20to%20Binary.md)

- 終了判定 2 と while　　おまけ:対数
  [qiita](https://qiita.com/Haru_K0720/items/3b848d8b38923bd3bf91)
  [git](https://github.com/HaruK0720/Light-Bulb-JS/blob/main/Qiita/while-log.md)

- FizzBuzz問題 いろんな解き方
  [qiita](https://qiita.com/Haru_K0720/items/bbc703effd29d406c8c6)
  [git](https://github.com/HaruK0720/Light-Bulb-JS/blob/main/Qiita/fizz-buzz.md)

- 偶数・奇数カウント【filterとreduceで攻略】
  [qiita](https://qiita.com/Haru_K0720/items/c7fbb4d9aca8192339a6)
  [git](https://github.com/HaruK0720/Light-Bulb-JS/blob/main/Qiita/filter-reduce.md)

- 条件分岐 × 論理式
  [qiita](https://qiita.com/Haru_K0720/items/49e374f3e9435c10abfe)
  [git](https://github.com/HaruK0720/Light-Bulb-JS/blob/main/Qiita/Conditional%20Branching%20%C3%97%20Logical%20Expressions.md)

- 二点間の距離(マンハッタン距離)　Math.abs　
  [qiita](https://qiita.com/Haru_K0720/items/4031fec432a3b1d02362)
  [git](https://github.com/HaruK0720/Light-Bulb-JS/blob/main/Qiita/math-abs.md)

- 平均以上の数を列挙　reduce()とfilter()
  [qiita](https://qiita.com/Haru_K0720/items/d22b7f0cb6530d1cba64)
  [git](https://github.com/HaruK0720/Light-Bulb-JS/blob/main/Qiita/reduce-filter.md)

- なぜsort()で全部変わる？参照・アドレス・コピーをまとめて理解！
  [qiita](https://qiita.com/Haru_K0720/items/05515d1fe13597e8108a)
  [git](https://github.com/HaruK0720/Light-Bulb-JS/blob/main/Qiita/reference-address-copy.md)

- 要素の挿入　spliceの使い方
  [qiita](https://qiita.com/Haru_K0720/items/d05d32e38bc15e473ec7)
  [git](https://github.com/HaruK0720/Light-Bulb-JS/blob/main/Qiita/Inserting%20Elements%3A%20How%20to%20Use%20splice.md)

-  二次元配列の入力
  [qiita](https://qiita.com/Haru_K0720/items/f424dc225f6e3cbadd44)
  [git](https://github.com/HaruK0720/Light-Bulb-JS/blob/main/Qiita/Inputting%20a%20two-dimensional%20array.md)

- 文字列の反転　reverse()
  [qiita](https://qiita.com/Haru_K0720/items/706da33731e425477f56)
  [git](https://github.com/HaruK0720/Light-Bulb-JS/blob/main/Qiita/reversing-a-string-reverse%28%29.md)

- 大文字小文字の反転
  [qiita](https://qiita.com/Haru_K0720/items/0e1381f4a314bc4fc795)
  [git](https://github.com/HaruK0720/Light-Bulb-JS/blob/main/Qiita/toggle-case.md)

- 大文字から小文字への変換
  [qiita](https://qiita.com/Haru_K0720/items/16441f1d2c235be92b68)
  [git](https://github.com/HaruK0720/Light-Bulb-JS/blob/main/Qiita/converting%20uppercase%20to%20lowercase.md)

- 数値から文字列への変換
  [qiita](https://qiita.com/Haru_K0720/items/92bc309913cf9ea9e4d8)
  [git](https://github.com/HaruK0720/Light-Bulb-JS/blob/main/Qiita/converting-numbers-to-strings.md)

- 文字列の書き換え
  [qiita](https://qiita.com/Haru_K0720/items/dd2114d4611b2936918e)
  [git](https://github.com/HaruK0720/Light-Bulb-JS/blob/main/Qiita/string-modification.md)

- 文字列の挿入
  [qiita](https://qiita.com/Haru_K0720/items/534870fe5c2aa411fcbb)
  [git](https://github.com/HaruK0720/Light-Bulb-JS/blob/main/Qiita/Insert-string.md)

- 巨大な数の足し算（文字列処理）　BigInt禁止でどうする!?
  [qiita](https://qiita.com/Haru_K0720/items/028ee8c23b8009bac64e)
  [git](https://github.com/HaruK0720/Light-Bulb-JS/blob/main/Qiita/string-processing-not-BigInt.md)

- 数式の計算（多桁）
  [qiita](https://qiita.com/Haru_K0720/items/ff838ed0d634ff99266e)
  [git](https://github.com/HaruK0720/Light-Bulb-JS/blob/main/Qiita/Calculating-Equations-multi-Digit.md)

- 数式の計算（ 1 桁）
  [qiita](https://qiita.com/Haru_K0720/items/fa546c63fe8b13077a65)
  [git](https://github.com/HaruK0720/Light-Bulb-JS/blob/main/Qiita/Calculating-Equations-1-Digit.md)

- パスワード作成　Mapの柔軟性
  [qiita](https://qiita.com/Haru_K0720/items/d3ea7eea7e5d4f93a119)
  [git](https://github.com/HaruK0720/Light-Bulb-JS/blob/main/Qiita/Map-flexibility.md)

- 数値判定　isNaNの罠に注意せよ！
  [qiita](https://qiita.com/Haru_K0720/items/c9878cf9d6ed6e620fee)
  [git](https://github.com/HaruK0720/Light-Bulb-JS/blob/main/Qiita/isNaN.md)

- 文字列処理：日時分解　　おまけ：イベントリスナー
  [qiita](https://qiita.com/Haru_K0720/items/4bf50e7f59580ccf44ed)
  [git](https://github.com/HaruK0720/Light-Bulb-JS/blob/main/Qiita/event-listener.md)

- 論理演算を用いた計算　 ド・モルガンの法則
  [qiita](https://qiita.com/Haru_K0720/items/727ab170475ab88147c9)
  [git](https://github.com/HaruK0720/Light-Bulb-JS/blob/main/Qiita/logical%20operations-De%20Morgan%27s%20Laws.md)

- 全加算器
  [qiita](https://qiita.com/Haru_K0720/items/e0e1b6fe9e8ca466ea97)
  [git](https://github.com/HaruK0720/Light-Bulb-JS/blob/main/Qiita/full%20adder.md)

- 半加算器
  [qiita](https://qiita.com/Haru_K0720/items/9cf567c7e729fa220734)
  [git](https://github.com/HaruK0720/Light-Bulb-JS/blob/main/Qiita/half-adder.md)

- XNOR 演算の基本 !(A ^ B)
  [qiita](https://qiita.com/Haru_K0720/items/1032285c3e32229448e2)
  [git](https://github.com/HaruK0720/Light-Bulb-JS/blob/main/Qiita/XNOR.md)

- NOR 演算の基本 !(A | B) 　　おまけ:| と || の違い
  [qiita](https://qiita.com/Haru_K0720/items/22bc5a8f113304da17cd)
  [git](https://github.com/HaruK0720/Light-Bulb-JS/blob/main/Qiita/NOR.md)

- NAND 演算の基本 !(A & B)
  [qiita](https://qiita.com/Haru_K0720/items/e7b9d2ab4dae7bfb57ec)
  [git](https://github.com/HaruK0720/Light-Bulb-JS/blob/main/Qiita/NAND.md)

- 排他的論理和( XOR )の基本 ^
  [qiita](https://qiita.com/Haru_K0720/items/8e1faed26b3acaae8920)
  [git](https://github.com/HaruK0720/Light-Bulb-JS/blob/main/Qiita/XOR.md)

- 否定( NOT )の基本 !  (+単項プラス)
  [qiita](https://qiita.com/Haru_K0720/items/a58be21370545dc1eadd)
  [git](https://github.com/HaruK0720/Light-Bulb-JS/blob/main/Qiita/NOT-%2B.md)

- 論理和( OR )の基本 |
  [qiita](https://qiita.com/Haru_K0720/items/83b96b28b7959076df06)
  [git](https://github.com/HaruK0720/Light-Bulb-JS/blob/main/Qiita/OR.md)

- 論理積( AND )の基本 &
  [qiita](https://qiita.com/Haru_K0720/items/139a7d5794644a284446)
  [git](https://github.com/HaruK0720/Light-Bulb-JS/blob/main/Qiita/AND.md)

- .sort()でハマらない方法：Set×BigIntは比較関数必須！
  [qiita](https://qiita.com/Haru_K0720/items/87dd6b87c8cb6c44e169)
  [git](https://github.com/HaruK0720/Light-Bulb-JS/blob/main/Qiita/sort-Set-BigInt.md)

- 重複を削除する手法 【比較、Set()】
  [qiita](https://qiita.com/Haru_K0720/items/676c5b7f6d3cb556bde4)
  [git](https://github.com/HaruK0720/Light-Bulb-JS/blob/main/Qiita/Duplication-set.md)

- 辞書検索をスマート化する　Map.get() ?? -1
  [qiita](https://qiita.com/Haru_K0720/items/b2c2b9bb82ffca70809d)
  [git](https://github.com/HaruK0720/Light-Bulb-JS/blob/main/Qiita/Map.get%28%29%20%3F%3F%20-1.md)

- JavaScriptで超巨大数を扱う！　Number()で桁落ち？ BigInt()も罠？
  [qiita](https://qiita.com/Haru_K0720/items/3eb4daa9a52bc0e1fb0e)
  [git](https://github.com/HaruK0720/Light-Bulb-JS/blob/main/Qiita/BigInt%28%29.md)

- 文字列の出現回数をentries()とlocaleCompare()でスッキリ解決！
  [qiita](https://qiita.com/Haru_K0720/items/dbd05ca9e8b3cb00b73c)
  [git](https://github.com/HaruK0720/Light-Bulb-JS/blob/main/Qiita/entries%28%29-localeCompare%28%29.md)

- 英小文字の出現回数【Mapか配列か】charCodeAt()
  [qiita](https://qiita.com/Haru_K0720/items/bcbb9b32ba1b13c77972)
  [git](https://github.com/HaruK0720/Light-Bulb-JS/blob/main/Qiita/charCodeAt%28%29.md)

- 動的配列！push/popで配列を自在に操ろう！
  [qiita](https://qiita.com/Haru_K0720/items/4d147c6972ebdb036bd4)
  [git](https://github.com/HaruK0720/Light-Bulb-JS/blob/main/Qiita/push-pop.md)

- 配列そのまま渡してない？Math.max()の正しい使い方。スプレッド構文 (...) ってなに？
  [qiita](https://qiita.com/Haru_K0720/items/e47f3e601e3d0e672a66)
  [git](https://github.com/HaruK0720/Light-Bulb-JS/blob/main/Qiita/Math-max-SpreadSyntax.md)

- {} の扱いに関するミス！　→　✅ {} の意味と使い方をまとめた！
  [qiita](https://qiita.com/Haru_K0720/items/5a608ff26abd36e5287f)
  [git](https://github.com/HaruK0720/Light-Bulb-JS/blob/main/Qiita/%7B%7D.md)

- 宝くじの当選判定を作ろう！　正規表現 vs slice()
  [qiita](https://qiita.com/Haru_K0720/items/e7f64d31203559408a78)
  [git](https://github.com/HaruK0720/Light-Bulb-JS/blob/main/Qiita/slice%28-4%29.md)

- 📌 Set と Map の違いまとめ (JavaScript)  　初心者なりにまとめてみた！
  [qiita](https://qiita.com/Haru_K0720/items/b3e866883836723da85e)
  [git](https://github.com/HaruK0720/Light-Bulb-JS/blob/main/Qiita/Set%26Map.md)

- indexOf で一発検索！ループ不要の解決法
  [qiita](https://qiita.com/Haru_K0720/items/998f9b373a4acb674010)
  [git](https://github.com/HaruK0720/Light-Bulb-JS/blob/main/Qiita/indexOf.md)

- Setとsizeで単語数を取得！
  [qiita](https://qiita.com/Haru_K0720/items/2f886d264d8916943e0e)
  [git](https://github.com/HaruK0720/Light-Bulb-JS/blob/main/Qiita/size.md)

- 重複単語をスマートに処理！Setで処理を速く！
  [qiita](https://qiita.com/Haru_K0720/items/bafa6a145d0f3e50c132)
  [git](https://github.com/HaruK0720/Light-Bulb-JS/blob/main/Qiita/Set.md)

- 九九表を罫線入りで出力 を Array.from()と.repeat() でスマートに！
  [qiita](https://qiita.com/Haru_K0720/items/5298652aa5eb044876d8)
  [git](https://github.com/HaruK0720/Light-Bulb-JS/blob/main/Qiita/Array-from%28%29%26repeat%28%29.md)

- Array.from() でループ不要！ (A, B) をN回出力するスマートな方法
  [qiita](https://qiita.com/Haru_K0720/items/20dcee39cbd632668cd2)
  [git](https://github.com/HaruK0720/Light-Bulb-JS/blob/main/Qiita/Array-from%28%29.md)

- toFixed(3) で小数フォーマットを爆速攻略！
  [qiita](https://qiita.com/Haru_K0720/items/d1d0c453e5b1f47bbcf4)
  [git](https://github.com/HaruK0720/Light-Bulb-JS/blob/main/Qiita/toFixed%28%29-Math-round%28%29.md)

- toLocaleString() vs 正規表現 - 3桁区切りの最適解はどっち？
  [qiita](https://qiita.com/Haru_K0720/items/038fb6d58697974184b3)
  [git](https://github.com/HaruK0720/Light-Bulb-JS/blob/main/Qiita/toLocaleString%28%29.md)

- 3桁区切りを極める！正規表現 vs forループ
  [qiita](https://qiita.com/Haru_K0720/items/8ee9d70c8acbd8d3a8b7)
  [git](https://github.com/HaruK0720/Light-Bulb-JS/blob/main/Qiita/match%28%29-RegExp.md)

- Array(10).keys()でスマートに連続数を出力する方法
  [qiita](https://qiita.com/Haru_K0720/items/c3dbf2143be5574db23f)
  [git](https://github.com/HaruK0720/Light-Bulb-JS/blob/main/Qiita/Array%2810%29-keys%28%29.md)

- join("\n") で改行出力！もう console.log() 連打しない
  [qiita](https://qiita.com/Haru_K0720/items/c4abd7190a24746ae821)
  [git](https://github.com/HaruK0720/Light-Bulb-JS/blob/main/Qiita/join%28%22%5Cn%22%29.md)

- process.stdout.write() vs repeat() 最適解はどっち？
  [qiita](https://qiita.com/Haru_K0720/items/87946b62728a59369ccf)
  [git](https://github.com/HaruK0720/Light-Bulb-JS/blob/main/Qiita/process-stdout-write%28%29-repeat%28%29.md)

- Math.min() + スプレッド構文で最小値取得を最適化
  [qiita](https://qiita.com/Haru_K0720/items/4324cfc814043834ac31)
  [git](https://github.com/HaruK0720/Light-Bulb-JS/blob/main/Qiita/Math-min-Spread.md)

- for か while か？使い分けは目的に合わせて
  [qiita](https://qiita.com/Haru_K0720/items/229fd85695ec30df7ce6)
  [git](https://github.com/HaruK0720/Light-Bulb-JS/blob/main/Qiita/for-while.md)

- forループ vs Map！検索を最適化する方法（辞書の基本問題）
  [qiita](https://qiita.com/Haru_K0720/items/81d5e04a009d1cf71eb1)
  [git](https://github.com/HaruK0720/Light-Bulb-JS/blob/main/Qiita/for-Map-search.md)

- Mapでダメージ管理！（辞書のデータ更新）
  [qiita](https://qiita.com/Haru_K0720/items/970a2eb1dcb0ca3f0ad5)
  [git](https://github.com/HaruK0720/Light-Bulb-JS/blob/main/Qiita/Map-data-update.md)

- Map の辞書順ソートでハマらない方法
  [qiita](https://qiita.com/Haru_K0720/items/36914961a027c4a2e248)
  [git](https://github.com/HaruK0720/Light-Bulb-JS/blob/main/Qiita/Map-dictionary-sort.md)

- 配列検索! 配列から最小 index を探す方法！
  [qiita](https://qiita.com/Haru_K0720/items/5dcd347f55618ed06cc8)
  [git](https://github.com/HaruK0720/Light-Bulb-JS/blob/main/Qiita/Array-search-min-index.md)

- りんご vs バナナ！2次元配列ソート？（おまけ：|| 短絡評価（ショートサーキット評価））
  [qiita](https://qiita.com/Haru_K0720/items/63e470c27352e7c00ca0)
  [git](https://github.com/HaruK0720/Light-Bulb-JS/blob/main/Qiita/2DArray-sort-%7C%7C.md)

- forEachよりfor-of！フラグ管理でループを最適化
  [qiita](https://qiita.com/Haru_K0720/items/9eb4c6780bc08fa9a666)
  [git](https://github.com/HaruK0720/Light-Bulb-JS/blob/main/Qiita/for-of-flag.md)

- padStart() でゼロ埋めをスマートに！
  [qiita](https://qiita.com/Haru_K0720/items/373a79c6b6038d3b8002)
  [git](https://github.com/HaruK0720/Light-Bulb-JS/blob/main/Qiita/padStart%28%29.md)

- +=（複合代入演算子） と padStart() で時刻計算をスマートに！
  [qiita](https://qiita.com/Haru_K0720/items/ad7421ac3a0fc94c9e25)
  [git](https://github.com/HaruK0720/Light-Bulb-JS/blob/main/Qiita/%2B%3D-padStart%28%29.md)

- 工事終了時刻問題！split(), Number(), padStart(),%=剰余代入演算子を活用
  [qiita](https://qiita.com/Haru_K0720/items/391d63548ce88b5e41fd)
  [git](https://github.com/HaruK0720/Light-Bulb-JS/blob/main/Qiita/%25%3D.md)

- 今風のJavaScriptコードを理解したい！：イテレータ、メソッドチェーン、アロー関数、そして新しい書き方
  [qiita](https://qiita.com/Haru_K0720/items/3f993a308bb7eae3c1d7)
  [git](https://github.com/HaruK0720/Light-Bulb-JS/blob/main/Qiita/iter.md)

