---
title: "演習 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: カスタム指示][previous-lesson] |
|:--|

技術的負債に悩まされていない組織はほとんどありません。未解決のセキュリティ問題、更新が必要なレガシーコード、実装する時間がなくバックログに残る機能リクエストなどがあります。GitHub Copilot cloud agent は、コードの更新や機能追加などのタスクを自律的に実行します。作業が完了すると、人間の開発者がレビューできる draft PR を作成します。これにより、面倒な作業を委任して開発を加速し、開発者はより大きな課題に集中できます。

この演習では、Copilot cloud agent を使って次の内容を確認します。

- コード生成用の環境をカスタマイズします。
- 操作が安全に行われる仕組みを確認します。
- 範囲を明確に定めた Issue の重要性を理解します。
- Issue を Copilot に割り当てます。

## シナリオ

Tailspin Toys には技術的負債があります。最初のサイトを作成した請負業者がドキュメントを十分に整備しておらず、実際にはほとんどありません。まず、アプリケーション内のエクスポート関数すべてに TSDoc コメントを追加します。

さらに、デザインチームはゲームを見つけやすくしたいと考えています。ゲーム詳細ページに、同じカテゴリーの他のタイトルを「関連ゲーム」として表示し、閲覧を続けられるようにします。まずは UX の受け入れテストに使える程度でよく、洗練された実装は必要ありません。この作業はブロッカーですが、現時点では優先度が高い Issue が他にあります。

どちらも優先順位が下がりやすいタスクです。Copilot cloud agent に割り当てれば、非同期で作業を進められます。その間に別の作業を行い、後から Copilot の変更をレビューできます。

## GitHub Copilot cloud agent とは

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) は、人間の開発者のようにバックグラウンドでタスクを実行します。たとえば、[GitHub Issue を Copilot に割り当てる](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)ことができます。割り当てると、Copilot は進捗を記録する draft pull request を作成し、環境をセットアップして作業を始めます。進行中でも完了後でもセッションを確認できます。提案された解決策のレビュー準備ができると、pull request で通知されます。

## 範囲を明確にした指示の重要性

GitHub Copilot に魔法はありません。考える作業を省略できるわけではありません。一見単純な操作でも、詳細を掘り下げると複雑さがあります。[Copilot cloud agent に依頼するタスクの範囲][cloud-agent-best-practices]を慎重に定めてください。AI ペアプログラマーとして扱い、段階的に作業して学び、試し、適応します。生成 AI を追加しても、ソフトウェア開発の基本は変わりません。

## このリポジトリのカスタム指示

前の演習では、カスタム指示と Copilot のガイド方法を確認しました。まだ `.github/copilot-instructions.md` を見ていない場合は、cloud agent に作業を割り当てる前に、読み取り専用でリポジトリに含まれる指示ファイルを確認します。後で変更に現れる影響を把握するためです。

GitHub Web UI または起動済みの Codespace で、次のファイルを開きます。

- `.github/copilot-instructions.md`: **Code standards** を確認し、特に TypeScript の規約と TSDoc コメントに関する要件を確認します。
- `.github/instructions/unit-tests.instructions.md`: `applyTo` frontmatter を確認します。この指示は `**/*.test.ts` を対象とします。

次のセクションで `Code lacks documentation` Issue を cloud agent に割り当てたら、作成された PR に TSDoc コメント、TypeScript 規約、コメントヘッダーが反映されるか確認します。これらは指示ファイルによるものです。後の演習で PR をレビューするときにも確認します。

## Copilot cloud agent の開発環境をセットアップする

コードを書く場合は、開発環境とセットアップスクリプトが必要です。Copilot にタスクを割り当てる場合も同じです。Copilot はソフトウェアエンジニアのように作業します。

Cloud agent は作業環境に [GitHub Actions][github-actions] を使います。作業開始前に実行する専用のセットアップワークフローを `.github/workflows/copilot-setup-steps.yml` に作成して環境をカスタマイズし、必要な開発ツールと依存関係を用意できます。このラボでは学習を円滑に進められるよう事前に設定されています。Node.js、プロジェクト依存関係、E2E テスト用ブラウザーバイナリ、単一 Astro アプリ用のマイグレーションおよび初期データ投入済み SQLite データベースを準備します。

```yaml
name: "Copilot Setup Steps"

# リポジトリの「Actions」タブからセットアップ手順をテストできます
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # 自分の手順に必要な最小限の権限を設定します。Copilot の操作には専用のトークンが使われます。
    permissions:
      # 依存関係のインストールなど、セットアップ手順の中でリポジトリをクローンする場合は `contents: read` 権限が必要です。手順内でクローンしない場合は、完了後に Copilot が自動でクローンします。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # フロントエンド / アプリのセットアップ - Node.js (アプリ全体を Astro + Drizzle/libSQL で構成)
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # ローカル SQLite データベースをマイグレーションして初期データを投入し、ビルドとテストで使えるようにします。
      - name: Set up the database
        run: npm run db:setup
```

