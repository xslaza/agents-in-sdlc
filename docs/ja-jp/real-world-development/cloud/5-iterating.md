---
title: "演習 5: GitHub Copilot の作業を反復して改善する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

## 作業をレビューする

このラボでは、GitHub Copilot と一緒にユーザー体験の改善と機能追加に取り組みました。コードにドキュメントを追加し、デザインチーム向けの関連ゲーム機能を実装し、高コントラストモードとライトモードによるアクセシビリティ改善を依頼しました。コードを確認し、必要に応じて Copilot にフィードバックを送って、成果を改善しましょう。

### シナリオ

生成 AI を利用しても、ソフトウェア設計と DevOps の基本は変わりません。生成されたコードをレビューし、通常の DevOps プロセスに沿って進めます。チーム全体のレビューを有効にする前に、ドキュメント、関連ゲーム機能、アクセシビリティ機能に関する Copilot の提案を確認します。

## セキュリティと GitHub Copilot クラウドエージェント

Copilot クラウドエージェントは非同期かつ監視されずに作業するため、安全性を維持するセキュリティ制約が設けられています。

- Copilot はリポジトリへの読み取りアクセスと、コード用ブランチへの書き込みアクセスのみを持ちます。
- クラウドエージェントは GitHub Actions 内に作成される一時的な独立環境で動作します。
- GitHub Actions ワークフローの実行には、人による承認が必要です。
- [外部リソースへのアクセスは既定で制限されます](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall)。MCP サーバーも対象です。

## 生成されたドキュメントをレビューする

まず、コードへのドキュメント追加を依頼した最初のプルリクエスト (PR) を、GitHub.com の標準的な PR 画面で確認します。

> [!NOTE]
> PR に、GitHub Copilot がファイアウォールでブロックされたという警告が表示される場合があります。Copilot は MCP サーバーへの外部呼び出しなど、外部リソースへのアクセスが既定で制限されるため、この表示は想定どおりです。[クラウドエージェントのファイアウォールを設定または無効化][agent-firewall]できます。

1. GitHub.com のリポジトリに戻ります。
2. **Pull Requests** を選択して PR の一覧を開きます。
3. **Add missing documentation** など、同様のタイトルの PR を開きます。

> [!NOTE]
> Copilot がまだ作業中の場合、PR のタイトルに **[WIP]** が含まれます。完了まで数分待ちます。

4. **Files changed** タブを選び、変更をレビューします。

    ![Files changed タブ](../../../_images/shared-pr-files-changed.png)

5. 追加された TSDoc コメントやその他のドキュメントを確認します。変更内容は状況によって異なります。演習 2 で確認したカスタム指示が反映されているか、コメント、TypeScript 規約、ファイルヘッダーに注目します。
6. 問題がなければ **Conversation** タブに戻り、下にスクロールします。
7. ワークフローが承認待ちになっていることを示す表示を探します。
8. 待機中のワークフローがあれば、**Approve and run workflows** を選択します。

   ![ワークフローを承認して実行するボタン](../../../_images/shared-approve-workflows.png)

9. PR のチェック欄にワークフローが追加されます。単一 Astro アプリのプロジェクトチェックが成功することを確認します。完了まで数分かかる場合があります。

## GitHub Copilot に変更を依頼する

プルリクエストでは、チームメンバーへのコメントと同じように PR のコメントやコードのインラインコメントで Copilot に依頼できます。Copilot はコメントを確認し、対応するセッションを開始します。結果は確率的に変わるため、特定の文面を指定することはできません。たとえば、次のような追加を依頼できます。

- 各コードファイルの先頭に、役割を説明するコメントを追加する。
- TypeScript と Astro ファイルに TSDoc コメントを追加する。
- Astro アプリの構成を説明する README を作成する。

1. 上記の案などを使い、**@copilot** をメンションしてドキュメント変更を依頼します。
2. **View Session** を選び、Copilot が変更のための新しいセッションを開始する様子を確認します。
3. **Back to pull request** を選んで PR に戻れます。

    ![プルリクエストに戻るボタン](../../../_images/ex7-back-to-pr.png)

4. Copilot の作業が完了したら、PR に新しいコミットがあることを確認します。
5. **Files changed** タブで変更をレビューします。

満足するまで改善を繰り返します。問題がなければ PR をドラフトからレビュー可能な状態に変更し、`main` にマージできます。

![PR をレビュー可能な状態に変更するボタン](../../../_images/ex7-ready-for-review.png)

## 関連ゲーム機能をレビューする

ゲーム詳細ページに関連ゲームを表示する issue を解決するため、Copilot が作成した PR を確認します。

1. GitHub.com のリポジトリに戻ります。
2. **Pull Requests** タブを選択します。
3. **Show related games on the game details page** など、同様のタイトルの PR を選択します。
4. **Files changed** タブで生成されたコードをレビューします。
5. 問題がなければ **Conversation** タブに戻って下にスクロールします。
6. ワークフローの承認待ち表示を確認します。
7. 必要に応じて **Approve and run workflows** を選択します。

   ![ワークフローを承認して実行するボタン](../../../_images/shared-approve-workflows.png)

