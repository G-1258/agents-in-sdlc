---
title: "演習 2 - Copilot Agent Mode で機能を追加する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

小さなアプリの更新でも、通常は複数ファイルの変更やテストの実行が必要です。開発者は関連ファイルを探して変更し、テストを実行し、問題をデバッグし、漏れていたファイルを見つけて再び変更します。作業は続きます。

このような場面で役立つのが Copilot Agent Mode です。

Copilot Agent Mode は、IDE 内でより自律的に作業します。開発者と同じように既存のプロジェクト構成を調査し、必要な変更を行い、テストなどのタスクを実行し、見つかった問題を自動で修正します。Agent Mode でサイトに機能を追加する方法を確認しましょう。

> [!NOTE]
> 名前は似ていますが、エージェントモードと cloud agent は異なる用途向けです。エージェントモードは IDE 内で実行され、素早いフィードバックと対話を可能にします。Cloud agent はチームメンバーのように非同期で動作し、Issue と pull request を介してやり取りします。

この演習では、次の内容を学習します。

- Copilot Agent Mode でプロジェクトを調査し、関連ファイルを見つけ、複数の変更を調整します。
- UI とデータレイヤーにまたがる新機能を実装します。
- コードベースにマージする前に、Copilot Agent Mode が生成した変更とテストをレビューします。

## シナリオ

ゲーム一覧が増えてきたので、カテゴリーとパブリッシャーで絞り込めるようにします。前の演習でパブリッシャーヘルパーを追加しました。今回は Copilot Agent Mode で残りのデータレイヤー、UI、テストを仕上げます。

## Tailspin Toys の Web サイトを実行する

変更を加える前に、Tailspin Toys の現在の機能を確認します。

この Web サイトは、開発者向けテーマのボードゲーム・クラウドファンディングサービスです。ゲームの一覧と詳細を表示します。サイトは単一の Astro アプリで、ビルド時にページを静的 HTML としてレンダリングします。ページの frontmatter から Drizzle ORM 経由でローカル SQLite データベースを直接クエリし、独立したバックエンド API やクライアント側 UI フレームワークはありません。再利用可能なデータアクセスヘルパーは `src/lib/` にあり、インタラクティブな動作には標準 DOM API を使う小さな Astro `<script>` を使用します。

### Web サイトを起動する

`npm run dev` タスクで単一の Astro 開発サーバーを起動できます。GitHub Codespace で次の手順を実行します。

1. Codespace に戻ります。前の演習から `main` にいるはずです。
2. Codespace 内で <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押し、新しいターミナルを開きます。
3. フィルター機能用のブランチを作成して切り替えます。

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 次のコマンドで Web サイトを起動します。

   ```bash
   npm run dev
   ```

   Astro 開発サーバーの準備ができると、次のような URL が表示されます。

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> `http://localhost:4321` のブラウザーを開くダイアログが表示された場合は、**x** を選択して閉じます。

5. <kbd>Command</kbd> (Mac) または <kbd>Ctrl</kbd> (Windows/Linux) を押しながら、ターミナルに表示された Astro サーバーのアドレス `http://localhost:4321` を選択して Web サイトを開きます。

> [!NOTE]
> Codespace のターミナルから localhost の URL を選択すると、自動的に `https://<your-codespace-name>-4321.app.github.dev/` に転送されます。これは Codespace 上の Web サーバーを公開するプライベートトンネルです。

### Web サイトを確認する

Web サイトが起動したら、機能を確認します。

- **ホームページ**: タイトル、画像、説明を含むボードゲームの一覧を表示します。
- **ゲーム詳細ページ**: ゲームを選択すると、タイトル、説明、パブリッシャー、カテゴリーなどの情報を表示します。

## Copilot でバックログを確認する

> [!TIP]
> **Copilot Chat を開く**
>
> 演習を始める前に Codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選択し、新しい会話を開始します。モードとモデルの選択は演習ごとに異なります。必要な場合は各手順で説明します。

Web サイトの初期実装は機能していますが、機能を追加したいと考えています。まずバックログを確認します。テンプレートからプロジェクトを作成したとき、Issue のバックログも自動的に用意されました。GitHub Copilot に表示を依頼します。

1. Chat ビューのエージェントドロップダウンから **Agent** を選択します。Agent は複数ファイルにまたがって自律的に計画・実装し、ターミナルコマンドやツールを実行します。

   ![Chat ビューのエージェント選択画面](../../../_images/shared-chat-mode-selector.png)

2. 利用可能なモデル一覧から **Claude Sonnet 4.5** を選択します。

> [!CAUTION]
> このワークショップの作成者は特定のモデルを推奨していません。ワークショップ作成時に Claude Sonnet 4.5 を使ったため、提案を比較的一貫させる目的で手順に記載しています。ただし、LLM は確率的に動作するため、提案が異なることがあります。これは正常です。

