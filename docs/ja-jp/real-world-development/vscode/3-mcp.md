---
title: "演習 3 - Playwright MCP サーバーで機能をテストする"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: エージェントモード][previous-lesson] · [次のレッスン: カスタムエージェント →][next-lesson]

エージェントモードで絞り込み機能を作成しました。プルリクエストを開く前に、ブラウザーで実際に動作することを確かめましょう。自分でアプリを操作する代わりに、**Playwright MCP サーバー**を接続し、Copilot に実際のブラウザーを操作させて機能をテストします。その後、ブランチを公開して PR を作成します。

この演習では、Model Context Protocol (MCP) と MCP サーバーで Copilot にツールを追加する方法を学び、Playwright MCP サーバーをワークスペースに追加し、ブラウザーで機能をテストしてからブランチと PR を公開します。

## Model Context Protocol (MCP) とは

エージェントモードは、エディターの外部にアクセスできるとさらに便利です。Model Context Protocol (MCP) は Copilot が外部のツールやサービスと通信するための標準的な方法です。

![エージェントモードがコンテキスト、LLM、MCP サーバーや VS Code 拡張機能のツールと連携する仕組みを示す図](../../../_images/ex1-mcp-diagram.png)

[Model Context Protocol (MCP)](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/) によって、AI エージェントは外部のツールやサービスと通信できます。リソースを使って最新情報にアクセスし、ツールを使ってユーザーに代わる操作を実行します。

これらのツールとリソースは、エージェントと外部サービスをつなぐ MCP サーバーを通じて利用できます。MCP サーバーは既存 API や npm パッケージなどのツールと通信し、エージェントが利用できる機能を提供します。

- **[GitHub MCP Server](https://github.com/github/github-mcp-server)** は、GitHub リポジトリ、issue、プルリクエストを管理する API を提供します。
- **[Playwright MCP Server](https://github.com/microsoft/playwright-mcp)** は、Web ページへの移動、フォーム入力、ボタン選択などを自動化します。

ほかにもさまざまなツールやリソースにアクセスできる MCP サーバーがあります。GitHub は、サーバーを探してエコシステムに貢献するための [MCP レジストリ](https://github.com/mcp)をホストしています。

> [!CAUTION]
> セキュリティの観点から、MCP サーバーはほかのプロジェクト依存関係と同様に扱ってください。利用前にソースコードをよく確認し、公開元を検証し、セキュリティへの影響を検討します。信頼できる MCP サーバーだけを使い、機密リソースや操作へのアクセス許可には注意してください。

## MCP の設定を確認する

`.vscode/mcp.json` ファイルで、この VS Code ワークスペースが利用できる MCP サーバーを設定します。

1. Codespace で `.vscode/mcp.json` を開きます。
2. `github` サーバーがすでに設定されています。

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        }
      }
    }
    ```

この `github` 設定はプロジェクトテンプレートに含まれているため、前の演習で Copilot がバックログの issue を参照できました。[リモート GitHub MCP サーバー][remote-github-mcp-server]を使うので、ローカルへのインストールは不要です。VS Code は HTTP 経由で接続し、初めてツールを使うときに GitHub 認証を求めます。

## Playwright MCP サーバーを追加する

[Playwright MCP サーバー][playwright-mcp-server]は Copilot が操作できるブラウザーを提供します。

1. `.vscode/mcp.json` の `github` と並べて `playwright` エントリを追加します。

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        },
        "playwright": {
          "command": "npx",
          "args": ["@playwright/mcp@latest", "--headless"]
        }
      }
    }
    ```

2. ファイルを保存します。

リモートの `github` サーバーと異なり、`playwright` はローカルサーバーです。VS Code が `npx @playwright/mcp@latest` を実行して起動します。`--headless` は画面を表示せずにブラウザーを実行するオプションです。Codespace には表示用デスクトップがないため必要です。

> [!NOTE]
> Tailspin Toys ではエンドツーエンドテストに Playwright を使うため、ブラウザーはすでにインストールされているはずです。Copilot がブラウザーの不足を報告した場合は、`npx playwright install chromium` を実行してからもう一度試します。

