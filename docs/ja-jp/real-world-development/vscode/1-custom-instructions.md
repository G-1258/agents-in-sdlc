---
title: "演習 1 - カスタム指示 (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: エージェントモード →][next-lesson]

生成 AI を使うときはコンテキストが重要です。タスクの進め方や Copilot が知っておくべき背景情報がある場合、その情報を参照できるようにします。コード生成のガイダンスを渡す方法の1つが[指示ファイル][instruction-files]です。

この演習では、次の内容を学習します。

- リポジトリのカスタム指示とパスを対象とする指示ファイルで、プロジェクト固有のコンテキスト、コーディングガイドライン、ドキュメント標準が Copilot に伝わる方法を確認します。
- 現在の指示を使って、フィルター機能用データスライスの最初の部分 (パブリッシャーヘルパー) を作成します。
- `.github/copilot-instructions.md` にリポジトリ全体の標準を追加します。
- 同じプロンプトを再実行し、生成コードに新しい標準が反映されることを確認します。
- 次の演習で更新済みの指示を使えるよう、指示の変更と機能のスライスを `main` にコミットします。

> [!CAUTION]
> 生成コードが設定した標準の一部に従わない場合があります。Copilot の動作は確定的ではありません。この演習では、出力を文字単位で一致させるのではなく、指示を更新した後の傾向を確認します。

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

- `.github/copilot-instructions.md` は、リポジトリへの**すべての**依頼で Copilot に送信される単一ファイルです。多くのチャットや CLI の依頼に関係する技術スタック、構築対象の概要、ベストプラクティスなどを記述します。
- `.github/instructions/*.instructions.md` は、TypeScript や Astro などの言語や、UI コンポーネント、単体テストの作成といった特定のタスク向けの指示を記述できます。

> [!NOTE]
> IDE では、指示ファイルは Copilot Chat のコード生成にのみ使用され、コード補完や次の編集候補には使われません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、リポジトリレベルの指示と `applyTo` frontmatter を持つ `*.instructions.md` ファイルの両方をコード生成に使います。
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

このリポジトリに含まれる全体向けの `copilot-instructions.md` と、各種タスク向けの `*.instructions.md` をエディターまたは GitHub Web UI で確認します。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの概要と **Agent notes**、**Code standards**、**Scripts**、**Repository Structure** の各セクションを確認します。**Code standards** 内にある **GitHub Actions Workflows** の指針も含め、Copilot とのすべてのやり取りに適用されます。
3. `.github/instructions` フォルダーを確認します。Astro、Drizzle データレイヤー、テストなどの指示があります。
4. `.github/instructions/unit-tests.instructions.md` を開き、先頭の `applyTo` フィールドを確認します。これはリポジトリルートからの glob で、たとえば `**/*.test.ts` に一致する TypeScript テストファイルが対象になります。
5. このプロジェクトの単体テスト作成に関する指示を確認します。
6. `.github/instructions/drizzle.instructions.md` の末尾を確認します。`unit-tests.instructions.md` などの指示ファイルや既存プロジェクトファイルへのリンクがあります。大きな指示を再利用可能な小さなファイルに分け、参考例を示せます (パスはリポジトリルートではなく、この指示ファイルからの相対パスです)。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションにはコーディング標準が記載されていますが、コード内ドキュメントの要件はまだありません。次の手順で TSDoc コメントとファイルコメントヘッダーを追加します。

## 変更用ブランチを作成する

ベストプラクティスに従い、変更用のブランチを作成します。

