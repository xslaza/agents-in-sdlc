---
title: "レッスン 10 - まとめと次のステップ"
description: "Copilot CLI のワークフロー、2つのプルリクエスト、再利用可能なカスタマイズ、追加リソースを振り返ります。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

GitHub Copilot CLI を使い、一連の Tailspin Toys 開発ワークフローに取り組みました。

- Codespace を準備し、Copilot CLI をインストールしてプロジェクトを調べ、準備済みの絞り込み issue を見つけました。
- 星評価を追加し、転送ブラウザーで結果を確認して、最初のプルリクエスト (PR) を手動でマージしました。
- 絞り込み issue から始め、Plan モードで方針を決め、Autopilot モードで実装し、Interactive モードでレビューしました。
- カスタム指示でエージェントを導き、既存の `quality-checks` スキルを調整して、単体テスト、lint、型チェックを実行しました。
- Playwright Model Context Protocol (MCP) サーバーを追加し、実際のブラウザーで絞り込みを確認しました。
- 品質保証 (QA) カスタムエージェントを作成して選択し、要件、カバレッジ、スキルの結果、ブラウザーでの根拠を評価しました。
- 絞り込み機能全体をレビューし、Agent Merge による PR のマージを許可しました。
- コンテキスト、モデル、共有、任意のクラウド委任に使うスラッシュコマンドを確認しました。

## リリースしたもの

このワークショップには、それぞれ更新済みの `main` から作成した独立ブランチ上に、2つの PR の節目があります。

1. **星評価:** ゲームカードに既存の `starRating` と未評価状態を明示して表示します。
2. **絞り込みと品質ワークフロー:** 絞り込みを実装し、指示を更新して機能に適用し、`quality-checks` レポートをカスタマイズして QA プロファイルを作成し、関連するテストを追加します。

絞り込みの計画から PR 作成までは、同じ会話とブランチを使用しました。ワークショップを簡潔にするため、作業を1つの PR にまとめています。

## さまざまな検証方法

自動テスト、自分でのブラウザー確認、MCP を使った Copilot のブラウザー操作でコードを確認しました。`quality-checks` スキルでは単体テスト、lint、型チェックを実行し、新しい形式で報告しました。QA は PR の前に要件とテストカバレッジをレビューし、結果をまとめました。

追加したテストは、実際に存在する問題を埋めるものであるべきです。QA を実行した結果、新しいテストが不要と判断されることもあります。マージを許可する前に、コードと根拠をレビューし、変更後は影響する検証結果を更新してください。

## ベストプラクティス

Copilot に与えるコンテキストとツールが、作業の内容を左右します。このワークショップでは、指示の更新、スキルのカスタマイズ、QA プロファイルの作成、MCP サーバーの設定を行いました。これらのカスタマイズを会話間で再利用し、チームのニーズに合わせて調整してください。指示は規約を定め、スキルは繰り返し実行するタスクを記述し、カスタムエージェントは専門的な役割を定義し、MCP サーバーは外部ツールに接続します。エージェントの要約だけでなく、実際の変更とツールの結果を確認してください。

タスクに合わせて**モードとモデル**を選びます。構築の前に方針を考えるには **Plan**、範囲を絞った変更に関与し続けるには **Interactive**、範囲が明確なタスクには **Autopilot** を使います。定型的な編集には高速なモデルを、複雑な作業にはより高性能なモデルを選びます。

ツールやインフラと同じくらい、コンテキストも重要です。何を作るのか、なぜ必要か、どのように作るのかを明確に伝えることで、結果が大きく変わります。

## さらに試す

基本的なワークフローは完了しました。Copilot CLI には、次のような機能もあります。

- `/review` でコードレビューエージェントに変更を分析してもらいます。
- `/rubber-duck` で問題を整理し、別の視点を得ます。
- `/fleet` で独立したサブタスクを並行して調整します。
- `/worktree` で別のタスクを分離します。
- `/delegate` で Copilot クラウドエージェントにタスクを送ります。

## 次のステップ

どのツールも、使い続けることが上達への近道です。業務コード、趣味のコード、何年も作りたいと思っていた小さなアプリなどで活用してください。チームと学んだことを共有し、互いに学びましょう。引き続きドキュメントも確認してください。

ターミナルで Tailspin Toys を拡張したい場合は、任意の[Foundry Backer Concierge シリーズ][foundry]に進みます。ほかの環境を比較する場合は、[VS Code ワークショップ][vscode]、[GitHub Copilot アプリのワークショップ][app]、または[Copilot クラウドエージェントのワークショップ][cloud]を確認してください。

## リソース

- [GitHub Copilot CLI について][about-cli]
- [Copilot CLI コマンドリファレンス][cli-reference]
- [Copilot CLI をカスタマイズする][customize-cli]
- [Copilot CLI でプルリクエストを管理する][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
