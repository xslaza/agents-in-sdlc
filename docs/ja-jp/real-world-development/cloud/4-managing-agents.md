---
title: "演習 4 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前の2つの演習では、ユーザー体験の改善と機能追加を目的とする3つのタスクを Copilot クラウドエージェントに依頼しました。クラウドエージェントは非同期かつ自律的に作業しますが、タスクを監視することも重要です。

GitHub.com の[エージェントページ][agents-page]など、クラウドエージェントに割り当てたタスクを管理するためのツールがあります。Mission control では、オープンなプルリクエスト (PR) を持つエージェントタスクを確認できます。作業内容を調べ、進行中のセッションに指示を追加できます。

このレッスンでは、エージェントページでタスクを監視し、進行中のセッションに追加機能を依頼します。

## シナリオ

高コントラストモードの作成を依頼した後、チームはライトモードも必要だと気付きました。サイトのスタイルと切り替え機能を変更している最中なので、エージェントの作業にライトモードも追加してもらいます。

## Copilot クラウドエージェントのタスクを確認する

1. [Copilot agents ページ](https://github.com/copilot/agents)に移動します。
2. メインペインと左ペインのタスクリストを確認します。割り当てたタスク (コードドキュメントの更新、ゲーム更新 API の生成、サイトへの高コントラストモード追加) が表示されます。
3. 実行中のタスクを選択し、Copilot が行った操作を確認します。リポジトリのチェックアウト、環境の作成、MCP サーバーの設定、タスクを完了するための各手順が含まれる場合があります。

> [!NOTE]
> 表示される手順は、作業状況とエージェントが選んだ方法によって異なります。

4. 右側の PR ペインで、PR と変更されたファイルを確認します。

## クラウドエージェントに追加指示を出す

進行中のタスクを確認したら、高コントラストモードとともにライトモードも追加するよう Copilot に依頼します。

1. 高コントラストモードのセッションを選択します。タイトルは Copilot が付けた名前や作業状態によって異なります。

    ![Mission control のアクセシビリティセッション](../../../_images/ex6-accessibility-session.png)

2. セットアップが完了し、作業が始まったことを示すメッセージが表示されるまで、数分間セッションを確認します。
3. **Steer active session while Copilot is working** ダイアログに次のプロンプトを入力します。

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![Agents ページでアクティブセッションへの追加指示ダイアログが強調表示された画面](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押してプロンプトを送信します。
5. Copilot がプロンプトを確認し、作業に追加することを確かめます。

## Copilot の作業を待つ

Copilot は更新されたタスクに取り組みます。現在の手順が完了した後、新しい依頼をワークフローに取り込みます。完了まで数分かかることがあります。その間、これまでに学んだことを振り返りましょう。

## まとめと次のステップ

Copilot agents ページで、クラウドエージェントのタスクを監視して指示しました。Mission control から進行中や完了したタスクを追跡し、実行中のセッションの内容を確認して、タスクの範囲を調整したり追加の指示を与えたりできます。

次は Copilot が作成した[プルリクエストを反復して改善します][next-lesson]。

## リソース

- [Copilot agents ページ][agents-page]
- [カスタムエージェントについて][custom-agents]

---

| [← 前のレッスン: カスタムエージェント][previous-lesson] | [次のレッスン: Copilot の作業を反復する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
