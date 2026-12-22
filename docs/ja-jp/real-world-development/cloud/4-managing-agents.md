---
title: "演習 4 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前の2つの演習では、ユーザー体験の改善や機能追加を目的とする3つのタスクを Copilot cloud agent に依頼しました。cloud agent は非同期かつ自律的に動作しますが、タスクを監視することも重要です。

cloud agent に割り当てたタスクの管理には、GitHub.com の[エージェントページ][agents-page]など、さまざまなツールを利用できます。このミッションコントロールでは、オープンな pull request (PR) があるすべてのエージェントタスクを確認できます。実行内容を調べたり、進行中のセッションに追加の指示を送ったりできます。

このレッスンでは、次の内容を学習します。

- エージェントページで cloud agent のタスクを監視します。
- 実行中のセッションに追加の機能を依頼してガイドします。

## シナリオ

エージェントにハイコントラストモードを作成させている間に、チームはライトモードも追加したいと考えました。サイトのスタイルと切り替え機能をすでに変更しているため、ライトモードも含めるのが合理的です。エージェントの作業をガイドし、ハイコントラストモードに加えてライトモードも実装させます。

## Copilot cloud agent のタスクを確認する

Copilot cloud agent に割り当てたすべてのタスクの状態を確認します。

1. [Copilot agents ページ](https://github.com/copilot/agents)に移動します。
2. メインペインと左側のペインにあるタスク一覧を確認します。割り当てたタスクとして、コードのドキュメント更新、ゲーム変更用の API 生成、Web サイトへのハイコントラストモード追加などが表示されます。
3. 実行中のタスクを選択して、Copilot が実行した作業を確認します。リポジトリのチェックアウト、作業環境の作成、MCP サーバーのセットアップ、タスク完了に必要な手順などが含まれる場合があります。

> [!NOTE]
> 表示される手順は、Copilot の作業状態や採用した方法によって異なります。

4. 右側に表示される pull request (PR) ペインも確認します。PR と変更ファイルを確認して、さらに監視できます。

## Cloud agent に追加の指示を送る

実行中のタスクを確認したので、エージェントがハイコントラストモードに取り組んでいる間にライトモードも加えるよう依頼します。

1. ハイコントラストモードを追加しているセッションを選択します。タイトルは Copilot が付けた名前と作業状態によって異なります。

    ![ミッションコントロールに表示されたアクセシビリティセッション](../../../_images/ex6-accessibility-session.png)

2. セットアップが完了し、作業が始まるまで数分間セッションを確認します。作業開始後は、以下のようなメッセージが表示されます。
3. **Steer active session while Copilot is working** ダイアログに、次のプロンプトを入力します。

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![cloud agent のタスク画面で、作業中のセッションに指示するダイアログを強調表示](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押してプロンプトを送信します。
5. Copilot がプロンプトを受け取り、作業に追加したことを確認します。

## Copilot の作業を待つ

Copilot は更新されたタスクに取り組みます。メッセージを送信した時点で処理中だった手順が終わると、新しい要望をワークフローに取り入れます。

処理には数分かかります。その間に、ここまでに学んだことを振り返ってもよいでしょう。

## まとめと次のステップ

このレッスンでは、Copilot agents ページを確認しました。ここは GitHub Copilot cloud agent のタスクを監視し、ガイドする中心的な場所です。進行中および完了済みのタスクを追跡し、作業内容をレビューし、処理中のタスクの範囲を変更したり追加情報を渡したりできます。

このレッスンでは、次の内容を学習しました。

- ミッションコントロールとエージェントページで cloud agent のタスクを監視しました。
- 実行中のセッションに追加機能を依頼しました。

Copilot がアクセシビリティ機能を実装している間に、次は[Copilot が作成した pull request を反復改善します][next-lesson]。

## リソース

- [Copilot agents ページ][agents-page]
- [カスタムエージェントについて][custom-agents]

---

| [← 前のレッスン: カスタムエージェント][previous-lesson] | [次のレッスン: Copilot の作業を反復改善する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
