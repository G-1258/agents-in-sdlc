---
title: "演習 3 - Playwright MCP サーバーで機能をテストする"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: エージェントモード][previous-lesson] · [次のレッスン: カスタムエージェント →][next-lesson]

エージェントモードでフィルター機能を構築しました。pull request を開く前に、ブラウザーで実際に動作することを確認します。自分でアプリを操作する代わりに **Playwright MCP サーバー**を接続し、Copilot に実際のブラウザーを操作させて機能をテストします。その後、ブランチを公開して PR を開きます。

この演習では、次の内容を学習します。

- Model Context Protocol (MCP) と MCP サーバーが Copilot にツールを追加する仕組みを理解します。
- Playwright MCP サーバーをワークスペースに追加します。
- ブラウザー上でフィルター機能を手動テストするよう Copilot に依頼します。
- ブランチを公開してフィルター機能の pull request を開きます。

## Model Context Protocol (MCP) とは

エージェントモードはエディターの外に接続すると、さらに強力になります。Model Context Protocol (MCP) は、Copilot が外部ツールと連携するための標準的な仕組みです。

![エージェントモードの内部動作と、MCP サーバーや VS Code 拡張機能が提供するツールを含むコンテキスト、LLM、ツールとの連携を示す図](../../../_images/ex1-mcp-diagram.png)

[Model Context Protocol (MCP)](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/) を使うと、AI エージェントは外部ツールやサービスと通信できます。MCP を通じて、AI エージェントはリソースを使って最新情報にアクセスし、ツールを使って操作を実行できます。

ツールやリソースへのアクセスは、AI エージェントと外部ツールやサービスをつなぐ MCP サーバーを介して行います。MCP サーバーは、既存の API や NPM パッケージなどのローカルツールとの通信を管理します。サーバーごとに利用できるツールとリソースは異なります。

よく使われる MCP サーバーの例です。

