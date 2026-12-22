---
title: "演習 1 - カスタム指示 (Cloud agent)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Copilot cloud agent →][next-lesson]

生成 AI を使うときはコンテキストが重要です。タスクの進め方や Copilot が知っておくべき背景情報がある場合、その情報を参照できるようにします。[指示ファイル][instruction-files]を使うと、Copilot に実行内容だけでなく実行方法も伝えられます。

この演習では、次の内容を学習します。

- リポジトリのカスタム指示とパスを対象とする指示ファイルで、プロジェクト固有のコンテキスト、コーディングガイドライン、ドキュメント標準が Copilot に伝わる方法を確認します。
- `.github/copilot-instructions.md` にリポジトリ全体の標準を追加します。

> [!NOTE]
> VS Code や CLI のハーネスと異なり、ここでは変更前後のプロンプトを比較しません。Copilot cloud agent は GitHub Issue に対して非同期に動作するため、リアルタイムで並べて示すのが難しいためです。このハーネスの後半で cloud agent が作成した pull request をレビューするとき、指示ファイルの影響を確認できます。

## 指示ファイル

### シナリオ

Tailspin Toys には開発プラクティスに関するガイドラインと要件があります。

- データレイヤーには常に単体テストが必要です。
- UI はダークモードで、現代的なデザインにします。
- TSDoc のドキュメントコメントをコードに追加します。
- 各ファイルの先頭に、ファイルの役割を説明するコメントブロックを追加します。

指示ファイルを使って、これらのプラクティスに沿って Copilot が作業するための情報を提供します。

### カスタム指示

カスタム指示を使うと、コーディングスタイルや要件などのコンテキストを Copilot に渡し、より関連性の高い提案やコード生成を促せます。規約、ライブラリ、コメントのスタイルを指定できます。指示はリポジトリ全体にも、特定のファイルを対象にも設定できます。

指示ファイルには次の2種類があります。

- `.github/copilot-instructions.md` は、リポジトリへの**すべての**依頼で Copilot に送信される単一ファイルです。技術スタック、構築対象の概要、ベストプラクティスなど、ほとんどのチャットや CLI の依頼に関係する情報を記述します。
- `.github/instructions/*.instructions.md` は、特定の言語 (TypeScript や Astro など) や UI コンポーネント、単体テストの作成といったタスク向けの指示を提供します。

> [!NOTE]
> IDE では、指示ファイルは Copilot Chat のコード生成にのみ使用され、コード補完や次の編集候補には使われません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、リポジトリレベルの指示と、`applyTo` frontmatter を持つ `*.instructions.md` ファイルの両方をコード生成に使用します。
>
> Copilot は AGENTS.md や CLAUDE.md など、他の規格の指示ファイルにも対応しています。[カスタム指示のサポート][custom-instructions-support]を参照してください。

### 指示ファイルを管理するためのベストプラクティス

サンプルプロジェクトの指示ファイルを見て、代表的な構成を確認します。

- `copilot-instructions.md` には、構築するもの、プロジェクト構成、全体的なコーディング標準など、プロジェクト全体に関係する情報を記述します。
- `*.instructions.md` には、単体テスト、Astro コンポーネント、データレイヤーなど、ファイル形式やタスクに固有の指示を記述します。
- 自然な言葉で明確に書き、適切なコードと避けるべきコードの例を示します。

指示ファイルの作成方法に決まった正解はありません。プロジェクトで試しながら、適した方法を見つけてください。

> [!TIP]
> GitHub Copilot を使うプロジェクトには、充実した指示ファイル群があると役立ちます。このプロジェクトには [UI 更新用][ui-instructions]や [Astro 用][astro-instructions]などのファイルがあります。
>
> Copilot に指示ファイルを作成してもらうこともできます。環境によって操作は異なります (VS Code の **Configure Chat → Generate Agent Instructions**、Copilot CLI の `/init` など)。このワークショップでは、該当する操作を各環境のレッスンで説明します。
>
> テンプレートや出発点を探す場合は、指示ファイル、カスタムエージェントなどを集めた [awesome-copilot][awesome-copilot] を確認してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトのカスタム指示ファイルを確認する

