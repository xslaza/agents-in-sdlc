---
title: "演習 1 - カスタム指示 (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: エージェントモード →][next-lesson]

生成 AI を利用するときはコンテキストが重要です。タスクの進め方に決まりがある場合や、Copilot に知っておいてほしい背景情報がある場合は、そのコンテキストを利用できるようにします。[指示ファイル][instruction-files]を使うと、コード生成の指針を Copilot に伝えられます。

この演習では、リポジトリのカスタム指示とパス別指示によって、プロジェクト固有の背景情報、コーディングガイドライン、ドキュメント規約が Copilot に伝わる方法を確認します。まず現在の指示で絞り込み用データヘルパー (publishers helper) を作成し、`.github/copilot-instructions.md` に新しい共通規約を加え、同じプロンプトを再実行して変化を確認します。最後に指示とヘルパーの変更を `main` に反映し、次の演習から使えるようにします。

> [!CAUTION]
> 生成コードが設定した規約の一部と異なる場合があります。Copilot の動作は確率的です。この演習では出力を一字一句一致させるのではなく、指示の更新後に現れる傾向の変化を確認します。

## シナリオ

Tailspin Toys には開発手法に関するガイドラインがあります。

- データレイヤーには必ず単体テストを用意します。
- UI はダークモードで、現代的な見た目にします。
- TSDoc ドキュメントコメントをコードに追加します。
- 各ファイルの先頭に、ファイルの役割を説明するコメントブロックを追加します。

指示ファイルを使い、Copilot がこれらの慣行に沿ってタスクを実行できるようにします。

## カスタム指示

カスタム指示を使って、コーディングスタイルや要件に関するコンテキストを Copilot に提供できます。規約、ライブラリ、コメントの書き方などを伝え、リポジトリ全体や特定のファイル種別に適用できます。

- `.github/copilot-instructions.md` は、リポジトリでのすべてのリクエストに適用される単一ファイルです。多くのリクエストに関係するプロジェクト全体の情報を含めます。
- `.github/instructions/*.instructions.md` は特定のタスクやファイル種別に適用できます。TypeScript や Astro などの言語、UI コンポーネントの作成、単体テストなどのタスクに使用します。

> [!NOTE]
> IDE では、指示ファイルは Copilot Chat のコード生成にのみ使われ、コード補完や次の編集候補には適用されません。Copilot Chat、Copilot CLI、Copilot クラウドエージェントは、リポジトリレベルの指示と `applyTo` frontmatter を持つ `*.instructions.md` ファイルを使用します。AGENTS.md や CLAUDE.md など、別の規約による指示ファイルもサポートされています。

### 指示ファイルを管理するためのベストプラクティス

- `copilot-instructions.md` には、作成するものの説明、プロジェクト構成、全体的なコーディング規約など、プロジェクト全体に関する指針を記載します。
- `*.instructions.md` には、単体テスト、Astro コンポーネント、データレイヤーなどのファイル種別や、特定のタスク向けの指示を記載します。
- 自然な言葉を使い、明確な指針と、よい例・避ける例を提示します。

指示ファイルの作り方は1つに決まっていません。プロジェクトの例を参考に、試して調整してください。

> [!TIP]
> GitHub Copilot を使うプロジェクトでは、指示ファイルを十分に用意すると役立ちます。このプロジェクトには [UI 更新][ui-instructions]や [Astro][astro-instructions]など、さまざまな作業向けの指示があります。VS Code の **チャットの構成 → エージェント指示を生成**や Copilot CLI の `/init` など、Copilot に指示ファイルを作成してもらう方法もあります。テンプレートや例は [awesome-copilot][awesome-copilot]で確認できます。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトのカスタム指示を確認する

リポジトリに用意されているコア指示ファイルと、さまざまなタスク用の `*.instructions.md` ファイルをエディターまたは GitHub Web UI で確認します。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの説明、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などを確認します。**Code standards** 内には **GitHub Actions Workflows** の指針もあります。
3. `.github/instructions` フォルダーを確認します。Astro、Drizzle データレイヤー、テストなどの指示があります。
4. `.github/instructions/unit-tests.instructions.md` を開きます。`applyTo` はリポジトリルートを基準とする glob で、たとえば `**/*.test.ts` に一致する TypeScript テストに適用されます。
5. プロジェクトの単体テスト作成に関する指針を確認します。
6. `.github/instructions/drizzle.instructions.md` の末尾を開き、関連する指示ファイルや既存ファイルへのリンクを確認します。これにより大きな指示を再利用可能な小さなファイルに分け、例を参照できます。パスは指示ファイルを基準にしています。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションにはプロジェクト規約がありますが、コード内のドキュメントに関する要件はまだありません。次に TSDoc コメントとファイル先頭コメントの規則を追加します。

## 変更用ブランチを作成する