他の GitHub ワークフローファイルと同様ですが、重要な点がいくつかあります。

- `copilot-setup-steps` という1つのジョブがあります。このジョブは Copilot が pull request の作業を始める前に GitHub Actions で実行されます。
- `workflow_dispatch` トリガーを使うと、リポジトリの **Actions** タブから手動でワークフローを実行できます。Copilot が実行するまで待たずに、ワークフローの成功を確認できます。

## ドキュメントを追加する

ドキュメントが重要だと誰もが知っていますが、古くなっていたり、まったくなかったりするプロジェクトは少なくありません。この種の技術的負債は放置され、生産性を下げたり、コードベースの保守や新しい開発者の参加を難しくしたりします。Copilot はドキュメント作成を得意とするため、cloud agent に割り当てるのに適したタスクです。Copilot はバックグラウンドで必要なドキュメントを作成します。後の演習で結果をレビューします。

1. 新しいブラウザータブで github.com のリポジトリを開きます。
2. **Issues** タブを選択します。
3. **New issue** を選択して新しい Issue のダイアログを開きます。
4. **Blank issue** を選択します。
5. **Title** に `Code lacks documentation` と入力します。
6. **Description** に次の内容を入力します。

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

7. **Create** を選択して Issue を作成します。
8. 右側で **Assign to Copilot** を選択し、割り当てダイアログを開きます。

  ![Issue に Copilot を割り当てる画面](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。
10. **Pull Requests** タブを選択します。
11. `[WIP]: Code lacks documentation` のようなタイトルの新しい pull request (PR) を開きます。一覧に表示されない場合は、少し待ってブラウザーを更新します。
12. 数分後、Copilot が todo リストを作成します。

> [!NOTE]
> Copilot の todo リストが PR に表示されるまで数分かかる場合があります。Copilot は環境 (前述のワークフローの実行) を作成し、プロジェクトを分析して、最適な進め方を判断しています。

13. todo リストと実行予定のタスクを確認します。
14. pull request のタイムラインを下にスクロールし、Copilot が Issue の作業を開始したことを示す更新を探します。
15. **View session** ボタンを選択します。

  ![Copilot セッションビュー](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 更新された状態を表示するために、画面の再読み込みが必要な場合があります。

16. ライブセッションをスクロールして、Copilot がどのように問題を解決しているか確認します。コードの調査、状態の把握、計画を考えるための一時停止、コードの作成などを確認できます。

処理には数分かかります。Copilot cloud agent の主な目的は、タスクを非同期で実行して別の作業に集中できるようにすることです。別のタスクも cloud agent に割り当て、その間にアプリの機能を作成しましょう。

## ゲーム詳細ページに関連ゲームを追加する

GitHub Copilot cloud agent の利点の1つは、作業を分担できることです。デザインチーム向けの関連ゲーム機能が短時間で終わる場合でも、その時間を別の作業に使えます。Copilot cloud agent に割り当てましょう。

1. github.com のリポジトリに戻ります。
2. **Issues** タブを選択します。
3. **New issue** を選択して新しい Issue のダイアログを開きます。
4. **Blank issue** を選択します。
5. **Title** に `Show related games on the game details page` と入力します。
6. **Description** に次の内容を入力します。

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
    ```

7. **Create** を選択して Issue を作成します。
8. 右側で **Assign to Copilot** を選択し、割り当てダイアログを開きます。

  ![Issue に Copilot を割り当てる画面](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

最初のコメントに 👀 が表示されると、Copilot が作業中であることを示します。

![目の絵文字で Issue に取り組んでいることを示す Copilot](../../../_images/ex4-issue-eyes-emoji.png)

Copilot は2つ目の依頼に取り組んでいます。Copilot cloud agent はソフトウェアエンジニアに似た形で動作するため、常に監視する必要はなく、完了後にレビューできます。次はカスタムエージェントを作成して使います。

## まとめと次のステップ

このレッスンでは [GitHub Copilot cloud agent][copilot-agents] を確認しました。Issue を Copilot に割り当てると、非同期で作業させることができます。技術的負債の解消、新機能の作成、別のフレームワークへのコード移行などに活用できます。

このレッスンでは、次の内容を確認しました。

- コード生成用の環境をカスタマイズしました。
- 操作を安全に実行する方法を確認しました。
- 範囲を明確に定めた Issue の重要性を学びました。
- Issue を Copilot に割り当てました。

cloud agent がバックグラウンドで作業している間に、カスタムエージェントを作成して使います。[Copilot cloud agent は MCP サーバーも使用でき][cloud-agent-mcp]、前のモジュールで扱ったカスタム指示も利用できます。

## リソース

- [Copilot cloud agent について][copilot-agents]
- [GitHub Issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent のセットアップワークフローのベストプラクティス][cloud-agent-best-practices]

| [次のレッスン: カスタムエージェント →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