1. 前の演習で使用した Codespace に戻ります。
2. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押して、新しいターミナルを開きます。
3. 次のコマンドでブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions
   ```

## 指示を更新する**前**に Copilot Chat を使う

> [!TIP]
> **Copilot Chat を開く**
>
> 演習を始める前に Codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選択し、新しい会話を開始します。モードとモデルの選択は演習ごとに異なります。必要な場合は各手順で説明します。

カスタム指示の効果を確認するため、まずは現在の指示ファイルを使ってプロンプトを送信します。後で指示を更新し、同じプロンプトを再度送信して違いを確認します。

1. Copilot が必要なコンテキストだけを取得するよう、前の演習のエディタータブを閉じます。
2. ヘルパーを配置するファイルとして `src/lib/publishers.ts` を開きます。
3. Chat ビューのエージェントドロップダウンから **Agent** を選び、ファイルを変更できるようにします。

   ![Chat ビューのエージェント選択画面](../../../_images/shared-chat-mode-selector.png)

4. 次のプロンプトを送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot はプロジェクトを調査し、ヘルパーファイルやテストなどのコードを更新します。
6. 提案されたヘルパーが `db` クライアントを最初の引数として受け取り、型付きのパブリッシャー配列を返す関数であることを確認します。これは `src/lib/*.ts` に適用される `.github/instructions/drizzle.instructions.md` のデータレイヤー規約に由来します。
7. 提案されたコードに TSDoc コメントとファイルレベルのコメントヘッダーが**ない**ことを確認します。

> [!CAUTION]
> Copilot は確率的に動作するため、指示がなくてもドキュメントコメントを追加することがあります。その場合も問題ありません。指示の更新後に一貫性が向上することが、この演習の目的です。

## リポジトリ全体の標準を追加する

`.github/copilot-instructions.md` は Copilot にプロジェクト全体の情報を提供します。コーディング標準を明記し、提案を改善しましょう。

1. `.github/copilot-instructions.md` を開き直します。
2. 27行目前後にある **Code formatting requirements** セクションを探します。コーディング標準はありますが、コード内ドキュメントの規則はまだありません。
3. 既存の標準の直後に、次の Markdown を追加します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 指示ファイルはリポジトリ全体向けの `.github/copilot-instructions.md` と、特定の言語、ファイル形式、タスク向けの `*.instructions.md` に作成できます。今回追加したドキュメントコメントのような全体標準は、リポジトリレベルのファイルに記述します。

## プロンプトを再実行して違いを確認する

1. Copilot Chat に戻り、**New Chat** を選択してコンテキストをクリアします。
2. `src/lib/publishers.ts` を開き、Copilot が対象ファイルを把握できるようにします。
3. 前と**同じプロンプト**を送信します。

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

5. 提案された関数に、次のような TSDoc コメントがあることを確認します。

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

新しいプロジェクト標準に従うよう Copilot をガイドできました。次の演習で、このコードを使って作業を続けます。

## 指示とブランチをコミットしてプッシュする

指示ファイルも他の資産と同様にソース管理します。指示の更新をコミットしてブランチをプッシュしましょう。

1. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押して、新しいターミナルを開きます。
2. 次のコマンドを実行して、指示とヘルパーの変更があることを確認します。

   ```bash
   git status
   ```

3. 指示の変更と Copilot がヘルパー作成のために変更したすべてのファイルをステージしてコミットします。

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # git status に追加の関連ファイル (テストなど) が表示された場合は、それらも追加します。
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. ブランチをリポジトリにプッシュします。

   ```bash
   git push -u origin custom-instructions
   ```

## pull request を作成してマージする

ブランチをプッシュしたら、バックログにあるドキュメント標準の Issue に関連付けて pull request を作成します。GitHub ツールはすでに接続されているので、Copilot に Issue の検索、PR の作成、Issue のクローズ設定を依頼します。

> [!NOTE]
> Copilot が GitHub 上で操作するのは、この演習が初めてです。プロジェクトテンプレートには GitHub のツールがあらかじめ接続されているため、セットアップは不要です。最初に使用するとき、VS Code から GitHub へのサインインを求められる場合があります。後の演習では、この接続の仕組みである Model Context Protocol について学習します。

1. Codespace 内で Copilot Chat を開きます。
2. <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> (Windows/Linux) を押して Copilot Chat ビューを開き、エージェント選択で **Agent** を選びます。
3. 指示ファイルの更新に関連する Issue を検索し、現在のブランチから PR を作成するよう依頼します。PR には指示の更新と、今後のフィルター機能に向けた新しいパブリッシャーヘルパーの基盤の両方を記述します。

   ```
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Copilot が Issue を探して PR を作成します。
5. GitHub 操作の **Allow** を求められたら、コマンドを確認して適切に許可します。
6. PR が作成されたら、次のプロンプトでマージし、ローカルのブランチを `main` に戻すよう依頼します。

   ```
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

7. GitHub 操作やシェルコマンドの **Allow** を求められたら、内容を確認して適切に許可します。

GitHub Copilot の支援で pull request を作成してマージできました。

## まとめと次のステップ

指示ファイルから Copilot がコンテキストを得る方法を確認し、VS Code の Copilot Chat を使って次の作業を行いました。

- 既存の指示が適用された状態でコード生成プロンプトを送り、結果を確認しました。
- `.github/copilot-instructions.md` にリポジトリ全体の標準を追加しました。
- 同じプロンプトを再送信し、指示に沿ったコードが提案されることを確認しました。
- 指示の更新とヘルパーの基盤をコミットし、`main` に反映しました。

次は[エージェントモード][next-lesson]で、コードベースにまたがる機能を追加し、指示を活用します。

## リソース

- [GitHub Copilot のカスタマイズ用指示ファイル][instruction-files]
- [カスタム指示作成のベストプラクティス][instructions-best-practices]
- [Copilot 向けのよりよいカスタム指示を作成する5つのヒント][copilot-instructions-five-tips]
- [GitHub Copilot の個人用カスタム指示][personal-instructions]
- [Awesome Copilot — 指示ファイルなどのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
[awesome-copilot]: https://github.com/github/awesome-copilot