- **[GitHub MCP Server](https://github.com/github/github-mcp-server)**: GitHub リポジトリ管理用の API にアクセスし、リポジトリの作成・更新、Issue や pull request の管理などをエージェントが行えます。
- **[Playwright MCP Server](https://github.com/microsoft/playwright-mcp)**: Playwright によるブラウザー自動化機能を提供します。Web ページの表示、フォーム入力、ボタン選択などの操作をエージェントが行えます。

他にもさまざまなツールやリソースにアクセスできる MCP サーバーがあります。GitHub はエコシステムの発見と貢献を促すため、[MCP レジストリ](https://github.com/mcp)をホストしています。

> [!CAUTION]
> セキュリティの観点から、MCP サーバーは他のプロジェクト依存関係と同様に扱ってください。利用前にソースコードを慎重にレビューし、公開元を確認して、セキュリティへの影響を検討します。信頼できる MCP サーバーのみを使用し、機密リソースや操作へのアクセスを許可する場合は注意してください。

## MCP の設定を確認する

`.vscode/mcp.json` ファイルは、この VS Code ワークスペースで利用できる MCP サーバーを設定します。

1. Codespace で `.vscode/mcp.json` を開きます。
2. すでに `github` サーバーが設定されていることを確認します。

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

この `github` エントリはプロジェクトテンプレートに含まれており、前の演習で Copilot がバックログの Issue を読み取れた理由です。[リモート GitHub MCP サーバー][remote-github-mcp-server]を使います。ローカルにインストールするものはありません。VS Code は HTTP 経由で接続し、初回のツール使用時に GitHub で認証します。

## Playwright MCP サーバーを追加する

2つ目のサーバーを追加します。[Playwright MCP サーバー][playwright-mcp-server]を使うと Copilot がブラウザーを操作でき、機能をテストできます。

1. `.vscode/mcp.json` に `github` と並べて `playwright` エントリを追加します。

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

リモートサーバーの `github` と異なり、`playwright` はローカルサーバーです。VS Code はマシン上で `npx @playwright/mcp@latest` を実行して起動します。`--headless` フラグは、画面を表示せずに Playwright を実行します。デスクトップ画面のない Codespace ではこの指定が必要です。

> [!NOTE]
> Tailspin Toys は E2E テストにも Playwright を使用しているため、ブラウザーは通常インストール済みです。Copilot からブラウザーがないと報告された場合は、`npx playwright install chromium` を実行させて再試行します。

## サーバーを起動して信頼する

VS Code は MCP サーバーを**必要に応じて**起動します。Copilot が初めてサーバーのツールを使うときにサーバーを起動し、信頼するか確認します。

1. `.vscode/mcp.json` の `playwright` エントリの上に表示される **Start** を選択し、サーバーを起動して設定が正しいことを確認します。
2. VS Code からサーバーを信頼するか確認されたら、設定をレビューして信頼し、サーバーを起動します。

手動起動は任意です。省略した場合は、次の手順で Copilot がツールを初めて使うときに VS Code が起動し、信頼確認を表示します。

## フィルター機能をテストする

[Playwright MCP サーバー][playwright-mcp-server]で Copilot が実際のブラウザーを操作できます。エージェントはページを開き、移動し、フィルターを適用して結果を読み取り、確認結果を要約します。会話を離れずに機能を検証できます。

Playwright MCP サーバーはスクリーンショットではなく、ページの[アクセシビリティツリー][playwright-mcp-server]を使います。そのため、エージェントはボタン、リンク、リスト項目など、支援技術が使うのと同じ構造化されたラベル付き要素をもとに操作します。簡単な機能確認を、アクセシビリティの基本確認にも活用できます。

サーバーを接続しアプリを実行した状態で、次のプロンプトを Copilot に送信してフィルター機能を試します。

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Copilot は Playwright MCP サーバー経由でブラウザーを起動し、各手順を実行して結果を報告します。報告を Issue の受け入れ条件に照らし合わせ、問題があれば質問を続けるか、pull request を開く前にコードの修正を依頼します。

> [!NOTE]
> テスト時にはアプリが `http://localhost:4321` で実行されている必要があります。開発サーバーを停止した場合は、プロンプトを送信する前に再起動します。Copilot が初めて Playwright MCP サーバーを使うときにブラウザーのダウンロードが必要な場合があります。ブラウザーがないと報告されたら、`npx playwright install chromium` を実行させて再試行します。

[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp

## ブランチを公開して pull request を作成する

機能が動作することを確認したら、チームがレビューできるよう pull request (PR) を開きます。まず `filtering-vscode` ブランチを公開します。

1. Codespace の **Source Control** パネルを開き、Copilot が行った変更をレビューします。
2. **+** アイコンを選択して変更をステージします。
3. **Sparkle** ボタンを選択してコミットメッセージを生成します。

   ![変更されたファイルを表示する Source Control パネル](../../../_images/ex3-source-control-changes.png)

4. **Publish** を選択してブランチをリポジトリにプッシュします。

## pull request を作成する

GitHub.com や GitHub CLI など、pull request を作成する方法はいくつかあります。ここでは GitHub Copilot に PR を作成してもらいます。関連 Issue を検索し、PR と関連付けられます。

1. Copilot Chat パネルに移動し、**New Chat** を選択して新しいセッションを開始します。
2. GitHub ツールを使えるよう、エージェントドロップダウンで **Agent** が選択されていることを確認します。
3. 次のプロンプトで PR を作成するよう依頼します。

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

4. 情報取得や操作に必要な処理の実行を求められたら、**Continue** を選択します。GitHub ツールの初回使用時は認証が必要な場合があります。画面の案内に従って認証します。
5. Copilot が Issue を検索して適切なものを見つけ、PR を作成したことを確認します。
6. Copilot が生成したリンクから pull request を確認します。ただし、**まだマージしないでください**。

## まとめと次のステップ

この演習では、次の内容を学習しました。

- Model Context Protocol (MCP) と MCP サーバーが Copilot にツールを追加する仕組みを理解しました。
- Playwright MCP サーバーをワークスペースに追加しました。
- 機能を公開する前に、ブラウザーで手動テストしました。
- ブランチを公開し、フィルター機能の pull request を開きました。

MCP サーバーで機能を**テスト**しましたが、Copilot を拡張する方法は MCP だけではありません。次は、アクセシビリティレビューなどに特化したタスクを効率化する[カスタムエージェントを作成します][next-lesson]。

## リソース

- [MCP とは何か、なぜ話題なのか][mcp-blog-post]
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
