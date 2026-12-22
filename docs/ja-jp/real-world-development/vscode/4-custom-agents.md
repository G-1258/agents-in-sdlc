---
title: "演習 4 - カスタムエージェント"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## カスタムエージェントとは

GitHub Copilot の[カスタムエージェント][custom-agents-concept]を使うと、開発ワークフローの特定のタスクや領域に特化した AI アシスタントを作成できます。リポジトリの `.github/agents` フォルダーにある Markdown ファイルでエージェントを定義し、特定の作業を効果的に実行するための指示、ベストプラクティス、コーディングパターン、専門知識を Copilot に提供します。チームの知識を再利用可能なエージェントとして形式化できます。たとえば、[WCAG][wcag] 準拠を確認するアクセシビリティエージェント、安全なコーディングを確認するセキュリティエージェント、一貫したテストパターンを維持するテストエージェントを作成できます。

カスタムエージェントはプロジェクトの `.github/agents` フォルダー、またはグローバルな `~/.copilot/agents` に Markdown ファイルで定義します。各ファイルには、少なくとも `name` と `description` を含む YAML frontmatter と、エージェントの動作、専門性、指示を定義する Markdown プロンプトが含まれます。

### カスタムエージェントとエージェントスキルの比較

カスタムエージェントと[エージェントスキル][agent-skills-concept]には共通点があります。どちらも主に Markdown ファイルで定義され、AI に作業方法を伝えます。簡潔に言うと、**カスタムエージェントは作業者、スキルはツール**です。

カスタムエージェントには独自のコンテキストウィンドウがあり、作業の一環としてスキルや他のエージェントを調整できます。このラボのアクセシビリティカスタムエージェントは、アクセシビリティガイドラインに照らしてサイトをレビューおよび更新します。その作業で、pull request ワークフローやテストを実行・管理するスキルを呼び出すこともできます。

> [!NOTE]
> カスタムエージェントの作成方法に唯一の正解はありません。AI の他の使い方と同様に、環境とシナリオに合わせてテストと反復を行ってください。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

## シナリオ

Tailspin Toys は、視覚能力や好みにかかわらず、すべてのユーザーがクラウドファンディングプラットフォームを利用できるよう取り組んでいます。現在のダークテーマは、文字色と背景色のコントラストが不足していて読みにくいという意見が寄せられました。デザインチームは、ユーザーが切り替えられるハイコントラストモードの実装を求めています。

アクセシビリティは重要なため、カスタムエージェントを使って機能をすばやく生成します。この演習では、既存のアクセシビリティカスタムエージェントを確認し、Copilot Chat で使用してハイコントラストモードを実装します。

## アクセシビリティカスタムエージェントを確認する

アクセシビリティ用のカスタムエージェントはすでに用意されています。Codespace に戻り、新しいブランチに切り替えて内容を確認します。演習 3 のフィルター機能 PR とは別に作業します。

```bash
git checkout main
git pull
git checkout -b accessibility-vscode
```

1. `.github/agents/accessibility.md` を開きます。
2. `name` と `description` を含む YAML frontmatter を確認します。

> [!CAUTION]
> カスタムエージェントには `name` と `description` の frontmatter が必要です。

3. 続くセクションで、アクセシブルな Web サイトのコード生成に関する主な役割、ベストプラクティス、HTML・CSS・JavaScript のコード例、よくある落とし穴を確認します。

## Copilot Chat でカスタムエージェントを使う

VS Code では、`.github/agents` に定義されたカスタムエージェントが Copilot Chat ビュー下部のエージェントドロップダウンに表示されます。エージェントを選択すると、その指示とツールに沿ったチャットセッションになります。

> [!TIP]
> **Copilot Chat を開く**
>
> 演習を始める前に Codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選択し、新しい会話を開始します。モードとモデルの選択は演習ごとに異なります。必要な場合は各手順で説明します。

1. Chat ビューのエージェントドロップダウンで **Agent** が選択されていることを確認します。

   ![Chat ビューのエージェント選択画面](../../../_images/shared-chat-mode-selector.png)

2. Chat ビュー下部にあるエージェントドロップダウンを選択します (デフォルトでは **default** が表示されます)。
3. 利用可能なエージェント一覧から **Accessibility agent** を選択します。
4. 次のプロンプトをアクセシビリティエージェントに送信します。

    ```plaintext
    Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
    ```

5. Copilot Chat はコードベースを調査し、変更を提案してプロジェクトファイルに適用します。各編集はファイルパスと差分とともにチャットに表示されます。
6. 変更されたファイルを示す **Files changed** の表示が、エージェントの作業に合わせて更新されます。

> [!NOTE]
> 処理には数分かかる場合があります。Copilot は Astro コンポーネント、CSS、関連テストなど、リポジトリのファイルを実際に変更します。

次の演習で、この作業中のセッションをレビューし、追加の指示を送ります。

## まとめと次のステップ

このレッスンでは、特定のタスクや領域に特化した GitHub Copilot の[カスタムエージェント][custom-agents]を確認しました。チームの専門知識と標準を再利用可能な形式にし、Copilot の作業をガイドできます。

このレッスンでは、次の内容を確認しました。

- カスタムエージェントの定義方法。
- Copilot Chat のエージェントモードでカスタムエージェントを使う方法。

次は、エージェントの作業を[監視してガイドし][next-lesson]、変更内容を確認しながら同じセッションにライトモードの切り替えを追加します。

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
