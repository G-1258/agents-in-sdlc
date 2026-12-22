---
title: "レッスン 3 - エージェントモード: Plan と Autopilot"
description: "Plan でアプローチを合意し、Autopilot で Issue からフィルター機能を構築し、Interactive モードで結果をレビューします。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

まず、プロジェクトに小さな機能を追加しました。しかし、大きな変更には、より堅牢なプロセスが必要です。GitHub Copilot CLI は組織の既存フローに沿って作業できるため、適切なものを適切な方法で構築できます。このレッスンから複数回にわたり、Issue から新機能を作成し、コードの妥当性と機能の動作を確認して、プロジェクトへのマージを目指す一般的なエージェント主導の開発プロセスに取り組みます。

> [!NOTE]
> 機能のワークフローを続ける間は、同じ会話とブランチを使います。通常はファイルの種類ごとに異なるブランチや PR を使いますが、ここでは中心となる概念に集中できるよう手順を簡略化します。

このレッスンでは、次の内容を学習します。

- GitHub Issue から Copilot の会話を開始します。
- Plan モードで要件を定義します。
- Autopilot モードで新機能を実装します。
- コードをレビューします。
- 転送されたブラウザーで機能を手動検証します。

この機能の作業を続けながら、リポジトリの指示を更新し、既存の `quality-checks` スキルをカスタマイズし、MCP による検証を追加して QA エージェントを作成し、機能の PR を開きます。

## シナリオ

Tailspin Toys のカタログが増え、訪問者がカテゴリーとパブリッシャーでゲームを絞り込める機能が必要になりました。バックログの Issue に機能は記載されていますが、カテゴリーの組み合わせなど、実装前に合意すべき詳細があります。Plan モードで決定事項を整理してから、Autopilot に範囲を限定した実装を依頼します。

## 背景

AI コーディングエージェントを開発フローに導入しても、基本は変わりません。むしろ基本がさらに重要になります。多くの開発者は、次のような流れで作業します。

1. 必要な作業を記述した Issue から始めます。
2. 構築するものの計画を作成します。
3. コードを作成してレビューします。
4. テストを実行してコードを検証します。
5. 新機能を手動で検証します。
6. pull request (PR) を作成します。
7. コードレビューと継続的インテグレーションが成功したら、コードをマージします。

> [!NOTE]
> 正確な手順はチームや Organization によって異なりますが、多くの場合は上記の流れに沿っています。

この標準的な方法に従えば、AI が生成したコードが要件を満たし、手書きのコードと同じ審査プロセスを通るようにできます。

## 会話モード

**会話モード**は、エージェントの自律性を制御します。<kbd>Shift</kbd>+<kbd>Tab</kbd> を押してモードを切り替えます。

- **Interactive**: エージェントが変更を提案し、続行前にユーザーの入力を待つ共同作業モードです。
- **Plan**: エージェントが最初に計画を作成します。プロジェクトファイルを編集する前に計画をレビューできます。
- **Autopilot**: エージェントが自律してコードを作成し、テストを実行し、タスクが完了するまで反復します。

Plan モードで始め、計画をレビューしてから Autopilot で実装します。

## Issue から始める

フィルター機能の作業を始める前に、Codespace に戻り、リポジトリとターミナルを準備します。

1. Codespace に戻ります。停止している場合は、再起動します。
2. 星評価の PR がマージ済みであることを確認します。
3. ターミナルが開いていない場合は、<kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押します。
4. `main` を更新して、フィルター機能用のブランチを作成します。

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

5. Copilot CLI を起動します。

   ```bash
   copilot --yolo
   ```

6. <kbd>Tab</kbd> を2回押して **Issues** タブを開きます。
7. <kbd>A</kbd> を押してすべての Issue を表示します。
8. 矢印キーで **Allow users to filter games by category and publisher** というタイトルの Issue を選択します。
9. <kbd>C</kbd> を押して Issue をプロンプトに追加し、**Session** タブに戻ります。

プロンプトの先頭に `#7` (または同様の番号) が表示されます。`#` を使うと、GitHub の Issue や pull request (PR) をコンテキストに追加できます。

## フィルター機能を計画する

計画を立てると、Copilot に実装を任せる前に機能のアプローチを定義できます。複雑な作業では、まず計画を立てることをお勧めします。Plan モードに切り替え、計画の作成を依頼しましょう。

1. <kbd>Shift</kbd>+<kbd>Tab</kbd> を押して Plan モードに切り替え、プロンプト下のモード表示が **Plan** であることを確認します。
2. 前の手順で追加した Issue の参照の後に、次のプロンプトを入力します。

   ```plaintext
   Create a plan for implementing this feature.
   ```

Copilot はプロジェクトを調査し、最適なアプローチを検討して計画を作成します。

3. フィルターの動作について質問されたら、希望に基づいて回答します。正解は1つではありません。
4. 計画ができたら、<kbd>Control</kbd>+<kbd>E</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>E</kbd> (Windows/Linux) を押して計画を展開します。
5. 計画を確認します。
6. 決定と異なる部分があれば、修正を依頼します。

## Autopilot を承認する

計画を作成してレビューしたら、Autopilot を使って実装します。Autopilot では、Copilot が完了したと判断するまで問題に取り組み続けます。

1. **Accept plan and build on autopilot (recommended)**、またはインストール済みバージョンにある同等の選択肢を選択します。
2. プロンプト下のモード表示が **Autopilot** であることを確認します。
3. Copilot が計画に従い、コードを生成してテストを実行する様子を確認します。

> [!NOTE]
> 承認するとすぐに実装が始まることがあるため、先に計画をレビューしてください。依存関係の不足やポート競合が報告された場合は、チェックが完了したと判断する前にセットアップの問題を解決します。

## 実装をレビューして検証する

生成されたコードは、他のコードと同様にマージ前にレビューします。コードを確認し、サイトを実行して問題がないことを確かめます。

1. <kbd>Shift</kbd>+<kbd>Tab</kbd> を押して Interactive モードに切り替えます。モード表示が **Plan** または **Autopilot** ではないことを確認します。
2. `/diff` を実行し、フィルターの実装とテストを確認します。
3. 結果を Issue と計画時に決めた内容に照らし合わせます。
4. コードのレビュー後、<kbd>Esc</kbd> を押して差分表示を閉じます。
5. プロジェクトのチェック結果を確認し、失敗があれば Copilot に解決を依頼します。

## 新機能を試す

コードがよさそうに見えても、実際に動くでしょうか。前回と同様にアプリを起動し、Codespaces の転送ポートからサイトを開きます。

1. 次のプロンプトでアプリの起動を依頼します。

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. Codespaces にポート `4321` が利用可能と表示されたら、**ブラウザーで開く**を選択します。
3. 計画で合意したカテゴリー、パブリッシャー、およびそれらの組み合わせで絞り込みます。
4. リセット時と結果がない場合の動作が、Issue と合意内容に一致することを確認します。
5. Codespace に戻り、起動した開発サーバーの停止を Copilot に依頼します。

## まとめと次のステップ

さまざまな会話モードを使って、機能を構築しレビューしました。このレッスンでは、次の作業を行いました。

- GitHub Issue から Copilot の会話を開始しました。
- Plan モードで要件を定義しました。
- Autopilot モードで新機能を実装しました。
- コードをレビューしました。
- 転送されたブラウザーで機能を手動検証しました。

次は、[カスタム指示を使って][next-lesson]、コードが文書化されたプラクティスに従うようにします。

## リソース

- [GitHub Copilot CLI の Autopilot][autopilot]
- [Copilot CLI コマンドリファレンス][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
