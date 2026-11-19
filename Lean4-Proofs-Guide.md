# Lean 4 定理証明（`KanbanProofs.lean`）の読み方ガイド

`specs/lean/KanbanProofs.lean` で導入した **Lean 4（定理証明）** の解説と、TLA+ との違いをまとめたガイドです。

## 1. TLA+ と Lean 4 は何が違うのか？

| 観点 | TLA+（`specs/SyncBoard.tla`） | Lean 4（`specs/lean/KanbanProofs.lean`） |
| --- | --- | --- |
| **検証手法** | モデル検査（Model Checking） | 定理証明（Theorem Proving） |
| **仕組み** | 小さな有限モデル（例：タスク最大2件）で**全操作順を総当たり** | 論理推論・帰納法で**無限の入力に対する数学的証明**をカーネルが検証 |
| **得意分野** | 非同期・並行・オフライン同期・競合解決などの**プロトコル** | 仮想スクロール計算・バージョン単調性・Undo/Redo可逆性などの**純粋アルゴリズムとデータ構造** |
| **保証の範囲** | 設定した有限スコープ内の全状態（31,390状態） | **すべての自然数・任意の型・任意のリスト長（無限）** |

## 2. `KanbanProofs.lean` で証明している7つの定理

外部の巨大なライブラリ（Mathlib）に頼らず、Lean 4 標準ライブラリのみで **数秒以内にカーネル検証が完了する構成** にしています。

### Part 1：仮想スクロール範囲計算（講演の事例そのまま）
`packages/core/src/virtualWindow.ts` の `computeVisibleRange` と同一の数式を定義し、任意の自然数 `total, scrollTop, viewportHeight, itemHeight, overscan` に対して以下を証明しています：

1. **`visibleRange_in_bounds`**：常に `visibleStart ≤ visibleEnd ≤ total`（配列範囲外アクセスが数学的に発生しない）
2. **`visibleStart_covers_top`**：`itemHeight > 0` かつ末尾到達前なら、`visibleStart * itemHeight ≤ scrollTop`（ビューポート上端に隙間・ちらつきが生じない）
3. **`visibleEnd_covers_bottom`**：`itemHeight > 0` かつ末尾到達前なら、`scrollTop + viewportHeight ≤ visibleEnd * itemHeight`（ビューポート下端に隙間・ちらつきが生じない）

### Part 2：楽観的ロック更新のバージョン単調性
4. **`optimisticUpdate_monotone`**：任意のバージョン番号に対し、更新後のバージョンは決して巻き戻らない（`serverVer ≤ nextVer`）
5. **`optimisticUpdate_strict_on_match`**：バージョン一致時は厳密に `+1` される

### Part 3：Undo / Redo の可逆性（任意の型 `α` に対して）
6. **`undo_after_move_restores_current`**：移動直後に `applyUndo` すると、元の `current` と `undoStack` に完全復元される
7. **`redo_after_undo_after_move_restores`**：さらに直後に `applyRedo` すると、移動後の状態に完全復元される

## 3. Lean 4 での「Slop 防止」ガード

Lean には証明を仮置きする `sorry` や、証明なしで真とみなす `axiom` という機能があります。AIエージェントが難しい証明を `sorry` で誤魔化して「通った」と言い張る Slop を防ぐため、`tools/run-lean.mjs` がファイル内の `sorry` / `axiom` を機械的に検知してエラー終了させる仕組みを組み込んでいます。

## 4. 実行方法

```bash
# Lean 4 のみ実行
npm run verify:lean

# TLA+・Lean 4・PBT・カスタムESLint・依存境界をすべて一括検証
npm run check
```
