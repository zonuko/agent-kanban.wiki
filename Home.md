# Agent Kanban Wiki

Lauren Tan氏の講演 **「All Code Is Slop (Except Mine)」** の知見を実践・体得するための学習メモと設計解説をまとめた Wiki です。

> **なぜリポジトリ内ではなく Wiki に置くのか？**
> コードベース内に長大な自然言語ドキュメントを置くと、すぐに陳腐化するうえにAIエージェントが古い記述に引きずられる原因になります。
> そのためリポジトリ内（`README.md` / `AGENTS.md`）は最小限の地図だけにとどめ、人間向けの深い背景解説や学習ノートはこの Wiki に分離しています。

## コンテンツ一覧

1. [[アーキテクチャとヘキサゴナルの違い|Architecture-and-Hexagonal]]
   - 4層の逆ピラミッド構造
   - 従来の人間向けヘキサゴナルアーキテクチャとの3つの決定的な違い
   - ドキュメントをあえて薄く保つ理由
2. [[カスタムESLintとAST解析の仕組み|Custom-ESLint-AST-Guide]]
   - `slop-guard/no-use-effect` が何を見ているのか
   - `ImportSpecifier` / `CallExpression` と実際の AST（JSON）構造
   - エラーメッセージを「AIへの修正プロンプト」にする設計と ESQuery 小ワザ
3. [[TLA+（SyncBoard.tla）の読み方ガイド|TLA-Plus-SyncBoard-Guide]]
   - TLA+ とは何か（定理証明ではなく全状態探索）
   - TLA+ 記号 → TypeScript 翻訳表
   - `SyncBoard.tla` の4ブロック構造と `SyncBoard.cfg` の役割
4. [[Lean 4 定理証明（KanbanProofs.lean）の読み方ガイド|Lean4-Proofs-Guide]]
   - TLA+（モデル検査）と Lean 4（定理証明）の違い
   - Lean 4 キーワード・タクティク → TypeScript 翻訳表と読み方
   - 仮想スクロール範囲計算・バージョン単調性・Undo/Redo可逆性の7定理
   - AIの `sorry` 誤魔化しを弾く Slop 防止ガード
5. [[仕様と実装のギャップ ＆ 形式検証に強い言語選択|Spec-Implementation-Gap-and-Languages]]
   - 仕様（TLA+/Lean）と本番コードの一致をチェックする4段階手法（PBT / 差分テスト＆トレース検証 / コード生成 / 言語内蔵検証）
   - 見張り番問題（PBT自身の正しさ・ミューテーションテスト）と、人間がレビューすべき3点
   - AI時代になぜ厳しい言語（Rust / Dafny / Lean）が有利になるか・実務のハイブリッド構成
6. [[形式手法・ツール選定ガイド（TLA+ / Lean 以外の選択肢）|Formal-Methods-Selection-Guide]]
   - 課題別の選定フローチャート（Quint / Alloy / Dafny / Z3 / Kani / Verus / DST 等）
   - 5カテゴリの形式手法・ツール比較表
   - AI時代の運用ワークフロー（人間 vs AI の役割分担）
7. [[実プロダクトでのエンジニアリング実践（Day 2以降）|Day2-Engineering-Playbook]]
   - テンプレートの先にある「本物のエンジニアリング」の5つの軸
   - ガーデニング、Paved Road設計、不変条件の発見、検証UX、レガシー導入戦略
