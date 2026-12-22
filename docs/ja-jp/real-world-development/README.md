---
title: "実践的な開発"
slug: ja-jp/real-world-development
authors:
  - geektrainer
lastUpdated: 2026-09-16
---

現実的なシナリオ、完成したアプリケーション、共有バックログを使い、ソフトウェア開発ライフサイクル全体で GitHub Copilot を活用します。変更の計画、コードの作成、動作のテスト、pull request のレビュー、エージェントによる作業管理を反復して行います。

## シナリオ

あなたは、開発者向けテーマのボードゲーム・クラウドファンディングを提供する架空の企業 Tailspin Toys に新しく入社した開発者です。チームのバックログは GitHub Issue として登録済みで、すぐに作業を開始できます。アクセシビリティやコーディング規約の改善に加え、フィルターやページネーションなどの機能も含まれています。

## 開発環境を選ぶ

GitHub Copilot は、どこで作業していても利用できます。開発スタイルに合った環境を選んでください。各ワークショップでは個別にセットアップを行い、共通の Tailspin Toys シナリオを使用します。

### [GitHub Copilot CLI][cli]

ターミナルでエージェント型アシスタントを使います。Plan と Autopilot モード、指示、スキル、カスタムエージェント、Playwright MCP、Agent Merge、実用的なスラッシュコマンドを扱います。

### [GitHub Copilot app][app]

デスクトップアプリで複数のエージェントセッションを並行実行し、セッションモードを切り替え、キャンバスを共同編集し、GitHub Issue と pull request を管理します。

### [GitHub Copilot cloud agent][cloud]

GitHub Issue を非同期エージェントに割り当て、作業を案内し、進捗を監視し、作成された pull request をレビューします。

### [Visual Studio Code][vscode]

Visual Studio Code と GitHub Codespaces で GitHub Copilot を使います。エディターを離れずに、Copilot Chat のエージェントモード、MCP サーバー、カスタムエージェントを扱います。

[cli]: cli/
[app]: app/
[cloud]: cloud/
[vscode]: vscode/