このリポジトリに含まれる、全体向けの `copilot-instructions.md` と、さまざまなタスク向けの `*.instructions.md` をエディターまたは GitHub Web UI で確認します。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの概要と **Agent notes**、**Code standards**、**Scripts**、**Repository Structure** の各セクションを確認します。**Code standards** 内の **GitHub Actions Workflows** の指針を含め、Copilot とのすべてのやり取りに適用されます。
3. `.github/instructions` フォルダーを確認します。Astro、Drizzle データレイヤー、テストなどの指示があります。
4. `.github/instructions/unit-tests.instructions.md` を開き、先頭の `applyTo` フィールドを確認します。これはリポジトリルートからの glob で、たとえば `**/*.test.ts` に一致する TypeScript テストファイルが対象になります。
5. このプロジェクトの単体テスト作成に関する指示を確認します。
6. `.github/instructions/drizzle.instructions.md` の末尾を確認します。`unit-tests.instructions.md` などの指示ファイルや既存のプロジェクトファイルへのリンクがあります。大きな指示を再利用可能な小さなファイルに分け、生成時に参考例を示せます (パスはリポジトリルートではなく、この指示ファイルからの相対パスです)。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションにはコーディング標準が記載されていますが、コード内ドキュメントの要件はまだありません。次の手順で TSDoc コメントとファイル先頭のコメントヘッダーを追加します。

## リポジトリ全体の標準を追加する

次に行う編集は、コード内の TSDoc コメントとファイルレベルのコメントヘッダーを求めるルールの追加です。後続の演習で Issue を割り当てたとき、cloud agent がこの指示を読み込みます。

編集前に、作業用ブランチを作成します。cloud agent は Issue の対象ブランチから指示を読みますが、ここでは変更を整理してコミットします。

1. Codespace のターミナルで新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions-cloud
   ```

`.github/copilot-instructions.md` にプロジェクト全体の情報とコーディング標準を記述します。

1. `.github/copilot-instructions.md` を開き直します。
2. 27行目前後にある **Code formatting requirements** セクションを探します。コーディング標準はありますが、コード内ドキュメントのルールはまだありません。
3. 既存の標準の直後に、次の Markdown を追加して、ファイルコメントヘッダーと TSDoc コメントを求めます。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 指示ファイルはリポジトリレベルの `.github/copilot-instructions.md` に全体的なガイダンスを、`*.instructions.md` に特定の言語、ファイル形式、タスク向けの指示を記述できます。今回追加したドキュメントコメントのようなプロジェクト全体の標準は、リポジトリレベルのファイルに記述します。

## 指示の更新をコミット、プッシュ、マージする

cloud agent は Issue の対象ブランチから指示ファイルを読み込みます。次の演習で Issue を割り当てると、Copilot は `main` からブランチを作成するため、指示の変更を `main` に反映しておく必要があります。

1. ステージしてコミットします。

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. ブランチをプッシュします。

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. github.com で `custom-instructions-cloud` から `main` への pull request を作成し、マージします。以後、cloud agent はこの指示を読み込みます。

> [!TIP]
> このワークショップでは `main` に直接作業しても構いません。その場合はブランチの作成を省略して、`main` に直接コミットできます。ここでは実際のプロジェクトに近い方法を示しています。

## まとめと次のステップ

このプロジェクトで Copilot が指示ファイルからコンテキストを得る方法を確認し、`.github/copilot-instructions.md` にリポジトリ全体の標準を追加しました。このハーネスの後半で cloud agent が作成する PR に、その標準が反映されます。

次は、[最初の Issue を Copilot cloud agent に割り当てます][next-lesson]。

## リソース

- [GitHub Copilot のカスタマイズ用指示ファイル][instruction-files]
- [カスタム指示作成のベストプラクティス][instructions-best-practices]
- [Copilot 向けのよりよいカスタム指示を作成する5つのヒント][copilot-instructions-five-tips]
- [Awesome Copilot — 指示ファイルなどのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
[awesome-copilot]: https://github.com/github/awesome-copilot
