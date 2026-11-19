# アーキテクチャとヘキサゴナルの違い

## 1. 骨格は「ヘキサゴナルアーキテクチャ ＋ Functional Core, Imperative Shell」

`agent-kanban` のアーキテクチャは、伝統的な **ヘキサゴナルアーキテクチャ** と **Functional Core, Imperative Shell（純粋な核と、副作用だけの殻）** を土台にしています。

- **中心（Functional Core / Hexagon）**：`packages/core`
  - I/O・React・HTTP・タイマーを一切持たない純粋関数（`State × Event → State`）と不変条件（`invariants.ts`）のみ。
  - 副作用がゼロだからこそ、**TLA+ モデルと1対1対応でき、`fast-check` のプロパティベーステスト（350シナリオ）が 44ms で完了**します。
- **外側（Adapters / Imperative Shell）**：
  - 入力アダプター：`packages/ui`（人間UI）、`packages/cli`（AI向け JSON CLI / stdio MCP サーバー）、`packages/server`（HTTP API）
  - 出力アダプター：`packages/server/src/storage.ts`（JSON永続化）、`packages/framework`（通信・React購読の隔離層）

## 2. 従来の人間向けヘキサゴナルとの3つの決定的な違い

AIが1日何百PRも生成する前提では、従来の設計論に **「AIが物理的にミスできない制約」** を重ねる必要があります。

| 観点 | 従来の人間向けヘキサゴナル | AI時代（Slop-Proof）の設計 |
| --- | --- | --- |
| **境界の守り方** | 設計書・コードレビュー・暗黙の了解（形骸化しがち） | `tools/check-deps.mjs` のように**依存関係グラフ検査で物理的にビルドを落とす** |
| **外側のアダプター** | 自由に実装してよい（結果、UI側で `useEffect` や `setTimeout` 地獄になる） | **表現の自由度を意図的に奪う**（`packages/framework` 経由のみ許可＋カスタムESLintで危険APIを全面禁止） |
| **中心（Core）の書き方** | Interface / Port / UseCase / DTO などのクラス抽象化が増えがち | 過剰な抽象化は避け、**TLA+・Lean・PBTで機械的に検証しやすい純粋な状態機械／データ変換**に振り切る |

## 3. 「アルゴリズム」の位置づけ

通常のアプリ全体で高度なアルゴリズムが必要なわけではありません。
**「AIが小手先のパッチ（`setTimeout` や場当たり的な `if` 文）でごまかしやすい急所」**——たとえば仮想スクロール計算や、本リポジトリのオフライン同期＋Undo/Redo＋冪等性——だけを純粋な核（`core`）に切り出し、そこへ集中的に形式検証（TLA+ / Lean）とPBTを投下するのが実践的です。

## 4. なぜリポジトリ内のドキュメント（`README.md` / `AGENTS.md`）をあえて薄くしているのか

- 自然言語のドキュメントは必ず陳腐化し、**機械的な強制力（Enforceability）がゼロ**です。
- 細かい仕様やルールを Markdown に書き込むと、コードとズレた瞬間に AI が古い記述を真実と誤認したり、不要な過剰反応（Over-rotate）を起こす原因になります。
- そのためリポジトリ内の自然言語は最小限の地図に絞り、仕様の正（Single Source of Truth）はすべて実行・検証されるファイル側に置いています：
  - 境界ルール → `tools/check-deps.mjs`
  - コーディング制約 → `tools/eslint-plugin-slop-guard/index.mjs`
  - 同期仕様と不変条件 → `specs/SyncBoard.tla` / `packages/core/src/invariants.ts`
  - 状態遷移図 → 手書きせずコードから毎回自動生成される `artifacts/state-chart.md`
  - UI構造 → `tools/verify-runtime.mjs` で実装との一致を毎回検証する `specs/feature-map.json`