1. 前の演習で使った Codespace に戻ります。
2. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) でターミナルを開きます。
3. ブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions
   ```

## 指示を変更する前に Copilot Chat を使う

> [!TIP]
> **Copilot Chat を開く**
>
> 以降の演習を始める前に Codespace に戻り、Copilot Chat パネルを開き、**New Chat** を選択して新しい会話を始めます。モードとモデルの選択は演習によって異なります。必要な場合は各手順で説明します。

指示ファイルの影響を確認するため、まず現在の指示でプロンプトを送信し、後で指示を更新した後に同じプロンプトを再送します。

1. Copilot が必要なコンテキストだけを見るように、以前の演習のエディタータブを閉じます。
2. `src/lib/publishers.ts` を開き、ヘルパーの配置先を示します。
3. Chat ビューのエージェント一覧から **Agent** を選択します。

   ![Chat ビューのエージェント選択画面](../../../_images/shared-chat-mode-selector.png)

4. 次のプロンプトを送ります。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot がプロジェクトを調べてコードを適用します。ヘルパーファイルとテストが作成または更新される場合があります。
6. 提案されたヘルパーが、データレイヤーの指針 (`.github/instructions/drizzle.instructions.md`) に基づき、`db` クライアントを最初の引数として受け取り、型付きの出版社配列を返すことを確認します。この指示は `src/lib/*.ts` に適用されます。
7. 提案されたコードには、TSDoc コメントとファイルレベルのコメントがないことを確認します。

> [!CAUTION]
> Copilot は確率的に動作するため、指示がなくてもドキュメントコメントを追加する場合があります。その場合も問題ありません。指示を更新した後に一貫性が改善されることがこの演習のポイントです。

## リポジトリ共通の規約を追加する

1. `.github/copilot-instructions.md` を開きます。
2. **Code formatting requirements** セクション (27行目付近) を探します。既存の規約にコード内ドキュメントがないことを確認します。
3. 次の Markdown を既存の規約の下に追加し、ファイルヘッダーと TSDoc を指示します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> リポジトリ全体の規約は `.github/copilot-instructions.md` に、特定の言語、ファイル種別、タスク向けの規約は `*.instructions.md` に記載します。

## プロンプトを再実行して変化を確認する

1. Copilot Chat に戻り、**New Chat** を選択してコンテキストをクリアします。
2. `src/lib/publishers.ts` を選択し、対象ファイルを示します。
3. 先ほどと**同じプロンプト**を送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. 提案されたファイルの先頭に、次のようなコメントブロックがあることを確認します。

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. 関数に次のような TSDoc コメントが含まれることを確認します。

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

新しい規約を Copilot に伝え、後の演習で利用する実際のコードに適用しました。

## 指示とブランチをコミットしてプッシュする

指示ファイルもほかの資産と同じようにバージョン管理します。

1. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) でターミナルを開きます。
2. `git status` を実行し、指示とヘルパーの変更があることを確認します。
3. 指示ファイルと Copilot がヘルパー用に変更したすべてのファイルをステージしてコミットします。テストなどの追加変更があれば、それらも追加します。

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # If git status shows additional supporting updates (for example tests), add those files too.
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. ブランチをリポジトリにプッシュします。

   ```bash
   git push -u origin custom-instructions
   ```

## プルリクエストを作成してマージする

プッシュしたブランチから PR を作成し、バックログのドキュメント規約 issue に関連付けます。GitHub のツールを使える Copilot に、issue を探して PR を作成し、さらにマージするよう依頼します。

> [!NOTE]
> この演習では Copilot に初めて GitHub 上の操作を依頼します。テンプレートには GitHub のツールがあらかじめ設定されています。初回利用時に VS Code からサインインを求められた場合は、手順に従って認証します。この接続方式 (Model Context Protocol) は後の演習で学びます。

1. Codespace の Copilot Chat を開きます。
2. <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> (Windows/Linux) で Copilot Chat ビューを開き、エージェント一覧から **Agent** を選択します。
3. 指示ファイルの更新と、新しい publishers helper の基盤が分かる PR を現在のブランチから作成するよう依頼します。

   ```plaintext
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Copilot が issue を探して PR を作成する様子を確認します。
5. GitHub の操作を許可するよう求められた場合は、実行内容を確認して適切に **Allow** を選択します。
6. PR が作成されたら、次のプロンプトでマージしてローカルのブランチを `main` に戻すよう依頼します。

   ```plaintext
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

7. GitHub の操作やシェルコマンドを許可するよう求められた場合は、内容を確認して適切に **Allow** を選択します。

GitHub Copilot の支援で PR を作成し、マージできました。

## まとめと次のステップ

この演習では、指示ファイルが Copilot にコンテキストを伝える方法を確認し、VS Code の Copilot Chat で次の作業を行いました。

- 既存の指示でコード生成プロンプトを送り、提案を確認しました。
- `.github/copilot-instructions.md` にリポジトリ全体の規約を追加しました。
- 同じプロンプトを再実行し、新しい規約が提案に反映されることを確認しました。
- 指示とヘルパーの基盤を `main` にコミットし、次の演習で利用できるようにしました。

次は[エージェントモード][next-lesson]で、Copilot にコードベース全体にわたる新機能を実装させます。

## リソース

- [GitHub Copilot のカスタマイズに使う指示ファイル][instruction-files]
- [カスタム指示を作成するためのベストプラクティス][instructions-best-practices]
- [Copilot に効果的なカスタム指示を書くための5つのヒント][copilot-instructions-five-tips]
- [GitHub Copilot の個人用カスタム指示][personal-instructions]
- [Awesome Copilot — 指示ファイルなどのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