## サーバーを起動して信頼する

VS Code は MCP サーバーを**必要に応じて**起動します。Copilot がサーバーのツールを初めて必要としたときに起動し、信頼してよいか確認します。

1. `.vscode/mcp.json` の `playwright` エントリ上部に表示された **Start** を選択し、サーバーを起動して設定を確認します。
2. VS Code からサーバーを信頼するか尋ねられた場合は、設定を確認して信頼することを選びます。

手動での起動は省略できます。その場合、次の手順で Copilot が初めてツールを使うときに VS Code が起動し、信頼を確認します。

## 絞り込み機能をテストする

Playwright MCP サーバーを使うと、エージェントはページを開き、移動し、絞り込みを適用し、結果を読み取って報告できます。自分でアプリを操作せず、会話を続けながら機能を確認できます。

内部では、Playwright MCP サーバーはスクリーンショットではなくページの[アクセシビリティツリー][playwright-mcp-server]を使います。ボタン、リンク、リスト項目などの構造化されたラベル付き要素をもとにエージェントが判断するため、機能確認と同時に簡易的なアクセシビリティチェックも行えます。

サーバーを接続しアプリを起動したら、次のプロンプトで絞り込み機能を確認します。

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Copilot は Playwright MCP サーバー経由でブラウザーを起動し、手順に沿って確認し、結果を報告します。issue の受け入れ条件と結果を比較してください。問題があれば、PR を作成する前に質問するか、コードの修正を依頼します。

> [!NOTE]
> テストする前にアプリが `http://localhost:4321` で実行されていることを確認します。開発サーバーを停止した場合は、プロンプトを送る前に再起動します。Playwright MCP サーバーを初めて使うときにブラウザーのダウンロードが必要になる場合があります。見つからない場合は `npx playwright install chromium` を実行します。

[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp

## ブランチを公開してプルリクエストを作成する

機能が動作することを確認したら、チームがレビューできるよう PR を開きます。まず `filtering-vscode` ブランチを公開します。

1. Codespace の **Source Control** パネルに移動し、Copilot の変更を確認します。
2. **+** アイコンで変更をステージします。
3. **Sparkle** ボタンでコミットメッセージを生成します。

   ![Copilot の変更を表示する Source Control パネル](../../../_images/ex3-source-control-changes.png)

4. **Publish** を選択してブランチをリポジトリにプッシュします。

## プルリクエストを作成する

github.com や GitHub コマンドラインインターフェイス (CLI) などで PR を作成できます。ここでは GitHub ツールが接続されている Copilot に依頼します。関連 issue を探して PR に関連付けられます。

1. Copilot Chat パネルに移動し、**New Chat** で新しいセッションを開始します。
2. エージェント一覧で **Agent** を選択し、GitHub ツールが使えるようにします。
3. 次のプロンプトで PR の作成を依頼します。

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

4. Copilot が情報を集めて操作を行う際に、必要に応じて **Continue** を選択します。GitHub ツールの初回利用時に認証を求められた場合は、手順に従います。
5. Copilot が issue を探して PR を作成することを確認します。
6. Copilot が生成したリンクを選択し、PR をレビューします。ただし、まだマージしないでください。

## まとめと次のステップ

MCP と MCP サーバーで Copilot にツールを追加する方法を学び、Playwright MCP をワークスペースに追加して、ブラウザーで絞り込み機能をテストしました。ブランチを公開して PR も作成しました。

MCP サーバーを使って機能をテストしましたが、Copilot を拡張する方法は MCP だけではありません。次はアクセシビリティレビューなど、対象を絞った作業を効率化する[カスタムエージェントを作成します][next-lesson]。

## リソース

- [MCP とは何か、なぜ話題になっているのか][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [GitHub MCP Server][github-mcp-server]
- [GitHub MCP Registry][mcp-registry]
- [VS Code の MCP サーバー][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
