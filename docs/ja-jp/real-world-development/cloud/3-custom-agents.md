---
title: "演習 3 - カスタムエージェント"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## カスタムエージェントとは

GitHub Copilot の[カスタムエージェント][custom-agents-concept]を使うと、開発ワークフロー内の特定のタスクや分野に合わせた AI アシスタントを作成できます。リポジトリの `.github/agents` フォルダーや `~/.copilot/agents` に Markdown ファイルを置き、指示、ベストプラクティス、コーディングパターン、専門知識を定義します。たとえば、[WCAG][wcag] 準拠を確認するアクセシビリティエージェント、安全なコーディングを確認するセキュリティエージェント、一貫したテストパターンを守るテストエージェントを作れます。

各ファイルには、少なくとも `name` と `description` を含む YAML frontmatter と、その後にエージェントの動作、専門分野、指示を記載する Markdown プロンプトが必要です。

### カスタムエージェントとエージェントスキルの違い

カスタムエージェントと[エージェントスキル][agent-skills-concept]には共通点があります。どちらも主に Markdown ファイルで定義され、AI が作業する方法を伝えます。分かりやすく言うと、**カスタムエージェントは作業者、スキルは道具**です。

カスタムエージェントには独自のコンテキストウィンドウがあり、作業の一部としてスキルやほかのエージェントを調整できます。この演習では、アクセシビリティカスタムエージェントがサイトをガイドラインに沿って確認、更新します。その際、プルリクエストワークフローやテスト実行を管理するスキルなどを呼び出せます。

> [!NOTE]
> カスタムエージェントの作り方に唯一の正解はありません。AI のほかの機能と同様に、環境やシナリオに合わせて試し、改善してください。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

## シナリオ

Tailspin Toys は、視覚能力や好みにかかわらず、誰もがクラウドファンディングプラットフォームを利用できるようにしたいと考えています。ユーザーから、現在のダークテーマはテキストと背景色のコントラストが不十分で読みにくいという意見が寄せられました。デザインチームは、オンとオフを切り替えられる高コントラストモードを求めています。

アクセシビリティは重要なため、カスタムエージェントを使って機能をすばやく作成します。

この演習では、アクセシビリティカスタムエージェントを確認し、Copilot に高コントラストモードを実装させます。

## アクセシビリティカスタムエージェントを確認する

アクセシビリティ用のカスタムエージェントはすでに用意されています。Codespace に戻り、内容を確認します。

1. `.github/agents/accessibility.md` を開きます。
2. `name` と `description` を含む YAML frontmatter を確認します。

> [!CAUTION]
> カスタムエージェントには、`name` と `description` を含む frontmatter が必要です。

3. 続くセクションを読み、アクセシビリティに配慮した Web サイトのコード生成に関する責任、ベストプラクティス、HTML/CSS/JavaScript のコード例、よくある落とし穴を確認します。

## issue を作成して割り当てる

Mission control は、この環境のエージェントを操作する場所です。Copilot クラウドエージェントにタスクを割り当て、進捗を監視し、進行中のセッションに指示を追加できます。高コントラストモードの作成を依頼します。

1. リポジトリに移動します。
2. **Issues** タブを選択します。
3. **New issue** を選択して新しい issue の作成画面を開きます。
4. **Blank issue** を選択します。
5. **Title** に `Add high contrast mode to website` と入力します。
6. **Description** に次を入力します。

    ```plaintext
    We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
    ```

7. **Create** を選択して issue を作成します。
8. 右側の **Assign to Copilot** を選択して割り当て画面を開きます。
9. 一覧から **Accessibility agent** を選択します。

    ![クラウドエージェントの割り当て画面で、カスタムエージェントと Accessibility が選択された状態](../../../_images/ex5-select-custom-agent.png)

10. **Assign** を選択します。Copilot がバックグラウンドで作業を開始します。

## まとめと次のステップ

GitHub Copilot の[カスタムエージェント][custom-agents]と、特定のタスクや分野に特化した AI アシスタントについて学びました。カスタムエージェントを使うと、チームの専門知識や規約を再利用可能な形で共有できます。

この演習では、カスタムエージェントの定義方法とタスクの割り当て方法を確認しました。Copilot が高コントラストモードを実装している間に、[Mission control からセッションを監視して指示します][next-lesson]。

## リソース

- [カスタムエージェントについて][custom-agents]
- [組織でカスタムエージェントを利用する準備][org-custom-agents]
- [エンタープライズでカスタムエージェントを利用する準備][enterprise-custom-agents]

---

| [← 前のレッスン: GitHub Copilot クラウドエージェント][previous-lesson] | [次のレッスン: エージェントの監視と管理 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents
