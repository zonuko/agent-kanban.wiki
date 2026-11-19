# アーキテクチャとヘキサゴナルの違い

## 1. `agent-kanban` で実際に採用しているヘキサゴナル構成

本リポジトリは、**ヘキサゴナルアーキテクチャ（ポート＆アダプター）** と **Functional Core, Imperative Shell（純粋な核と、副作用だけの殻）** を、5つのワークスペースパッケージとして物理分離しています。

### 全体構成図（依存の向きは常に内側 `@agent-kanban/core` へ固定）

```mermaid
flowchart LR
    subgraph Driving["Driving Adapters（入力側：人間・AIの入口）"]
        UI["packages/ui<br/>React カンバンUI<br/>(App.tsx)"]
        CLI["packages/cli<br/>JSON CLI / stdio MCP<br/>(cli.ts / mcpServer.ts)"]
        HTTP["packages/server<br/>HTTP REST API<br/>(httpServer.ts)"]
    end

    subgraph Core["Hexagon / Functional Core（純粋な核・外部依存ゼロ）"]
        DOMAIN["packages/core<br/>types.ts / invariants.ts<br/>serverEngine.ts / clientEngine.ts<br/>virtualWindow.ts / stateMachineSpec.ts"]
    end

    subgraph Driven["Driven Adapters（出力側：永続化・通信・副作用隔離）"]
        FW["packages/framework<br/>ミニ Dune 層<br/>(boardStore.ts: fetch / polling / React購読)"]
        STORAGE["packages/server<br/>BoardRepository 実装<br/>(storage.ts: アトミックJSON永続化)"]
    end

    UI --> FW
    UI --> DOMAIN
    FW --> DOMAIN
    FW -. "HTTP (/api/board, /api/sync)" .-> HTTP
    CLI -. "HTTP (/api/board, /api/tasks)" .-> HTTP
    CLI --> DOMAIN
    HTTP --> DOMAIN
    HTTP --> STORAGE
    STORAGE --> DOMAIN
```

---

### 2. ポート＆アダプターと実ファイルのマッピング

| ヘキサゴナル上の役割 | パッケージ / ファイル | 具体的な責務 | `check-deps.mjs` が許可する外部依存 |
| --- | --- | --- | --- |
| **中心（Domain / Functional Core）** | `packages/core/src/*` | 型定義（`types.ts`）、不変条件（`invariants.ts`）、サーバー状態遷移（`serverEngine.ts`）、オフライン同期＆Undo/Redo（`clientEngine.ts`）、仮想スクロール計算（`virtualWindow.ts`）、状態遷移定義（`stateMachineSpec.ts`） | **なし（完全ゼロ）**<br>React・Node・HTTP・タイマーすべて禁止 |
| **出力アダプター（UI通信・副作用隔離）** | `packages/framework/src/boardStore.ts` | 講演の「Dune」に相当。`fetch`・ポーリング・`useSyncExternalStore` を閉じ込め、UI側から `useEffect` と生タイマーを撲滅する | `@agent-kanban/core`, `react` のみ |
| **入力アダプター（人間UI）** | `packages/ui/src/App.tsx` | `useBoardStore` から状態を受け取り描画＆コマンド発行するだけ。ビジネスロジックも `fetch` も `useEffect` も持たない | `@agent-kanban/core`, `@agent-kanban/framework`, `react`, `react-dom/client` のみ |
| **入力アダプター（HTTP）＋出力ポート/アダプター（永続化）** | `packages/server/src/httpServer.ts`<br>`packages/server/src/storage.ts` | HTTPリクエストを `core` の純粋関数へ橋渡し。永続化は `BoardRepository` インターフェース（出力ポート）越しに `createJsonBoardRepository`（出力アダプター）でアトミックJSON保存 | `@agent-kanban/core`, `node:http/fs/path/crypto/url` のみ |
| **入力アダプター（AI向け CLI / MCP）** | `packages/cli/src/cli.ts`<br>`packages/cli/src/mcpServer.ts`<br>`packages/cli/src/apiClient.ts` | AIエージェントが叩く JSON CLI と stdio MCP サーバー。型とカラム定義は `core` を共有し、サーバーへ HTTP 経由でコマンドを送る | `@agent-kanban/core`, `node:readline/process/fs/path` のみ |

> **ポイント**：永続化を JSON ファイルから SQLite や PostgreSQL に差し替えたい場合、`packages/server/src/storage.ts` の `BoardRepository` 実装を1つ差し替えるだけで済み、`packages/core` も `httpServer.ts` も1行も変えずに済みます。

