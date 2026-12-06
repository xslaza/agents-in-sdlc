---
title: "演習 2 - GitHub Copilot クラウドエージェント"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: カスタム指示][previous-lesson] |
|:--|

多くの組織では、解決されていないセキュリティ問題、更新が必要なレガシーコード、実装する時間がなくバックログに残った機能要望など、技術的負債に直面しています。GitHub Copilot クラウドエージェントは、コードの更新や機能追加などを自律的に実行します。完了すると、人間の開発者がレビューできるドラフト PR を作成します。時間のかかる作業を委任し、開発者がより大きな課題に集中できます。

この演習では、コード生成環境のカスタマイズ、安全に作業する方法、範囲の明確な issue の重要性、issue を Copilot に割り当てる方法を学びます。

## シナリオ

Tailspin Toys では、解消したい技術的負債があります。最初のサイトを作成した委託先がドキュメントを残しておらず、アプリケーションのエクスポート関数に TSDoc コメントを追加したいと考えています。

また、デザインチームはゲームを見つけやすくしたいと考えています。各ゲームの詳細ページに、同じカテゴリーのほかのゲームを表示し、UX を受け入れテストできる状態にしたいと考えています。まだ優先度の高い issue があるため、これは後回しになっています。

このように、優先度が下がりやすいタスクを Copilot クラウドエージェントに割り当てると、非同期で処理されている間に別の作業を進められます。完了したら結果をレビューします。

## GitHub Copilot クラウドエージェントを使う

[GitHub Copilot クラウドエージェント][copilot-agents]は、人間の開発者と同様にバックグラウンドでタスクを実行します。[GitHub issue を Copilot に割り当てる][assign-issue]と、Copilot は進捗を追跡するドラフト PR を作成し、環境を準備して作業を始めます。実行中でも完了後でもセッションを確認できます。提案された解決策のレビュー準備ができると、プルリクエストで通知されます。

## 範囲を明確にした指示の重要性

GitHub Copilot に魔法はありません。考える作業を省略できるわけではありません。単純に見える操作にも複雑さがあるため、[クラウドエージェントに依頼するタスクの範囲を慎重に決めてください][cloud-agent-best-practices]。AI ペアプログラマーとして段階的に使い、学び、試し、調整します。生成 AI を利用しても、ソフトウェア開発の基本は変わりません。

## このリポジトリのカスタム指示

これまでの演習では、カスタム指示が Copilot を導く方法を学びました。まだ `.github/copilot-instructions.md` を見ていない場合は、クラウドエージェントにタスクを割り当てる前に、リポジトリに含まれる指示を確認します。後の PR で影響を確認できます。

- `.github/copilot-instructions.md` の **Code standards** を確認し、TypeScript 規約と TSDoc コメントに注目します。
- `.github/instructions/unit-tests.instructions.md` の `applyTo` frontmatter が `**/*.test.ts` に一致するファイルへ適用されることを確認します。

次のセクションで **Code lacks documentation** issue を割り当てると、後の PR でこれらの指示に由来する TSDoc コメント、TypeScript 規約、ファイルヘッダーを確認できます。

## クラウドエージェントの開発環境を準備する

コードの作成には、環境の準備とセットアップスクリプトの実行が必要になる場合があります。Copilot にタスクを割り当てる場合も同様です。クラウドエージェントは GitHub Actions を使って作業環境を準備します。`.github/workflows/copilot-setup-steps.yml` のセットアップワークフローを使うと、必要な開発ツールと依存関係を用意できます。ラボ用に設定済みのワークフローでは、Node.js、プロジェクト依存関係、エンドツーエンドテスト用ブラウザー、単一 Astro アプリ用にマイグレーションとシードを行った SQLite データベースを利用できます。

```yaml
name: "Copilot Setup Steps"

# リポジトリの "Actions" タブからセットアップ手順をテストできます
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # *手順*に必要な最小限の権限を設定します。Copilot は操作用の独自トークンを受け取ります。
    permissions:
      # 依存関係をインストールするなど、セットアップ手順の一部としてリポジトリをクローンする場合は `contents: read` 権限が必要です。セットアップ手順でクローンしない場合、手順の完了後に Copilot が自動的にクローンします。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # フロントエンド / アプリのセットアップ - Node.js (アプリ全体は Astro + Drizzle/libSQL です)
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # ビルドとテスト用データを用意するため、ローカル SQLite データベースをマイグレーションしてシードします。
      - name: Set up the database
        run: npm run db:setup
```

このワークフローは通常の GitHub Actions ワークフローと同様ですが、次の点を確認します。

- `copilot-setup-steps` という単一のジョブがあり、Copilot が PR 作業を始める前に GitHub Actions で実行されます。
- `workflow_dispatch` トリガーがあるため、Copilot が実行するのを待たずに、リポジトリの **Actions** タブから手動でテストできます。

[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions

## ドキュメントを追加する

多くのプロジェクトで、ドキュメントは古くなっていたり不足していたりします。メンテナンスや新しい開発者の参加が難しくなる技術的負債ですが、Copilot はドキュメント作成が得意です。クラウドエージェントに割り当て、バックグラウンドで作業させます。後の演習で結果をレビューします。

1. 新しいブラウザータブで github.com のリポジトリに移動します。
2. **Issues** タブ、続いて **New issue** を選択します。
3. **Blank issue** を選択します。
4. **Title** に `Code lacks documentation` と入力します。
5. **Description** に次を入力します。

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

6. **Create** を選択して issue を作成します。
7. 右側の **Assign to Copilot** を選択し、割り当て画面で **Assign** を選択します。

  ![issue への Copilot の割り当て](../../../_images/shared-assign-copilot.png)

8. **Pull Requests** タブを選択し、`[WIP]: Code lacks documentation` などのタイトルの PR を開きます。一覧にまだ表示されない場合は、少し待ってからページを更新します。
9. 数分すると Copilot が ToDo リストを作成します。

> [!NOTE]
> Copilot が環境を作成し、先ほどのワークフローを実行して、プロジェクトを分析し、問題への取り組み方を決めるため、ToDo リストが PR に表示されるまで数分かかる場合があります。

10. ToDo リストと予定された作業を確認します。
11. PR のタイムラインを下にスクロールし、Copilot が issue に取り組み始めたことを示す更新を確認します。
12. **View session** を選択します。

  ![Copilot のセッションビュー](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 更新された表示が見えるよう、ページの再読み込みが必要な場合があります。

13. ライブセッションをスクロールし、Copilot がコードを調査して状態を把握し、計画を考えてコードを作成する様子を確認します。

非同期作業には数分かかる場合があります。Copilot に別のタスクを割り当て、その間にアプリケーションの機能追加に取り組みます。

## ゲーム詳細ページに関連ゲームを追加する

クラウドエージェントの利点の1つは、作業を分けられることです。デザインチーム向けの関連ゲーム機能も Copilot に割り当てましょう。

1. github.com のリポジトリに戻り、**Issues**、**New issue**、**Blank issue** の順に選択します。
2. **Title** に `Show related games on the game details page` と入力します。
3. **Description** に次を入力します。

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
    ```

4. **Create** を選択して issue を作成します。
5. 右側の **Assign to Copilot** を選択し、割り当て画面で **Assign** を選択します。

しばらくすると、issue の最初のコメントに 👀 が表示され、Copilot が作業中であることが分かります。

![Copilot が issue の作業中であることを示す eyes 絵文字](../../../_images/ex4-issue-eyes-emoji.png)

Copilot は2つ目の依頼に取り組みます。ソフトウェアエンジニアのように作業するため、常時監視せず、完了後にレビューできます。次はカスタムエージェントを作成して使います。

## まとめと次のステップ

[GitHub Copilot クラウドエージェント][copilot-agents]を使うと、issue を Copilot に割り当てて非同期に処理できます。技術的負債の解消、新機能の作成、フレームワーク間のコード移行などに役立ちます。

この演習では、コード生成環境のカスタマイズ、安全な作業、範囲が明確な issue の重要性、Copilot への issue 割り当てを学びました。クラウドエージェントがバックグラウンドで作業している間に、次はカスタムエージェントを作成して使います。[クラウドエージェントでは MCP サーバー][cloud-agent-mcp]と、前の演習で学んだカスタム指示も利用できます。

## リソース

- [Copilot クラウドエージェントについて][copilot-agents]
- [GitHub issue を Copilot に割り当てる][assign-issue]
- [Copilot クラウドエージェントのセットアップワークフローのベストプラクティス][cloud-agent-best-practices]

| [次のレッスン: カスタムエージェント →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
