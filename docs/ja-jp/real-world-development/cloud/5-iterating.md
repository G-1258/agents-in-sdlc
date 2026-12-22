---
title: "演習 5: GitHub Copilot の作業を反復改善する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

## 作業をレビューする

このラボでは、ユーザー体験の改善と機能追加を目的に、GitHub Copilot に複数のタスクを依頼してきました。コードへのドキュメント追加、デザインチーム向けの関連ゲーム機能、ハイコントラストとライトモードの切り替えを含むアクセシビリティ機能です。コードの変更を確認し、必要に応じて Copilot にフィードバックを送り、改善を依頼しましょう。

### シナリオ

生成 AI を導入しても、ソフトウェア設計と DevOps の基本は変わりません。生成されたコードをレビューし、通常の DevOps プロセスに従います。チームメンバーによるレビューを有効にする前に、ドキュメント、関連ゲーム機能、アクセシビリティ機能について GitHub Copilot が提案した内容を確認します。

## セキュリティと GitHub Copilot cloud agent

Copilot cloud agent は非同期かつ監視なしでタスクを実行するため、安全性を保つための制約があります。

- Copilot はリポジトリへの読み取りアクセスを持ち、書き込みは作業用ブランチに限られます。
- Cloud agent は GitHub Actions 内で、独立した一時的な環境を作成して実行されます。
- GitHub Actions ワークフローは、人間が承認するまで実行されません。
- [外部リソースへのアクセスはデフォルトで制限][agent-firewall]されており、MCP サーバーも対象です。

## 生成されたドキュメントをレビューする

GitHub Copilot cloud agent が作成した最初の pull request (PR)、コードへのドキュメント追加をレビューします。GitHub.com の標準的な PR 画面を使います。

> [!NOTE]
> PR の画面に GitHub Copilot がファイアウォールでブロックされたという警告が表示されることがあります。Copilot は外部 MCP サーバーへの接続を含め、デフォルトでは外部リソースへのアクセスが制限されているため、これは想定どおりです。必要であれば [Copilot cloud agent のファイアウォールをカスタマイズまたは無効化][agent-firewall]できます。

1. github.com のリポジトリに戻ります。
2. **Pull Requests** を選択して PR の一覧を開きます。
3. **Add missing documentation** などのタイトルが付いた PR を開きます。

> [!NOTE]
> Copilot がまだ作業中の場合、PR には **[WIP]** が付いています。完了まで待ちます。数分かかることがあるので、休憩したり、学習内容を振り返ったりしてください。

4. PR の準備ができたら、**Files changed** タブを選び、変更をレビューします。

    ![Files changed タブ](../../../_images/shared-pr-files-changed.png)

5. 新しく追加された TSDoc コメントやその他のドキュメントを含むコードを確認します。変更の詳細は実行ごとに異なります。

    変更を確認する際は、演習 2 の冒頭で確認したカスタム指示ファイルに由来する TSDoc コメント、TypeScript の規約、コメントヘッダーを探します。

6. 更新内容をレビューし問題がなければ、**Conversation** タブに戻って下にスクロールします。
7. ワークフローの実行承認を待っていることを示す表示を探します。
8. 承認待ちの場合は、**Approve and run workflows** を選択します。

   ![ワークフローを承認して実行](../../../_images/shared-approve-workflows.png)

9. pull request のチェック欄にワークフローが追加されたことを確認します。単一 Astro アプリのプロジェクトチェックが成功するはずです。完了まで数分かかる場合があります。

## GitHub Copilot に変更を依頼する

Copilot との pull request 作業は一方通行ではありません。チームメンバーに依頼するのと同じように、PR のコメントやコードのインラインコメントで Copilot にメンションできます。Copilot はコメントを確認して、新しいセッションを開始し、変更に対応します。結果は確率的に変わるため、依頼内容を厳密には指定できません。たとえば、次のような変更を依頼できます。

- 各コードファイルの先頭に、ファイルの役割を説明するコメントヘッダーを追加します。
- TypeScript と Astro ファイルに TSDoc コメントを追加します。
- Astro アプリの構成を説明する README を作成します。

1. 上記の例などを参考に、コードベースのドキュメントに関する変更を **@copilot** にメンションしてコメントします。
2. **View Session** を選択して Copilot の作業を確認します。Copilot が変更用の新しいセッションを開始したことを確認します。
3. **Back to pull request** を選択すると PR に戻ります。

    ![pull request に戻る](../../../_images/ex7-back-to-pr.png)

4. Copilot の作業が終わると、PR に新しいコミットが表示されます。
5. **Files changed** タブを選択して変更をレビューします。

納得できるまで反復できます。満足したら、PR を draft からレビュー可能な状態に変更し、`main` ブランチにマージします。

![PR をレビュー可能な状態に変更](../../../_images/ex7-ready-for-review.png)

## 関連ゲーム機能をレビューする

ゲーム詳細ページに関連ゲームを表示する Issue に対して Copilot が作成した PR を確認します。

1. GitHub.com のリポジトリに戻ります。
2. **Pull Requests** タブを選択します。
3. **Show related games on the game details page** などのタイトルが付いた PR を選択します。
4. **Files changed** タブを選択して、生成されたコードをレビューします。
5. 更新内容をレビューし問題がなければ、**Conversation** タブに戻って下にスクロールします。
6. ワークフローの実行承認を待っていることを示す表示を探します。
7. 承認待ちの場合は、**Approve and run workflows** を選択します。

   ![ワークフローを承認して実行](../../../_images/shared-approve-workflows.png)