---

### 3. 具体的なデータフロー（2つのアクター）

#### フロー①：AIエージェントが MCP / CLI からタスクを起票するとき
1. **入力アダプター（`cli.ts` / `mcpServer.ts`）**：AIからの引数（`title`, `idempotencyKey`, `sourceUrl` 等）を受け取る
2. **HTTP アダプター（`httpServer.ts`）**：`POST /api/tasks` を受け、入力を整形して Core へ渡す
3. **純粋な核（`core/serverEngine.ts`）**：`applyServerCreateTask(state, input)` が冪等キー重複チェック→新状態生成→`assertServerInvariants(nextState)` で不変条件を検証して返す
4. **出力アダプター（`storage.ts`）**：`repo.save(state)` で一時ファイル経由のアトミック書き込みを実行

#### フロー②：人間が UI でオフライン編集 → Undo → オンライン復帰するとき
1. **入力アダプター（`ui/App.tsx`）**：ボタン押下を `boardStore.moveTask(...)` / `boardStore.undo()` へ委譲
2. **副作用隔離層（`framework/boardStore.ts`）**：現在状態に `core/clientEngine.ts` の純粋関数（`clientMoveTask` / `clientUndo`）を適用し、`outbox` に `baseVersion` 付きで積む
3. **オンライン復帰時**：`framework/boardStore.ts` が `outbox` を `POST /api/sync` へ送信 → サーバー側で `core/serverEngine.ts`（`applyServerSyncBatch`）が競合チェック＆解決 → 返却スナップショットを `clientApplySyncResponse` で反映

---

## 4. 従来の人間向けヘキサゴナルとの3つの決定的な違い

AIが1日何百PRも生成する前提では、上記の伝統的な構造に **「AIが物理的にミスできない制約」** を重ねる必要があります。

| 観点 | 従来の人間向けヘキサゴナル | AI時代（Slop-Proof）の設計 |
| --- | --- | --- |
| **境界の守り方** | 設計書・コードレビュー・暗黙の了解（形骸化しがち） | `tools/check-deps.mjs` のように**依存関係グラフ検査で物理的にビルドを落とす** |
| **外側のアダプター** | 自由に実装してよい（結果、UI側で `useEffect` や `setTimeout` 地獄になる） | **表現の自由度を意図的に奪う**（`packages/framework` 経由のみ許可＋カスタムESLintで危険APIを全面禁止） |
| **中心（Core）の書き方** | Interface / Port / UseCase / DTO などのクラス抽象化が増えがち | 過剰な抽象化は避け、**TLA+・Lean・PBTで機械的に検証しやすい純粋な状態機械／データ変換**に振り切る |

## 5. 「アルゴリズム」の位置づけ

通常のアプリ全体で高度なアルゴリズムが必要なわけではありません。
**「AIが小手先のパッチ（`setTimeout` や場当たり的な `if` 文）でごまかしやすい急所」**——たとえば仮想スクロール計算（`virtualWindow.ts`）や、オフライン同期＋Undo/Redo＋冪等性（`serverEngine.ts` / `clientEngine.ts`）——だけを純粋な核（`core`）に切り出し、そこへ集中的に形式検証（TLA+ / Lean）とPBTを投下するのが実践的です。

## 6. なぜリポジトリ内のドキュメント（`README.md` / `AGENTS.md`）をあえて薄くしているのか

- 自然言語のドキュメントは必ず陳腐化し、**機械的な強制力（Enforceability）がゼロ**です。
- 細かい仕様やルールを Markdown に書き込むと、コードとズレた瞬間に AI が古い記述を真実と誤認したり、不要な過剰反応（Over-rotate）を起こす原因になります。
- そのためリポジトリ内の自然言語は最小限の地図に絞り、仕様の正（Single Source of Truth）はすべて実行・検証されるファイル側に置いています：
  - 境界ルール → `tools/check-deps.mjs`
  - コーディング制約 → `tools/eslint-plugin-slop-guard/index.mjs`
  - 同期仕様と不変条件 → `specs/SyncBoard.tla` / `specs/lean/KanbanProofs.lean` / `packages/core/src/invariants.ts`
  - 状態遷移図 → 手書きせずコードから毎回自動生成される `artifacts/state-chart.md`
  - UI構造 → `tools/verify-runtime.mjs` で実装との一致を毎回検証する `specs/feature-map.json`
