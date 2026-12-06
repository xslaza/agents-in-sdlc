---
title: "レッスン 8 - 機能 PR を作成してマージする"
description: "絞り込み、指示、スキルの更新、QA プロファイル、テストをまとめてレビューし、PR を作成して Agent Merge を使います。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

絞り込み機能の実装、指示の更新、スキルの更新、品質保証 (QA) プロファイル、テストは、すべて1つのブランチに保存されています。まとめてレビューし、プルリクエストを作成しましょう。星評価のプルリクエスト (PR) は自分でマージしましたが、今回は **Agent Merge** にプロセスを任せます。

> [!NOTE]
> 通常は機能、指示の更新、スキルの更新、QA エージェントを複数の PR に分けます。ワークショップを簡潔にするため、絞り込み機能と品質ワークフロー全体を1つのセッションとブランチで進め、この PR にまとめます。

このレッスンでは、Agent Merge の概要を学び、機能 PR 全体と検証の根拠を確認し、レビュー後に Agent Merge を許可して PR のマージを確認します。

## シナリオ

絞り込み機能の開発を通じて、Copilot で計画、実装、検証を行いました。Tailspin Toys では、マージを許可する権限を開発者が保持しつつ、残りの PR 作業を自動化したいと考えています。

## Agent Merge とは

**Agent Merge** は、GitHub Copilot app でプルリクエストをマージ可能にするために残っている作業を自動化します。有効にすると、アプリのセッションがプルリクエストを読み、失敗した継続的インテグレーション (CI) チェックの修正、レビューコメントへの対応、必要に応じた rebase など、マージを妨げている問題を解決します。その後、GitHub で許可されると PR をマージします。バックグラウンドで実行され、アプリを再起動しても継続し、PR がマージされると自動的に停止します。

これまでは自分で **Merge pull request** を選択しました。Agent Merge にその役割を任せることもできますが、コードの編集やマージには明示的な許可が必要です。許可される操作と作業内容をレビューしてから、マージを許可してください。

## Agent Merge で PR を管理する

コードの作成とレビューが完了したら、Agent Merge に PR プロセスを管理させます。

1. エージェントピッカーで **Default agent** を選択します。
2. **Create PR** の横にあるドロップダウンを選択します。
3. **Agent Merge** を選択します。ボタンが **Agent Merge** に変わります。
4. **Agent Merge** ボタンを選択してプロセスを開始します。ドロップダウンから選ぶだけでは開始されません。

Agent Merge は次の作業を行います。

- タイトルと説明を含む PR を作成します。
- issue からセッションを開始した場合は、説明本文で関連 issue を参照します。
- ターゲットブランチに対して rebase を行い、またはマージ競合に対処します。
- CI を監視し、すべてのチェックが成功することを確認します。
- 他の開発者や Copilot code review からのフィードバックを PR で監視し、コメントを解決する変更を加えます。
- 必要に応じて、すべて成功したら PR を自動的にマージします。

すべてのチェックが通ったら Agent Merge が PR もマージするようにします。

5. マージを許可する前に、PR の差分と検証の根拠をレビューします。
6. **Agent Merge** の横にあるドロップダウンを選択します。
7. **Merge pull request** の横にチェックが付いていることを確認します。
8. 次のように、マージを明示的に依頼します。

    ```plaintext
    Merge the PR once all required checks and approvals pass. Do not bypass repository protections.
    ```

9. 進捗を確認し、報告されたブロッカーを解消します。続行前に、エージェントの実行中やマージ許可が有効であることだけで判断せず、PR の状態が **Merged** になっていることを確認します。

> [!IMPORTANT]
> Agent Merge は、リポジトリ保護や権限不足を回避しません。続行する前にブロッカーを解消してください。

## まとめと次のステップ

コードの生成、テストと検証に加えて、プルリクエストのプロセスも自動化しました。このレッスンでは、Agent Merge の仕組みを学び、機能 PR と検証の根拠をレビューし、レビュー後に Agent Merge を許可して PR がマージされたことを確認しました。

次は[既存のキャンバスを使い、トリアージキャンバスを作成します][next-lesson]。エージェントと作業を確認、計画、視覚化する方法をさらに学びます。

## リソース

- [GitHub Copilot app で issue とプルリクエストを管理する][managing-issues-prs]
- [GitHub Copilot app について][about-copilot-app]

[next-lesson]: ../9-canvases/
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
