# Lean 4 定理証明（`KanbanProofs.lean`）の読み方ガイド

`specs/lean/KanbanProofs.lean` で導入した **Lean 4（定理証明）** の解説と、TLA+ との違い・文法翻訳表をまとめたガイドです。

## 1. TLA+ と Lean 4 は何が違うのか？

| 観点 | TLA+（`specs/SyncBoard.tla`） | Lean 4（`specs/lean/KanbanProofs.lean`） |
| --- | --- | --- |
| **検証手法** | モデル検査（Model Checking） | 定理証明（Theorem Proving） |
| **仕組み** | 小さな有限モデル（例：タスク最大2件）で**全操作順を総当たり** | 論理推論・帰納法で**無限の入力に対する数学的証明**をカーネルが検証 |
| **得意分野** | 非同期・並行・オフライン同期・競合解決などの**プロトコル** | 仮想スクロール計算・バージョン単調性・Undo/Redo可逆性などの**純粋アルゴリズムとデータ構造** |
| **保証の範囲** | 設定した有限スコープ内の全状態（31,390状態） | **すべての自然数・任意の型・任意のリスト長（無限）** |

## 2. Lean 4 キーワード・タクティク → TypeScript 翻訳表

Lean 4 の本質は **「型チェッカーが超強化された純粋関数型言語」** です（`theorem` の主張＝戻り値の型、`by ...` の中身＝その型を満たす実装）。

### 定義パート（ほぼ普通のプログラミング言語）

| Lean 4 | TypeScript に訳すと | 意味 |
| --- | --- | --- |
| `def f (x : Nat) : Nat := ...` | `function f(x: number): number` | 普通の純粋関数（`Nat` は 0 以上の整数） |
| `structure S (α : Type) where` | `interface S<T>` | 型定義（`α` はジェネリクス型 `T`） |
| `prev :: rest` | `[prev, ...rest]` | リストの先頭と残りの分解・結合 |
| `theorem 名前 (前提) : 主張 := by` | — | 「前提のもとで『主張』が絶対成り立つ」という定理宣言 |

### 証明パート（`:= by` の下に書くタクティク＝Lean への操作指示）

| タクティク | 意味 |
| --- | --- |
| `unfold 関数名` | 関数の定義をその場に展開して中身を見せる |
| `split` / `·` | `if ... then ... else ...` を true/false の2ケースに枝分かれさせ、`·` ごとに証明する |
| `split <;> omega` | 枝分かれした**すべてのケース**に一括で `omega` を適用する |
| `have 名前 : 途中の事実 := ...` | 証明の途中で使う**ローカルな補題（メモ）**を作る |
| `rw [h]`（rewrite） | `A = B` という等式 `h` を使って、式の中の `A` を `B` に書き換える |
| `simp [f, g]`（simplify） | 関数定義を展開して、自明な等式を自動で簡約して終わらせる |
| `omega` | **足し算・引き算・大小比較（一次不等式）を全自動で解くソルバー** |
| `exact` / `apply` | Lean 標準ライブラリに証明済みで入っている数学公式（割り算・掛け算の性質など）を当てはめる |

> **なぜ仮想スクロールの証明だけ `have` が並んでいるのか？**
> `omega` は足し算・引き算は全自動ですが、割り算（`/`）と掛け算（`*`）が絡むと自力では解けません。そのため割り算・掛け算の橋渡し（例：`Nat.div_le_div_right` や `Nat.div_add_mod`）だけ `have` で数行補い、残りの不等式変形を `omega` に丸投げしています。

## 3. `KanbanProofs.lean` で証明している7つの定理

外部の巨大なライブラリ（Mathlib）に頼らず、Lean 4 標準ライブラリのみで **約 1.3 秒でカーネル検証が完了する構成** にしています。

### Part 1：仮想スクロール範囲計算（講演の事例そのまま）
`packages/core/src/virtualWindow.ts` の `computeVisibleRange` と同一の数式を定義し、任意の自然数 `total, scrollTop, viewportHeight, itemHeight, overscan` に対して以下を証明しています：

1. **`visibleRange_in_bounds`**：常に `visibleStart ≤ visibleEnd ≤ total`（配列範囲外アクセスが数学的に発生しない）
2. **`visibleStart_covers_top`**：`itemHeight > 0` かつ末尾到達前なら、`visibleStart * itemHeight ≤ scrollTop`（ビューポート上端に隙間・ちらつきが生じない）
3. **`visibleEnd_covers_bottom`**：`itemHeight > 0` かつ末尾到達前なら、`scrollTop + viewportHeight ≤ visibleEnd * itemHeight`（ビューポート下端に隙間・ちらつきが生じない）

### Part 2：楽観的ロック更新のバージョン単調性
4. **`optimisticUpdate_monotone`**：任意のバージョン番号に対し、更新後のバージョンは決して巻き戻らない（`serverVer ≤ nextVer`）
5. **`optimisticUpdate_strict_on_match`**：バージョン一致時は厳密に `+1` される

### Part 3：Undo / Redo の可逆性（任意の型 `α` に対して）
6. **`undo_after_move_restores_current`**：移動直後に `applyUndo` すると、元の `current` と `undoStack` に完全復元される（`simp [applyMove, applyUndo]` の1行で証明完了）
7. **`redo_after_undo_after_move_restores`**：さらに直後に `applyRedo` すると、移動後の状態に完全復元される

## 4. AI時代の Lean 4 との付き合い方と Slop 防止ガード

`:= by` の**下側（証明ステップ）は人間が読めなくても問題ありません**（1文字でも論理の飛躍があれば Lean カーネルが絶対にコンパイルを通さないため）。
人間がレビューすべきは以下の **2点だけ** です：

1. **`def` の中身**：本番の TypeScript 実装と同じロジック・数式になっているか？
2. **`theorem` の `:= by` より上（前提と主張）**：前提条件が不自然に厳しすぎないか？本当に保証したい性質を言い当てているか？

さらに AI が難しい証明を `sorry`（仮置き）や `axiom`（無証明の公理）で誤魔化す「形式検証 Slop」を防ぐため、`tools/run-lean.mjs` でこれらを機械的に検知・禁止しています。

## 5. 実行方法

```bash
# Lean 4 のみ実行
npm run verify:lean

# TLA+・Lean 4・PBT・カスタムESLint・依存境界をすべて一括検証
npm run check
```
