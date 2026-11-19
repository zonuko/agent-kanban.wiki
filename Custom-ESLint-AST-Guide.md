# カスタムESLintとAST解析の仕組み

`tools/eslint-plugin-slop-guard/index.mjs` と `eslint.config.mjs` で実装しているカスタムLintの仕組みの解説です。

## 1. 全体の仕組み（AST Visitor パターン）

ソースコードを正規表現で検索しているのではなく、**AST（抽象構文木）を解析**しています。

1. `eslint.config.mjs` で `@typescript-eslint/parser` を指定すると、ESLint が `.ts` / `.tsx` を **ESTree / TSESTree 準拠の AST（木構造のJSONオブジェクト）** に変換します。
2. ローカルの `.mjs` プラグインオブジェクトを `eslint.config.mjs` の `plugins: { "slop-guard": slopGuardPlugin }` にそのまま渡すだけで独自ルールを有効化できます（npm パッケージ化不要）。
3. ESLint が AST を巡回しながら、ルールの `create(context)` が返した **ノード種別（`type`）と同名の関数** を自動で呼び出します。

## 2. `ImportSpecifier` と `CallExpression` は AST のノード自体

実際のコード1行は、パーサーによって以下のような AST ノードに変換されます。

### 例①：`import { useEffect as fx } from "react";`

```json
{
  "type": "ImportDeclaration",
  "source": { "type": "Literal", "value": "react" },
  "specifiers": [
    {
      "type": "ImportSpecifier",
      "imported": { "type": "Identifier", "name": "useEffect" },
      "local":    { "type": "Identifier", "name": "fx" }
    }
  ]
}
```

- `ImportSpecifier(node)` は `node.local`（エイリアス後の名前）ではなく **`node.imported.name`（元の名前）** を見ているため、AI が別名インポートで隠しても即座に検知できます。

### 例②：`React.useEffect(() => {})`

```json
{
  "type": "CallExpression",
  "callee": {
    "type": "MemberExpression",
    "object":   { "type": "Identifier", "name": "React" },
    "property": { "type": "Identifier", "name": "useEffect" }
  },
  "arguments": [ "..." ]
}
```

- `CallExpression(node)` で `callee.type === "Identifier"`（直接呼び出し `useEffect(...)`）と `callee.type === "MemberExpression"`（名前空間経由 `React.useEffect(...)`）の両方を捕捉しています。

## 3. AI時代に効く3つの設計ポイント

1. **エラーメッセージ自体を「AIへの修正プロンプト」にする**
   - 単なる `"useEffect is forbidden"` ではなく、*「コメントや disable で回避するな。`@agent-kanban/core` に純粋な状態遷移を書くか、`@agent-kanban/framework` 経由で購読せよ」* と根本修正の行き先まで明示します。
2. **例外（隔離病棟）はルール本体ではなく設定側で切る**
   - `eslint.config.mjs` の後半ブロックで `packages/framework/src/**` のみ `"off"` に上書きすることで、副作用を許可する境界を一目で管理します。
3. **`no-comments` との相乗効果**
   - `sourceCode.getAllComments()` でプロダクトコード内のコメントを全面禁止しているため、AIが勝手に `// eslint-disable-next-line ...` を書いてルールを黙らせる回避行動自体も同時に弾かれます。

## 4. ESQuery セレクタによる簡潔なルール記述

ESLint のフック名には CSS セレクタ風の **ESQuery** も使えます。たとえば「空の `catch {}` でエラーを握りつぶす Slop」は以下のように数行で禁止できます。

```js
"CatchClause[body.body.length=0]"(node) {
  context.report({
    node,
    message: "[SLOP-GUARD] Do not swallow errors in an empty catch block."
  });
}
```

実務でAIの好ましくないパターンを見つけたら、そのコード片を提示して「これを禁止するカスタムESLintルール＋テストを書いて」とAI自身に作らせるのが最速です。