8. PR のチェック欄でワークフローを確認し、単一 Astro アプリのチェックが成功したことを確認します。
9. **任意:** Codespace でこのブランチに切り替えて関連ゲーム機能を手動で試せます。`<branch-name>` を Copilot が作成したブランチ名 (例: **copilot/fix-8**) に置き換えます。

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

関連ゲーム機能が実装されました。Copilot クラウドエージェントとの作業は、追加のコメントで改善を依頼できます。たとえば、表示する関連ゲームの数を調整したり、カスタム指示を追加する前に割り当てたタスクにファイルヘッダーや TSDoc コメントを加えたりできます。**Conversation** タブにコメントを追加すると、Copilot が確認して新しいセッションを開始します。

## アクセシビリティ機能をレビューする

最後に、アクセシビリティカスタムエージェントが実装した機能を確認します。この PR には、演習 3 で依頼した高コントラストモードと、演習 4 で追加依頼したライトモードが含まれます。

1. GitHub.com のリポジトリに戻ります。
2. **Pull Requests** タブを選択します。
3. **Add high contrast mode to website** など、同様のタイトルの PR を選択します。

> [!NOTE]
> Copilot がまだ作業中の場合、PR のタイトルに **[WIP]** が含まれます。完了まで数分待ちます。

4. **Files changed** タブを選び、生成されたコードをレビューします。
5. 実装を確認します。特に、モード切り替え UI、ユーザー設定の local storage への保存、高コントラストとライトモードの CSS、ARIA ラベルとキーボード操作、切り替えを管理する JavaScript/TypeScript に注目します。
6. 問題がなければ **Conversation** タブに戻って下にスクロールします。
7. ワークフローの承認待ち表示を確認します。
8. 必要に応じて **Approve and run workflows** を選択します。

   ![ワークフローを承認して実行するボタン](../../../_images/shared-approve-workflows.png)

9. PR のチェック欄でワークフローを確認し、単一 Astro アプリのチェックが成功したことを確認します。
10. **任意:** Codespace で Copilot が作成したブランチに切り替えて、アクセシビリティ機能を手動でテストできます。`<branch-name>` を Copilot が作成したブランチ名に置き換えて、Codespace のターミナルで次のコマンドを実行します。

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

    次にアプリを起動し、ブラウザーで高コントラストとライトモードの切り替えを試します。ページを再読み込みした後も設定が維持されることを確認してください。

アクセシビリティカスタムエージェントによって、Copilot がアクセシビリティのベストプラクティスに沿って機能を実装できました。アクセシビリティ上の問題や改善点があれば、以前と同様にコメントで **@copilot** に更新を依頼できます。

## 任意の演習 — 委任を続ける

クラウドエージェントには、実際のバックログ項目を割り当て、自分は別の作業に取り組む方法が効果的です。リポジトリで issue をいくつか作成して Copilot に割り当ててみましょう。次のような案があります。

- ゲーム詳細ページに支援者向けの関心フォームを作る。
- ゲーム一覧ページにページネーションを実装する。
- データアクセスヘルパーに入力検証とエラー処理を追加する。

## まとめ

クラウドエージェントのワークショップを完了しました。カスタム指示を確認し、Copilot クラウドエージェントに issue を割り当て、非同期の環境構築、計画、実行を確認しました。アクセシビリティ用のカスタムエージェントを作成して高コントラストとライトモードを追加し、エージェントページでセッションを監視して指示を送り、PR をレビューして `@copilot` に変更を依頼し、ワークフローを承認しました。

## 振り返りと次のステップ

この環境の演習は完了です。ほかの環境でも、今回学んだことを補完できます。

- 🖥️ **[VS Code 環境](../../vscode/)** — IDE 内で Copilot Chat のエージェントモードと MCP 連携を試します。
- 💻 **[CLI 環境](../../cli/)** — Plan、Autopilot、エージェントスキル、QA カスタムエージェント、Playwright MCP、Agent Merge、任意の `/delegate` を使い、ターミナルからレビュー済み変更を2つ作成します。

自分のリポジトリで、次のことを試してください。

- リファクタリングやテストカバレッジの issue をクラウドエージェントに割り当てる。
- 別の分野向けのカスタムエージェントを作る。
- 別の技術スタック向けに `copilot-setup-steps.yml` を設定する。

## リソース

- [GitHub Copilot][github-copilot]
- [Copilot エージェントについて][copilot-agents]
- [GitHub issue を Copilot に割り当てる][assign-issue]
- [Copilot クラウドエージェントのセットアップワークフローのベストプラクティス][cloud-agent-best-practices]
- [Copilot クラウドエージェントのファイアウォールを設定する][agent-firewall]

---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall
[previous-lesson]: ../4-managing-agents/
