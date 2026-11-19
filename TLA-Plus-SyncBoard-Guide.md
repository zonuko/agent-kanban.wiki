# TLA+（`SyncBoard.tla`）の読み方ガイド

TLA+ の知識ゼロから `specs/SyncBoard.tla` を読めるようになるためのガイドです。

## 1. TLA+（TLC）とは何か？

Lean のような「数学の証明ステップを組み立てる定理証明」とは異なり、TLA+ のモデルチェッカー（TLC）は **「状態機械（Reducer）に対して、起こり得る操作順を幅優先探索で全パターン総当たりし、1個でもルール違反がないか調べるマシーン」** です。

`npm run verify:tla` の出力にある `31,390 distinct states found` は、「あり得る世界線を31,390通りすべて探索して不変条件違反が0件だった」ことを意味します。

## 2. TLA+ 記号 → TypeScript 翻訳表

これだけ把握すれば `SyncBoard.tla` はすべて読めます。

| TLA+ の記号 | TypeScript に訳すと | 意味 |
| --- | --- | --- |
| `/\` | `&&` | AND（箇条書きの先頭に縦に並べる） |
| `\/` | `\|\|` | OR（**世界線の分岐**：「どれも起こり得るから全部試せ」） |
| `x'`（ダッシュ付き） | 次のステップの `x` | `nextId' = nextId + 1` ＝ 次の状態の `nextId` は今の `+1` |
| `UNCHANGED <<a, b>>` | `a, b` はそのまま | 書き忘れるとTLCが勝手に値を変えるため「不変な変数」を明示 |
| `\in` / `DOMAIN m` | `includes` / `Object.keys(m)` | 集合に含まれる / Mapのキー一覧 |
| `\A x \in S : ...` | `S.every(x => ...)` | すべての `x` について成り立つ（不変条件で頻出） |
| `\E x \in S : ...` | 任意の `x` を選ぶ分岐 | すべての `x` で枝分かれして総当たりする |
| `A => B` | `if (A) then B` | 「A ならば B」（`!A \|\| B`） |
| `<< >>` | `[]` | 配列（シーケンス） |
| `m @@ (k :> v)` | `{ ...m, [k]: v }` | Map に新しいキーを追加 |
| `[m EXCEPT ![id].ver = @ + 1]` | イミュータブル更新 | `@` は元の値（`m[id].ver + 1` に差し替え） |

## 3. `SyncBoard.tla` の4ブロック構造

### ① 状態変数（`VARIABLES`）
サーバー側4変数（`serverTasks`, `seenKeys`, `nextId`, `serverSeq`）と、人間UI側5変数（`clientOnline`, `clientTasks`, `clientSyncedSeq`, `outbox`, `undoStack`）だけをこの世界の全メモリとして定義しています。

### ② 初期状態（`Init`）
タスク0件・オンライン・`outbox = []`・`undoStack = []` からスタートします。

### ③ 起こり得る7つのアクションと分岐（`Next`）
各アクションは「上の行＝発動条件（ガード）、下の行＝次の状態（`'`付き）」で構成されます。

- `AgentCreateTask(k)`：AIが冪等キー `k` でタスク起票。すでに `seenKeys` にあれば `UNCHANGED vars`（重複防止）
- `AgentMoveTask(id, newCol)`：AIがサーバー上でタスク移動（`ver` を `+1`）
- `ToggleOnline`：人間UIのオンライン／オフラインを切り替え
- `HumanMoveTask(id, newCol)`：人間が移動（ローカル更新＋当時の `baseVer` 付きで `outbox` へ積む＋`undoStack` へ積む）
- `HumanUndo`：人間が Undo（元のカラムへ戻す操作を `outbox` へ積む）
- `FlushOutboxOne`：オンライン時に `outbox` 先頭を1件送信。サーバーの `ver = op.baseVer` なら反映、異なれば競合として破棄
- `PullFromServer`：オンラインかつ `outbox` が空のとき、サーバーの最新スナップショットを取り込む

`Next` でこれら7つを `\/`（OR）で並べることで、「毎ステップ、実行可能なすべてのアクションをあらゆる順序で組み合わせる」探索が走ります。

### ④ 絶対に破られてはいけない不変条件（`INVARIANTS`）
- `TypeOK`：すべての変数が定義された型・値域に収まっている
- `NoDuplicateByIdempotencyKey`：**同じ AI 冪等キーを持つタスクがサーバー上に2つ存在しない**
- `ValidIdempotencyIndex`：冪等インデックス `seenKeys` と実タスクが食い違わない
- `ClientMatchesServerWhenClean`：**オンライン・`outbox`空・`syncedSeq = serverSeq` なら、クライアントとサーバーのタスクは完全一致している**
- `VersionNeverDrops`：タスクのバージョンが1未満にならない

## 4. `SyncBoard.cfg` の役割と反例体験

`specs/SyncBoard.cfg` は、総当たり探索が現実的な時間で終わるように「タスク最大2件・AIキー2種・サーバー更新最大4回」という小さな有限モデルに縮める設定ファイルです。分散・並行バグの大半はこの小さなモデルでも最短3〜7手で発火します。

```bash
# 正しいモデル（31,390状態を1秒で全探索 PASS）
npm run verify:tla

# 冪等チェックを外したバグ入りモデル（TLCが0秒で最短反例トレースを検出）
npm run verify:tla:buggy
```

> **Windows環境での補足**：TLC実行時に Java（Liberica Platform binary 等）が初回のみ Windows ファイアウォールの許可ダイアログを出すことがありますが、TLA+はローカル完結のため「キャンセル（許可しない）」で問題なく動作します。

## 5. AI時代の TLA+ との付き合い方

人間が TLA+ の文法を暗記して手書きする必要はありません。人間が確認すべきなのは以下の2点だけです：
1. **モデル化したアクション（`Next`）に、現実世界の重要な操作パターンが漏れていないか？**
2. **不変条件（`INVARIANTS`）は、プロダクトとして本当に守りたい性質を言い当てているか？**
