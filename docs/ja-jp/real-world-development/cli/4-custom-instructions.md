---
title: "レッスン 4 - カスタム指示で Copilot をガイドする"
description: "リポジトリの指示を確認し、ドキュメント標準を追加して、フィルター機能のコードに適用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

生成 AI を使うときはコンテキストが重要です。タスクの進め方に決まりがある場合、そのガイダンスを Copilot が参照できるようにします。[指示ファイル][instruction-files]には、作成するコードだけでなく、コードの構成方法も記載できます。フィルター機能を構築したので、Copilot が使った指示を調べ、ドキュメント標準を追加してコードに反映します。

このレッスンでは、次の内容を学習します。

- リポジトリの指示とパスを対象とする指示ファイルが、エージェントに適用される方法を確認します。
- コーディング標準に従うよう、指示ファイルを更新します。
- 指示ファイルがコードに与える影響を確認します。

## シナリオ

Tailspin Toys には、開発プラクティスに関するガイドラインと要件があります。次の内容が含まれます。

- コメントはコードの繰り返しではなく、意図や自明でない判断を説明します。
- `db/` と `src/lib/` のエクスポート関数には、目的、パラメーター、戻り値を説明する TSDoc/JSDoc を記述します。該当する場合は、注入可能な `db` 引数も説明します。
- 再利用可能な Astro コンポーネントには `Props` の契約を記述し、関連するコードの変更時にコメントも更新します。
- 既存のフォーマットと lint の指針を維持します。

指示ファイルを使って、これらのプラクティスに沿って作業するための情報を Copilot に提供します。

## 指示ファイル

カスタム指示を使うと、コーディングスタイルや要件を Copilot に伝え、より適切な提案やコード生成を促せます。コーディング規約、ライブラリ、コメントのスタイルなどを指定できます。リポジトリ全体、または特定のファイルを対象にした指示を作成できます。

指示ファイルには次の2種類があります。

- `.github/copilot-instructions.md` は、リポジトリへの**すべての**依頼で Copilot に渡される単一の指示ファイルです。多くの依頼に関係するプロジェクト全体の情報を記述します。
- `.github/instructions/*.instructions.md` は、特定の言語、ファイル形式、またはタスクのガイドラインを提供します。

> [!NOTE]
> その他の指示形式とサポート状況は、環境によって異なります。特定の形式に依存する前に、[カスタム指示のサポートに関するリファレンス][custom-instructions-support]を確認してください。

## このプロジェクトのカスタム指示を確認する

スタータープロジェクトに含まれる指示ファイルを確認し、変更前の状態を把握します。

1. Codespace に戻ります。
2. Codespaces エディター (ターミナルではありません) で `.github/copilot-instructions.md` を開きます。
3. プロジェクトの概要とコーディングガイダンスを確認します。この指示は、このリポジトリでの Copilot とのすべてのやり取りに適用されます。
4. `.github/instructions` フォルダーを開き、ファイルを確認します。Astro、Drizzle データレイヤー、テストなどの指示があります。
5. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドは、指示の対象ファイルを指定する glob です。
6. `.github/instructions/drizzle.instructions.md` を開き、他の指示ファイルや既存プロジェクトファイルへのリンクを確認します。大きな指示を再利用できる小さなファイルに分け、参考例を Copilot に示せます。

## チームのガイダンスに合わせて指示を更新する

既存の指示はよい出発点ですが、TypeScript に新しいコードを追加する際の TSDoc コメントが不足しています。`.github/copilot-instructions.md` の「Code formatting guidance」セクションに、次の項目を最後の箇条書きとして追加します。

```markdown
- All new TypeScript should contain TSDocs comments for documentation purposes.
```

ファイルは自動的に保存されます。Copilot CLI は会話の開始時にリポジトリの指示を読み込みます。指示の更新を適用するには、会話を終了し、機能のコンテキストを保ったまま再開します。

1. フィルター機能の会話が開いている場合は、`/exit` で終了します。Copilot CLI は会話を自動保存します。
2. リポジトリのルートで `game-filters-cli` ブランチにいることを確認し、保存した会話を再開します。

   ```bash
   copilot --resume
   ```

   選択肢が表示されたらフィルター機能の会話を選び、`game-filters-cli` ブランチがチェックアウトされていることを確認します。
3. 更新した指示を適用するよう Copilot に依頼します。

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. `/diff` を実行し、変更された TypeScript ファイルを確認します。追加された TSDoc コメントがコードを正確に説明していることを確かめます。

## まとめと次のステップ

Copilot が指示ファイルからコンテキストを得る方法を確認し、新しい標準を機能に適用しました。次は、[再利用可能な quality-checks スキルをカスタマイズして実行し][next-lesson]、lint とテストを一貫して実行します。

## リソース

- [Copilot CLI のカスタム指示を追加する][instruction-files]
- [効果的なカスタム指示を作成するためのベストプラクティス][instructions-best-practices]
- [Awesome Copilot — 指示ファイルなどのリソース集][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
