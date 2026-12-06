---
title: "レッスン 4 - カスタム指示で Copilot を導く"
description: "リポジトリ指示とパス別指示を確認し、ドキュメント規約を追加して、絞り込みコードに適用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

生成 AI を使う際はコンテキストが重要です。特定の方法でタスクを実行したい場合、その指針を Copilot が利用できるようにします。[指示ファイル][instruction-files]では、作成するコードの内容だけでなく、その構成方法も説明できます。絞り込み機能を実装したので、Copilot が参照した指示を確認し、ドキュメント規約を追加してコードに適用しましょう。

このレッスンでは、次の操作を行います。

- リポジトリ指示とパス別指示がエージェントに適用される方法を確認します。
- コーディング規約を守るために指示ファイルを更新します。
- 指示ファイルがコードに与える影響を確認します。

## シナリオ

Tailspin Toys には開発手法に関するガイドラインがあります。

- コメントではコードの言い換えではなく、意図や自明でない判断を説明します。
- `db/` と `src/lib/` のエクスポート関数には、目的、パラメーター、戻り値を説明する TSDoc/JSDoc を記載します。該当する場合は注入可能な `db` 引数も含めます。
- 再利用可能な Astro コンポーネントでは `Props` の契約を文書化し、関連コードが変わったときはコメントも更新します。
- 既存の書式と lint の指針を維持します。

指示ファイルを使い、Copilot がこれらの慣行に沿ってタスクを実行するための情報を提供します。

## 指示ファイル

カスタム指示で Copilot にコンテキストや希望を伝えると、コーディングスタイルや要件に合った提案を得やすくなります。規約、ライブラリ、コメントの書き方などを指定できます。リポジトリ全体にも、特定のファイル種別にも指示を設定できます。

指示ファイルには次の2種類があります。

- `.github/copilot-instructions.md`: リポジトリのすべてのリクエストで Copilot に渡される単一ファイルです。多くのリクエストで役立つプロジェクト全体の情報を記載します。
- `.github/instructions/*.instructions.md`: 特定の言語、ファイル種別、タスクに関するガイドラインを記載します。

> [!NOTE]
> ほかの指示形式やサポート状況は、環境によって異なります。形式を利用する前に[カスタム指示のサポート状況][custom-instructions-support]を確認してください。

## このプロジェクトのカスタム指示ファイルを確認する

スタータープロジェクトには、すでに指示ファイルが含まれています。変更する前に内容を確認しましょう。

1. Codespace に戻ります。
2. Codespaces エディターで (ターミナルではなく) `.github/copilot-instructions.md` を開きます。
3. プロジェクトの概要とコーディングガイドを確認します。この指示はリポジトリでの Copilot とのすべてのやりとりに適用されます。
4. `.github/instructions` フォルダーを開き、Astro、Drizzle データレイヤー、テストなどの指示を確認します。
5. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドが、適用対象ファイルを決める glob です。
6. `.github/instructions/drizzle.instructions.md` を開き、ほかの指示ファイルや既存プロジェクトファイルへのリンクを確認します。大きな指示を再利用できる小さなファイルに分割できます。

## チームのガイドラインに合わせて指示を更新する

既存の指示にはまだ不足があります。コアの `copilot-instructions.md` に、生成する TypeScript のドキュメント記述を追加しましょう。

1. `.github/copilot-instructions.md` の **Code formatting guidance** セクション (35行目付近) を探します。
2. 最後の箇条書きに次を追加します。

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

ファイルは自動的に保存されます。

## 更新した指示を使う

Copilot CLI は会話開始時にリポジトリの指示を読み込みます。更新した指示を適用するには、絞り込みの会話を終了して再開します。機能のコンテキストは維持されます。

1. 絞り込みの会話が開いている場合は `/exit` で終了します。Copilot CLI は会話を自動保存します。
2. リポジトリルートの `game-filters-cli` ブランチから、保存した会話を再開します。

   ```bash
   copilot --resume
   ```

   選択画面が表示されたら絞り込みの会話を選び、`game-filters-cli` ブランチがチェックアウトされていることを確認します。
3. Copilot に更新した指示を適用するよう依頼します。

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. `/diff` を入力し、変更された TypeScript ファイルを確認します。新しい TSDoc コメントが追加され、コードを正確に説明していることを確認します。

## まとめと次のステップ

Copilot CLI が指示ファイルからコンテキストを取得する方法を確認し、新しい規約を機能に適用しました。次は、再利用可能な `quality-checks` スキルを[カスタマイズして実行し][next-lesson]、lint とテストを一貫して実行します。

## リソース

- [Copilot CLI にカスタム指示を追加する][instruction-files]
- [カスタム指示のサポート状況][custom-instructions-support]
- [効果的なカスタム指示を作成するためのベストプラクティス][instructions-best-practices]
- [Awesome Copilot — 指示ファイルなどのリソース集][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
