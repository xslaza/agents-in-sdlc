---
title: "レッスン 8 - 機能 PR を作成してマージする"
description: "絞り込み、指示、スキル更新、QA プロファイル、テストをまとめてレビューし、PR を作成して Agent Merge を使います。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

絞り込みの実装、指示の更新、スキルの更新、品質保証 (QA) プロファイル、テストは、すべて1つのブランチに保存されています。まとめてレビューし、プルリクエストを作成しましょう。星評価のプルリクエスト (PR) は自分でマージしましたが、今回は **Agent Merge** にプロセスを任せます。

> [!NOTE]
> 通常は機能、指示の更新、スキルの更新、QA エージェントを複数の PR に分けます。ワークショップを簡潔にするため、絞り込み機能と品質ワークフロー全体を1つの会話とブランチで進め、この PR にまとめます。

このレッスンでは、Agent Merge の概要を学び、機能全体の変更と検証の根拠を確認し、絞り込み PR を作成して、レビュー後に Agent Merge を有効にしてマージを確認します。

## シナリオ

絞り込み機能の開発を通じて、Copilot で計画、実装、検証を行いました。Tailspin Toys では、マージを許可する権限を開発者が保持しつつ、残りの PR 作業を自動化したいと考えています。

## Agent Merge とは

**Agent Merge** は、プルリクエストをマージ可能にするために残っている作業を自動化します。有効にすると、Copilot は CI チェックの失敗を修正し、レビューコメントに対応し、必要に応じて rebase するなど、PR をブロックしている問題を解決します。その後、リポジトリが許可していれば GitHub の自動マージを有効にします。

これまでは自分で **プルリクエストをマージ**を選択しました。Agent Merge にその役割を任せることもできますが、有効化する前に作業をレビューし、問題なくマージできることを確認してください。

## Agent Merge で PR を管理する

コードを作成したら一緒にレビューし、PR を作成して、残りの作業を Agent Merge に任せます。

1. Codespace に戻ります。
2. `/agent` を入力してエージェントダイアログを開きます。
3. 一覧から **Default** を選択し、<kbd>Enter</kbd> を押します。
4. `/pr create` コマンドで PR を作成します。
5. `/pr agentmerge` で Agent Merge を有効にします。
6. Copilot は PR の CI を監視し、すべて成功したらマージします。
7. Copilot から「PR #14 was squash-merged successfully.」のようなメッセージが届いたことを確認します。

> [!IMPORTANT]
> Agent Merge は、必須の承認、ブランチ保護、マージキュー、リポジトリ設定、権限不足を回避しません。ブロックされた場合は報告内容を確認し、リポジトリで許可されている場合はレビュー済みの変更を手動でマージしてください。

## まとめと次のステップ

コードの生成、テストと検証に加えて、プルリクエストのプロセスも自動化しました。Agent Merge の概要を学び、変更と検証の根拠をレビューし、絞り込み PR を作成して、レビュー後に Agent Merge を有効にしました。

次は、コンテキスト、モデル、共有、任意のクラウド委任に使える[便利な Copilot CLI スラッシュコマンドを確認します][next-lesson]。

## リソース

- [Copilot CLI でプルリクエストを管理する][manage-prs]
- [Copilot CLI コマンドリファレンス][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
