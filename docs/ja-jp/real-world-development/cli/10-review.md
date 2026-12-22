---
title: "レッスン 10 - 振り返りと次のステップ"
description: "Copilot CLI のワークフロー、2つの pull request、再利用可能なカスタマイズ、追加リソースを振り返ります。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

Tailspin Toys の一連の作業で GitHub Copilot CLI を使いました。次の内容を実践しました。

- Codespace を準備して Copilot CLI をインストールし、プロジェクトを調べて、用意されたフィルター機能の Issue を確認しました。
- 星評価を追加し、転送されたブラウザーで結果をレビューして、最初の pull request (PR) を手動でマージしました。
- フィルター機能の Issue から始め、Plan モードで方針を決め、Autopilot モードで構築し、Interactive モードでレビューしました。
- カスタム指示でエージェントをガイドし、既存の `quality-checks` スキルをカスタマイズして、単体テスト、lint、型チェックを実行しました。
- Playwright Model Context Protocol (MCP) サーバーを追加し、実際のブラウザーでフィルター機能を確認しました。
- 品質保証 (QA) カスタムエージェントを作成して選択し、要件、カバレッジ、スキルの結果、ブラウザーでの証拠を評価しました。
- フィルター機能全体をレビューし、フィルター機能の PR に Agent Merge を許可しました。
- コンテキスト、モデル、共有、任意の cloud agent 委任に関するスラッシュコマンドを確認しました。

## 作成したもの

ワークショップには、更新済みの `main` からそれぞれ別ブランチで作成する2つの PR があります。

1. **星評価:** 既存の `starRating` と未評価であることを明示する表示をゲームカードに追加します。
2. **フィルターと品質ワークフロー:** フィルター機能を実装し、指示を更新して機能に適用し、`quality-checks` のレポートをカスタマイズして、QA プロファイルと関連テストを追加します。

フィルターの計画から PR の作成までは、同じ会話とブランチを使いました。ワークショップを簡潔にするため、これらの作業は1つの PR にまとめています。

## さまざまな検証方法

自動テスト、自分でのブラウザー確認、MCP を使った Copilot によるブラウザー操作でコードを検証しました。`quality-checks` スキルは、新しい形式で単体テスト、lint、型チェックの結果を報告しました。QA は、PR の前に要件とテストカバレッジのレビューをこれらの結果とまとめました。

追加するテストは、実際の不足を補うものにします。新しいテストが不要という QA の結果が正しい場合もあります。マージを許可する前にコードと根拠をレビューし、変更後は影響を受ける根拠を更新してください。

## ベストプラクティス

Copilot に渡すコンテキストとツールが、生成結果を左右します。このワークショップでは、指示を更新し、スキルをカスタマイズし、QA プロファイルを作成し、MCP サーバーを設定しました。これらのカスタマイズを会話間で再利用し、チームのニーズに合わせて調整してください。指示は標準を定め、スキルは反復可能なタスクを説明し、カスタムエージェントは専門家の役割を定義し、MCP サーバーは外部ツールに接続します。エージェントの要約だけでなく、変更そのものとツールの結果を確認してください。

タスクに合う**モードとモデル**を選びます。構築前の検討には **Plan**、範囲を絞った変更を対話しながら進めるには **Interactive**、十分に範囲を限定したタスクには **Autopilot** を使います。定型的な編集には高速なモデル、複雑な作業には高性能なモデルを選びます。

インフラストラクチャと同じく、コンテキストも重要です。何を、なぜ、どのように構築するかを明確に説明すると、結果が大きく変わります。

## さらに試す

中心的なワークフローは完了しました。次の CLI 機能も試してみましょう。

- `/review` でコードレビューエージェントに変更を分析してもらいます。
- `/rubber-duck` で問題を説明し、別の視点から意見を得ます。
- `/fleet` で独立したサブタスクを並列に調整します。
- `/worktree` で別タスクを分離します。
- `/delegate` で Copilot cloud agent にタスクを委任します。

## 次のステップ

ツールの活用方法を上達させるには、使い続けるのが一番です。本番コード、個人のコード、長年温めていた小さなアプリなどで試してください。チームと知見を共有し、互いに学びましょう。ドキュメントも引き続き確認してください。

ターミナルから Tailspin Toys を拡張する場合は、任意の [Foundry Backer Concierge シリーズ][foundry]に進んでください。他の環境と比較するには、[VS Code ワークショップ][vscode]、[GitHub Copilot app ワークショップ][app]、または [Copilot cloud agent ワークショップ][cloud]を確認してください。

## リソース

- [GitHub Copilot CLI について][about-cli]
- [Copilot CLI コマンドリファレンス][cli-reference]
- [Copilot CLI をカスタマイズする][customize-cli]
- [Copilot CLI で pull request を管理する][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