> [!NOTE]
> LLM の確率的な性質により、Copilot が異なる MCP コマンドを使うことがありますが、タスクを完了できるはずです。

3. 次のプロンプトでバックログを確認します。

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. **Continue** を選択して、Issue 一覧を取得するコマンドを実行します。
5. 生成された Issue 一覧を確認します。

Copilot がユーザーに最も役立つと判断した項目を優先順位付けしています。

## 指示ファイルを確認する

コード生成を始める前に、作業のコンテキストを Copilot に伝える指示ファイルを確認します。この Web サイトの機能追加の方法を説明する [UI 指示ファイル](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md)を使います。

1. Codespace で `.github/instructions/ui.instructions.md` を開きます。
2. 機能追加に関するガイダンスを確認します。アーキテクチャの概要、コンポーネント設計、テスト容易性、アクセシビリティに関する原則、Astro・Tailwind CSS・Drizzle などのファイル形式別指示へのリンクがあります。

> [!TIP]
> 指示ファイルから他の指示ファイルやプロジェクトファイルを参照できます。パスは指示ファイルからの相対パスです。これにより指示を再利用でき、大きな内容を小さく分けて例やテンプレートを示せます。

## フィルター機能を実装する

フィルター機能を完成させるには、少なくとも次の変更が必要です。

- データレイヤー (`src/lib/`) の残りのフィルター処理を追加または調整します。
- フィルター動作のテストを追加または更新します。
- ゲーム一覧ページにフィルター UI を追加します。

コードベースにマージする前に、テストを実行して成功させる必要があります。Copilot Agent Mode に依頼しましょう。

1. Copilot との現在の会話を続けるか、**New Chat** を選択して新しい会話を始めます。
2. **Add Context**、**Instructions**、**ui** の順に選択し、UI 指示ファイルを追加します。

   ![UI 指示ファイルを選択する例](../../../_images/ex3-select-instructions-file.png)

3. Chat ビューのエージェントドロップダウンで **Agent** が選択されていることを確認します。

   ![Chat ビューのエージェント選択画面](../../../_images/shared-chat-mode-selector.png)

4. モデルに **Claude Sonnet 4.5** が選択されていることを確認します。
5. バックログの関連 Issue に基づいて機能を実装するよう、次のプロンプトを送信します。

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Copilot がプロジェクトを調査し、機能に関連するファイル、データレイヤーのヘルパー、UI、テストを探してから変更とテストを行います。

   ![Copilot がプロジェクトファイルを調査する画面](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot は調査、変更、テストなど複数の作業を行います。タスクとコードベースの複雑さによっては数分かかる場合があります。作業中にコードエディターに **Keep** と **Undo** が表示されることがあります。完了後、すべての変更を保持または取り消す選択肢が表示されるため、作業中に選択する必要はありません。

7. Copilot から求められたら **Continue** を選択し、テストを実行します。

   ![Copilot Chat でテスト実行の確認を求めるダイアログ](../../../_images/ex3-agent-mode-run-tests.png)

8. 作業中に一時停止したり、一部のテストが失敗したりする場合があります。Copilot はコード生成とテストを繰り返し、エラーがないと判断するまで進めます。

   ![Copilot Agent Mode の完了した Chat セッション](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 生成されたコードに問題がないか確認します。

> [!CAUTION]
> Copilot やその他の AI ツールが生成したコードをレビューすることは、常に重要です。

10. Web サイトを表示しているブラウザーに戻り、新しい機能を確認します。
11. 動作とコードの確認が終わったら、Copilot Chat ウィンドウで **Keep** を選択します。

## まとめと次のステップ

GitHub Copilot Agent Mode を使って Tailspin Toys に機能を追加しました。この演習では、次の方法を確認しました。

- UI とデータレイヤーにまたがる新機能を実装します。
- プロジェクトを調査し、関連ファイルを見つけ、複数の変更を調整します。
- コードベースにマージする前に、生成された変更とテストをレビューします。

次は [Playwright MCP サーバーで機能をテストし][next-lesson]、pull request を開きます。

### 発展演習 – ページネーションを実装する

ゲーム一覧が増えると、ページネーションが必要になります。この演習で学んだことを使い、Copilot にページネーションを依頼してください。既存の指示ファイルを使うこと、ページサイズをユーザーが選べるか固定するか、希望する実装に必要なガイダンスをプロンプトに含めることを検討します。Copilot に変更を依頼したりコンテキストを加えたりしながら反復することもあります。これが Copilot を使う通常のワークフローです。

## リソース

- [Copilot の ask、edit、agent モード: 機能と使い分け][choose-mode]
- [VS Code のエージェントモード][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
