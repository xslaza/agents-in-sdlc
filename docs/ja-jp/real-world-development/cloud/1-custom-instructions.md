---
title: "演習 1 - カスタム指示 (クラウドエージェント)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Copilot クラウドエージェント →][next-lesson]

生成 AI を利用するときはコンテキストが重要です。タスクの進め方に決まりがある場合や、Copilot に知っておいてほしい背景情報がある場合は、そのコンテキストを利用できるようにします。[指示ファイル][instruction-files]を使うと、Copilot に作業内容だけでなく方法も伝えられます。

この演習では、リポジトリのカスタム指示とパス別指示によって、プロジェクト固有の背景情報、コーディングガイドライン、ドキュメント規約が Copilot に伝わる方法を確認し、`.github/copilot-instructions.md` に新しいリポジトリ全体の規約を追加します。

> [!NOTE]
> VS Code や CLI の環境とは異なり、ここではプロンプトの変更前後を比較しません。Copilot クラウドエージェントは GitHub issue を非同期で処理するため、リアルタイムの比較が難しいためです。この環境でクラウドエージェントが作成した PR をレビューするときに、指示ファイルの影響を確認します。

## シナリオ

Tailspin Toys には開発慣行に関するガイドラインがあります。

- データレイヤーには必ず単体テストを用意します。
- UI はダークモードで、現代的な見た目にします。
- TSDoc ドキュメントコメントをコードに追加します。
- 各ファイルの先頭に、ファイルの役割を説明するコメントブロックを追加します。

指示ファイルを使い、Copilot がこれらの慣行に沿ってタスクを実行できるようにします。

## カスタム指示

カスタム指示を使って、コーディングスタイルや要件に関するコンテキストを Copilot に提供できます。規約、ライブラリ、コメントの書き方などを伝え、リポジトリ全体や特定のファイル種別に適用できます。

- `.github/copilot-instructions.md` は、リポジトリでのすべてのリクエストに適用される単一ファイルです。多くのリクエストに関連するプロジェクト全体の情報を含めます。
- `.github/instructions/*.instructions.md` は、特定のタスクやファイル種別に適用できます。TypeScript や Astro などの言語、UI コンポーネントの作成、単体テストなどのタスクに使用します。

> [!NOTE]
> IDE では、指示ファイルは Copilot Chat のコード生成にのみ使われ、コード補完や次の編集候補には適用されません。Copilot Chat、Copilot CLI、Copilot クラウドエージェントは、リポジトリレベルの指示と `applyTo` frontmatter を持つ `*.instructions.md` ファイルを使用します。Copilot は AGENTS.md や CLAUDE.md など、別の規約による指示ファイルもサポートしています。

### 指示ファイルを管理するためのベストプラクティス

- `copilot-instructions.md` には、作成するものの説明、プロジェクト構成、全体的なコーディング規約など、プロジェクト全体に関する指針を記載します。
- `*.instructions.md` には、単体テスト、Astro コンポーネント、データレイヤーなどのファイル種別や、特定のタスク向けの指示を記載します。
- 自然な言葉を使い、明確な指針と、よい例・避ける例を提示します。

指示ファイルの作り方は1つに決まっていません。プロジェクトに含まれる例を参考にしながら、試して調整してください。

> [!TIP]
> GitHub Copilot を使うプロジェクトでは、指示ファイルを十分に用意すると役立ちます。このプロジェクトには [UI 更新][ui-instructions]や [Astro][astro-instructions]など、さまざまな作業向けの指示があります。VS Code の **チャットの構成 → エージェント指示を生成**や Copilot CLI の `/init` など、Copilot に指示ファイルを作成してもらう方法もあります。テンプレートや例は [awesome-copilot][awesome-copilot]で確認できます。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトのカスタム指示を確認する

リポジトリに用意されているコア指示ファイルと、さまざまなタスク用の `*.instructions.md` ファイルをエディターまたは GitHub Web UI で確認します。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの説明、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などを確認します。**Code standards** 内には **GitHub Actions Workflows** の指針もあります。Copilot とのすべてのやりとりに適用されます。
3. `.github/instructions` フォルダーを確認します。Astro、Drizzle データレイヤー、テストなどの指示があります。
4. `.github/instructions/unit-tests.instructions.md` を開き、先頭の `applyTo` フィールドを確認します。これはリポジトリルートを基準とする glob で、たとえば `**/*.test.ts` に一致する TypeScript テストに適用されます。
5. プロジェクトの単体テスト作成に関する指針を確認します。
6. `.github/instructions/drizzle.instructions.md` の末尾を開き、関連する指示ファイルとプロジェクトファイルへのリンクを確認します。パスはリポジトリルートではなく指示ファイルを基準にしています。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションにはコーディング規約がありますが、コード内のドキュメントに関する要件はまだありません。次に TSDoc とファイル先頭コメントの規則を追加します。

## リポジトリの規約を追加する

この演習では、TSDoc コメントとファイルレベルのコメントをコードに追加するプロジェクト共通の規則を設定します。後の演習で issue を割り当てるとき、クラウドエージェントがこの指示を参照します。まずブランチを作成します。

1. Codespace のターミナルで新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions-cloud
   ```

2. `.github/copilot-instructions.md` を開き、**Code formatting requirements** セクションを探します (27行目付近)。TSDoc などのコード内ドキュメントに関する規則がまだないことを確認します。
3. 既存の規約の下に次の Markdown を追加します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> リポジトリレベルの `.github/copilot-instructions.md` は、プロジェクト全体の規約を記載する場所です。特定の言語、ファイル種別、タスク向けには `*.instructions.md` を使います。

## 指示の変更をコミット、プッシュ、マージする

クラウドエージェントは issue が対象とするブランチの指示を読み込みます。次の演習で割り当てる issue からエージェントを `main` で開始するため、指示の変更を `main` に反映します。

1. ステージングしてコミットします。

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. ブランチをプッシュします。

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. github.com で `custom-instructions-cloud` から `main` への PR を開き、マージします。次の演習で issue を割り当てると、クラウドエージェントが新しい指示を読み取れるようになります。

> [!TIP]
> このワークショップでは `main` に直接作業してもかまいません。その場合はブランチ作成を省略して、変更を `main` にコミットします。ブランチを使う手順は、実際のプロジェクトに近い流れにするためのものです。

## まとめと次のステップ

このプロジェクトの指示ファイルから Copilot がコンテキストを取得する方法を確認し、リポジトリ全体の規約を `.github/copilot-instructions.md` に追加しました。後の演習では、クラウドエージェントが作成した PR でこの規約が使われます。

次は[最初の issue を Copilot クラウドエージェントに割り当てます][next-lesson]。

## リソース

- [GitHub Copilot のカスタマイズに使う指示ファイル][instruction-files]
- [カスタム指示を作成するためのベストプラクティス][instructions-best-practices]
- [Copilot に効果的なカスタム指示を書くための5つのヒント][copilot-instructions-five-tips]
- [Awesome Copilot — 指示ファイルなどのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
