---
title: "演習 2 - Copilot エージェントモードで機能を追加する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

アプリケーションの小さな更新でも、複数ファイルの編集やテスト実行が必要になる場合があります。開発者は必要なファイルを探し、変更し、テストし、デバッグし、見落としたファイルを見つけて再度修正することになります。Copilot エージェントモードを使うと、IDE の中でより自律的に作業できます。プロジェクトを調べ、必要なファイルを更新し、テストなどを実行し、見つかった問題を自動的に修正します。サイトへの機能追加に使ってみましょう。

> [!NOTE]
> 名前は似ていますが、エージェントモードとクラウドエージェントは異なる用途です。エージェントモードは IDE 内で動作し、すばやいフィードバックと対話を可能にします。クラウドエージェントはチームメンバーのように非同期で働き、issue やプルリクエストを通じてやりとりします。

この演習では、エージェントモードがプロジェクトを調査して関連ファイルを特定し、UI とデータレイヤーにわたる新機能を実装する方法を学びます。マージ前に生成された変更とテストもレビューします。

## シナリオ

ゲーム一覧が大きくなってきたため、カテゴリーや出版社で絞り込みたいと考えています。前の演習で出版社用ヘルパーを追加しました。Copilot エージェントモードで、データレイヤー、UI、テストの残りを完成させます。

## Tailspin Toys の Web サイトを実行する

変更前に Tailspin Toys のサイトを確認します。これは開発者をテーマにしたボードゲームのクラウドファンディングサイトです。ゲーム一覧と詳細を表示する単一の Astro アプリで、ビルド時に静的 HTML を生成します。ページは frontmatter 内で Drizzle ORM を通じてローカルの SQLite データベースを直接照会します。独立したバックエンド API やクライアント側 UI フレームワークはありません。データアクセスヘルパーは `src/lib/` に置き、インタラクティブな動作には標準 DOM API を使う Astro `<script>` を利用します。

### サイトを起動する

1. 前の演習後の `main` ブランチにいることを確認し、Codespace に戻ります。
2. Codespace 内で <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押してターミナルを開きます。
3. 絞り込み作業用のブランチを作成します。

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. サイトを起動します。

   ```bash
   npm run dev
   ```

   Astro の開発サーバーが起動すると、次のような URL が表示されます。

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

5. <kbd>Command</kbd> (Mac) または <kbd>Ctrl</kbd> (Windows/Linux) を押しながら、ターミナルの `http://localhost:4321` を選択してサイトを開きます。

> [!NOTE]
> Codespace のターミナルで localhost の URL を選択すると、`https://<your-codespace-name>-4321.app.github.dev/` にリダイレクトされます。これは Web サーバーをホストしている Codespace へのプライベートトンネルです。

主な機能は、タイトル、画像、説明を表示する**ホームページ**と、ゲームを選択するとタイトル、説明、出版社、カテゴリーなどを表示する**ゲーム詳細ページ**です。

## Copilot でバックログを調べる

> [!TIP]
> **Copilot Chat を開く**
>
> Codespace に戻り、Copilot Chat パネルを開き、**New Chat** を選択して新しい会話を始めます。モードとモデルの選択は各手順で指定します。

テンプレートからプロジェクトを作成すると、issue のバックログも自動的に作成されます。Copilot に一覧を表示してもらいましょう。

1. Chat ビューのエージェント一覧から **Agent** を選択します。エージェントは自律的に計画し、ファイルを編集し、ターミナルコマンドを実行してツールを呼び出します。

   ![Chat ビューのエージェント選択画面](../../../_images/shared-chat-mode-selector.png)

2. 利用可能なモデル一覧から **Claude Sonnet 4.5** を選択します。

> [!CAUTION]
> ワークショップの作成者が特定のモデルを推奨する意図はありません。手順を作成したときに Claude Sonnet 4.5 を使用したため、似た体験にする目的で記載しています。LLM は確率的に動作するため、提案は記載例と異なる場合があります。これは正常です。

> [!NOTE]
> 確率的な動作により、Copilot は別の MCP コマンドを使う場合がありますが、タスクは同様に完了できるはずです。

3. 次のプロンプトを送信してバックログについて質問します。

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. **Continue** を選択してすべての issue を一覧表示するコマンドを実行します。
5. Copilot が生成した優先順位付きの issue 一覧を確認します。

## 指示ファイルを確認する

エージェントにコードを生成させる前に、Copilot にコンテキストを与える指示ファイルを確認します。Web サイトへの機能追加の進め方を説明する [UI 指示ファイル](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md)を使います。

1. Codespace で `.github/instructions/ui.instructions.md` を開きます。
2. アーキテクチャの概要、コンポーネントの設計、テスト容易性、アクセシビリティの原則、Astro、Tailwind CSS、Drizzle 向け指示ファイルへのリンクを確認します。

> [!TIP]
> 指示ファイルでは、ほかの指示ファイルやプロジェクト内のファイルを参照できます。パスは指示ファイルの場所を基準とします。これにより、再利用や分割、例やテンプレートの共有ができます。

## 絞り込み機能を実装する

絞り込みには、データレイヤー (`src/lib/`) のロジック、動作を確認するテスト、ゲーム一覧ページの UI 更新が必要です。テストが成功したことを確認してからマージします。

1. 現在の Copilot 会話を続けるか、**New Chat** で新しく始めます。
2. **Add Context**、**Instructions**、**ui** の順に選択します。

   ![UI 指示ファイルを追加する例](../../../_images/ex3-select-instructions-file.png)

3. Chat ビューのエージェント一覧で **Agent** が選択されていることを確認します。
4. モデルが **Claude Sonnet 4.5** のままであることを確認します。
5. 関連 issue の要件に基づいて実装するよう、次のプロンプトを送ります。

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Copilot がプロジェクトを調査し、データレイヤー、UI、テストを見つけて変更とテストを進める様子を確認します。

   ![Copilot がプロジェクトファイルを調査する画面](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot はプロジェクトの調査、変更、テストを繰り返します。作業には数分かかる場合があります。作業中、エディターに **Keep** と **Undo** が表示されることがあります。Copilot が完了するとすべての変更に対する選択肢が表示されるため、進行中に選択する必要はありません。

7. Copilot から求められたら **Continue** を選択してテストを実行します。

   ![Copilot Chat がテスト実行の確認を求める画面](../../../_images/ex3-agent-mode-run-tests.png)

8. 作業中に一時停止したりテストが失敗したりしても問題ありません。Copilot はエラーがないと判断するまでコード生成とテストを繰り返します。

   ![Copilot エージェントモードの完了した Chat セッション](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 生成されたコードに問題がないか確認します。

> [!CAUTION]
> Copilot やほかの AI ツールが生成したコードは、必ずレビューしてください。

10. サイトを表示しているブラウザーに戻り、新機能を試します。
11. 動作とコードを確認したら、Copilot Chat で **Keep** を選択します。

## まとめと次のステップ

GitHub Copilot エージェントモードで Tailspin Toys に機能を追加しました。エージェントモードで UI とデータレイヤーにわたる変更を調整し、プロジェクトの調査、関連ファイルの特定、変更とテストのレビューを行いました。

次は [Playwright MCP サーバー][next-lesson]で機能をテストし、プルリクエストを作成します。

### おまけの演習 — ページネーションを実装する

ゲーム一覧が増えるとページネーションが必要です。この演習で学んだことを使い、Copilot に実装を依頼します。既存の指示に従うこと、ユーザーがページサイズを選べるようにするか固定値にするか、望む実装に必要な情報をプロンプトに含めることを検討します。必要に応じて Copilot に追加の変更やコンテキストを伝えます。

## リソース

- [Copilot の Ask、Edit、Agent モードの違いと使い分け][choose-mode]
- [VS Code のエージェントモード][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
