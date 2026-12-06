---
title: "演習 4 - カスタムエージェント"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## カスタムエージェントとは

GitHub Copilot の[カスタムエージェント][custom-agents-concept]を使うと、開発ワークフロー内の特定のタスクや分野に合わせた AI アシスタントを作成できます。リポジトリの `.github/agents` フォルダーに Markdown ファイルを置き、指示、ベストプラクティス、コーディングパターン、専門知識を定義します。たとえば、[WCAG][wcag] 準拠を確認するアクセシビリティエージェント、安全なコーディングを確認するセキュリティエージェント、一貫したテストパターンを守るテストエージェントを作れます。

プロジェクト内の `.github/agents` またはグローバルな `~/.copilot/agents` にある Markdown ファイルでエージェントを定義します。各ファイルには、少なくとも `name` と `description` を含む YAML frontmatter と、その後に動作、専門分野、指示を記載する Markdown プロンプトが必要です。

### カスタムエージェントとエージェントスキルの違い

カスタムエージェントと[エージェントスキル][agent-skills-concept]には共通点があります。どちらも主に Markdown ファイルで定義され、AI が作業する方法を伝えます。分かりやすく言うと、**カスタムエージェントは作業者、スキルは道具**です。

カスタムエージェントには独自のコンテキストウィンドウがあり、作業の一部としてスキルやほかのエージェントを調整できます。このラボでは、アクセシビリティカスタムエージェントがサイトをガイドラインに沿って確認、更新します。その際、プルリクエストワークフローやテスト実行を管理するスキルなどを呼び出せます。

> [!NOTE]
> カスタムエージェントの作り方に唯一の正解はありません。AI のほかの機能と同様に、環境やシナリオに合わせて試し、改善してください。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

## シナリオ

Tailspin Toys は、視覚能力や好みにかかわらず誰もがクラウドファンディングプラットフォームを利用できるようにしたいと考えています。ユーザーから、現在のダークテーマはテキストと背景色のコントラストが不十分で読みにくいという意見が寄せられました。デザインチームは、オンとオフを切り替えられる高コントラストモードを求めています。

この演習では、アクセシビリティカスタムエージェントを確認して、Copilot Chat で高コントラストモードを実装します。

## アクセシビリティカスタムエージェントを確認する

アクセシビリティ用のカスタムエージェントはすでに用意されています。Codespace に戻り、新しいブランチを `main` から作成してからファイルを確認します (演習 3 の絞り込み PR とはブランチを分けます)。

```bash
git checkout main
git pull
git checkout -b accessibility-vscode
```

1. `.github/agents/accessibility.md` を開きます。
2. `name` と `description` を含む YAML frontmatter を確認します。

> [!CAUTION]
> カスタムエージェントには `name` と `description` を含む frontmatter が必要です。

3. アクセシビリティに配慮した Web サイトのコード生成に関する責任、ベストプラクティス、HTML/CSS/JavaScript のコード例、よくある落とし穴を確認します。

## Copilot Chat でカスタムエージェントを使う

VS Code の Copilot Chat ビュー下部にあるエージェント一覧には、`.github/agents` で定義されたカスタムエージェントが表示されます。エージェントを選ぶと、その指示とツールに合わせてセッションが設定されます。

> [!TIP]
> **Copilot Chat を開く**
>
> Codespace に戻り、Copilot Chat パネルを開き、**New Chat** で新しい会話を始めます。モードとモデルの選択は演習によって異なります。

1. Chat ビューのエージェント一覧から **Agent** を選択します。

   ![Chat ビューのエージェント選択画面](../../../_images/shared-chat-mode-selector.png)

2. Chat ビュー下部のエージェント一覧 (既定では **default** と表示) を選択します。
3. 一覧から **Accessibility agent** を選びます。
4. 次のプロンプトを送信します。

    ```plaintext
    Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
    ```

5. Copilot Chat がコードベースを調査し、変更を提案してプロジェクトファイルに適用します。変更はファイルパスと差分とともにチャットに表示されます。
6. エージェントが編集したファイルに合わせて、**Files changed** の表示が更新されます。

> [!NOTE]
> 作業には数分かかる場合があります。Copilot は Astro コンポーネント、CSS、関連テストなどのファイルを変更します。

次の演習では、作業中のセッションを確認して追加指示を送ります。

## まとめと次のステップ

GitHub Copilot の[カスタムエージェント][custom-agents]と、特定のタスクや分野に特化した AI アシスタントについて学びました。次は[エージェントの作業を監視して方向付け][next-lesson]、変更を確認しながら、同じセッションにライトモードの切り替えを追加します。

## リソース

- [カスタムエージェントについて][custom-agents]
- [IDE でカスタムエージェントを作成する][creating-custom-agents-ide]
- [VS Code のカスタムエージェント][custom-agents-vscode]
- [カスタムエージェントの設定][custom-agents-config]
- [awesome-copilot のカスタムエージェント][awesome-copilot-agents]

---

| [← 前のレッスン: Playwright MCP サーバーで機能をテストする][previous-lesson] | [次のレッスン: エージェントの監視と管理 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
[awesome-copilot-agents]: https://github.com/github/awesome-copilot/tree/main/agents