8. pull request のチェック欄にワークフローが追加されたことを確認します。単一 Astro アプリのプロジェクトチェックが成功するはずです。完了まで数分かかる場合があります。
9. **任意:** Codespace でこのブランチに切り替え、関連ゲーム機能を手動で試すこともできます。Codespace に移動し、ターミナルで次のコマンドを実行します。`<branch-name>` は Copilot が作成したブランチ名 (例: **copilot/fix-8**) に置き換えます。

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

Copilot は関連ゲーム機能を作成しました。cloud agent にコメントで追加変更を依頼し、作業を反復できます。たとえば、表示する関連ゲームの数を調整したり、コメントヘッダーや TSDoc コメントを追加したりできます (この Issue はカスタム指示を更新する前に割り当てたことを思い出してください)。前の PR と同様に、**Conversation** タブにコメントを追加すると、Copilot が確認して新しいセッションを開始します。

## アクセシビリティ機能をレビューする

最後に、アクセシビリティ用のカスタムエージェントが実装した機能をレビューします。この PR には、演習 3 で依頼したハイコントラストモードと、演習 4 でミッションコントロールから追加依頼したライトモードの両方が含まれるはずです。

1. GitHub.com のリポジトリに戻ります。
2. **Pull Requests** タブを選択します。
3. **Add high contrast mode to website** などのタイトルが付いた PR を選択します。

> [!NOTE]
> Copilot がまだ作業中の場合、pull request には **[WIP]** が付いています。作業が完了するまで待ちます。数分かかる場合があります。

4. **Files changed** タブを選択し、生成されたコードをレビューします。
5. 実装を確認するときは、特に次の点に注意します。
   - モードを切り替える UI コンポーネント
   - ユーザー設定を保持する local storage の使用
   - ハイコントラストおよびライトモード向けの CSS やスタイルの変更
   - アクセシビリティ属性 (ARIA ラベル、キーボード操作など)
   - モード切り替えを管理する JavaScript/TypeScript コード

6. 更新内容をレビューし問題がなければ、**Conversation** タブに戻って下にスクロールします。
7. ワークフローの実行承認を待っていることを示す表示を探します。
8. 承認待ちの場合は、**Approve and run workflows** を選択します。

   ![ワークフローを承認して実行](../../../_images/shared-approve-workflows.png)

9. pull request のチェック欄にワークフローが追加されたことを確認します。単一 Astro アプリのプロジェクトチェックが成功するはずです。完了まで数分かかる場合があります。
10. **任意:** Codespace でこのブランチに切り替えてアクセシビリティ機能を手動で試すこともできます。Codespace に移動してターミナルを開き、`<branch-name>` を Copilot が作成したブランチ名に置き換えて、次のコマンドを実行します。

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

    次にアプリケーションを起動し、ブラウザーでハイコントラストとライトモードの切り替えが期待どおりに動作し、ページを再読み込みしても設定が保持されることを確認します。

アクセシビリティカスタムエージェントが、アクセシビリティのベストプラクティスに沿って Copilot の実装をガイドしたことを確認してください。アクセシビリティに関する懸念や改善点があれば、前の PR と同様にコメントで **@copilot** に変更を依頼できます。

## 任意の演習 — 委任を続ける

cloud agent は、実際のバックログ項目を任せて別の作業に移れる場合に役立ちます。練習として、リポジトリに Issue をいくつか追加して Copilot に割り当てます。たとえば、次のようなタスクがあります。

- ゲーム詳細ページに支援者の関心フォームを作成します。
- ゲーム一覧ページにページネーションを実装します。
- データアクセスヘルパーに入力検証とエラー処理を追加します。

## まとめ

Cloud agent ハーネスを完了しました。これらのレッスンで、次の内容を実践しました。

- **このリポジトリに含まれるカスタム指示ファイルを確認**し、cloud agent の出力への影響を後で確認できるようにしました。
- **Issue を Copilot cloud agent に割り当て**、環境の準備、計画、非同期実行の様子を確認しました。
- アクセシビリティ用の**カスタムエージェントを作成して使用**し、ハイコントラストとライトモードの切り替えを追加しました。
- Copilot agents ページをミッションコントロールとして使用し、アクセシビリティセッションの途中で監視・ガイドしました。
- cloud agent の pull request をレビューして反復改善し、**@copilot** に変更を依頼してワークフローを承認しました。

## 振り返りと次のステップ

Cloud agent ハーネスを完了しました。さらに学習したい場合は、次のハーネスで今回の内容を発展させられます。

- 🖥️ **[VS Code ハーネス](../../vscode/)** — IDE で Copilot Chat のエージェントモードと MCP 統合を確認します。
- 💻 **[CLI ハーネス](../../cli/)** — Plan と Autopilot モード、エージェントスキル、カスタム QA エージェント、Playwright MCP、Agent Merge、cloud agent への任意の `/delegate` 連携を使い、ターミナルから2つの変更をレビューして公開します。

自分のリポジトリでは、次のアイデアも試してください。

- リファクタリングやテストカバレッジに関する Issue を cloud agent に割り当てます。
- 別の分野向けにカスタムエージェントを作成します。
- 異なる技術スタック向けに `copilot-setup-steps.yml` を設定します。

## リソース

- [GitHub Copilot][github-copilot]
- [Copilot エージェントについて][copilot-agents]
- [GitHub Issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent のセットアップワークフローのベストプラクティス][cloud-agent-best-practices]
- [Copilot cloud agent のファイアウォールを設定する][agent-firewall]

---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/
