---
title: "演習 1 - カスタム指示 (Cloud agent)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Copilot cloud agent →][next-lesson]

生成 AI を使うときは、コンテキストが重要です。特定の方法でタスクを実行する必要がある場合や、Copilot が背景情報を知る必要がある場合は、コンテキストを参照できるようにします。[指示ファイル][instruction-files]を使うと、Copilot に依頼内容だけでなく、その実行方法も伝えられます。

この演習では、次の内容を学習します。

- リポジトリのカスタム指示とパスに対応した指示ファイルを通じて、プロジェクト固有のコンテキスト、コーディング ガイドライン、ドキュメント標準が Copilot に伝わる方法を確認します。
- `.github/copilot-instructions.md` にリポジトリ全体の標準を追加します。

> [!NOTE]
> VS Code や CLI のハーネスと異なり、この演習では変更前後のプロンプトを比較しません。Copilot cloud agent は GitHub issue で非同期に動作するため、影響をリアルタイムに並べて示すのは困難です。cloud agent が作成したプルリクエストをレビューするときに、このハーネスの後半で指示ファイルの影響を確認します。

## 指示ファイル

### シナリオ

適切に運営される開発会社と同様に、Tailspin Toys には開発プラクティスに関するガイドラインと要件があります。たとえば、次のようなものです。

- データレイヤーには、必ずユニットテストを用意します。
- UI はダークモードにし、現代的な印象にします。
- コードのドキュメントには、TSDoc のドキュメント コメントを追加します。
- 各ファイルの先頭に、ファイルの役割を説明するコメント ブロックを追加します。

指示ファイルを使い、Copilot が適切な情報を参照して、これらのプラクティスに沿ってタスクを実行できるようにします。

### カスタム指示

カスタム指示では、Copilot がコーディング スタイルや要件を理解できるよう、コンテキストや好みを指定します。関連性の高い提案やコード スニペットを得るために役立ちます。好みのコーディング規則やライブラリ、コードに含めたいコメントの種類などを指定できます。リポジトリ全体にも、特定のファイル タイプやタスクにも指示を設定できます。

指示ファイルには、次の 2 種類があります。

- `.github/copilot-instructions.md` は、リポジトリへの **すべての** リクエストで Copilot に送信される単一の指示ファイルです。技術スタック、開発中の内容の概要、ベスト プラクティスなど、Copilot に送信するほとんどのチャットや CLI リクエストに関係するプロジェクト レベルの情報を記載します。
- 特定のタスクやファイル タイプ向けに、`.github/instructions/*.instructions.md` ファイルを作成できます。TypeScript や Astro などの言語、UI コンポーネントの作成やユニットテストの追加などのタスクに関するガイドラインを記載します。

> [!NOTE]
> IDE では、指示ファイルは Copilot Chat のコード生成にのみ使われ、コード補完や次の編集候補には使われません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、リポジトリ レベルのファイルと、`applyTo` フロントマターで対象を指定した `*.instructions.md` ファイルの両方を使います。
>
> Copilot は AGENTS.md や CLAUDE.md など、ほかの標準に基づく指示ファイルも[サポートしています][custom-instructions-support]。

### 指示ファイルを管理するためのベスト プラクティス

指示ファイルの作成方法の詳細は、このワークショップの範囲外です。ただし、サンプル プロジェクトには代表的な方法を示す例が含まれています。基本的には、次の点を意識してください。

- `copilot-instructions.md` には、プロジェクト レベルのガイダンスを記載します。開発中の内容、プロジェクトの構造、全体に適用するコーディング標準などが該当します。
- `*.instructions.md` ファイルは、ユニットテスト、Astro コンポーネント、データレイヤーなどのファイル タイプや、特定のタスクに関する指示に使います。
- 自然な言葉で、明確なガイダンスと例を記載します。

指示ファイルの作成方法は 1 つではありません。AI のほかの活用方法と同様に、試しながらプロジェクトに合った方法を見つけます。

> [!TIP]
> GitHub Copilot を使うすべてのプロジェクトで、十分な指示ファイルを用意することをお勧めします。このプロジェクトの指示を確認すると、[UI 更新][ui-instructions]や [Astro][astro-instructions] など、さまざまなタスク用のファイルがあることに気付くでしょう。
>
> Copilot に指示ファイルを作成してもらうこともできます。各環境で方法は異なります（例: VS Code の **チャットの構成 → エージェントの指示を生成**、Copilot CLI の `/init`）。どのレッスンで使うかは、それぞれの環境に応じて説明します。
>
> テンプレートや出発点を探していますか。[awesome-copilot][awesome-copilot] で、指示ファイル、カスタムエージェント、その他のリソースを確認できます。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトのカスタム指示ファイルを確認する

このリポジトリには、中心となる `copilot-instructions.md` と、さまざまなタスク向けの `*.instructions.md` ファイルがあります。エディターまたは GitHub の Web UI で開き、内容を確認します。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの簡潔な説明と **Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** の下には、**GitHub Actions Workflows** のガイダンスもあります。これらは Copilot とのあらゆるやり取りに適用されます。
3. `.github/instructions` フォルダーを開き、内容を確認します。Astro ファイル、Drizzle データレイヤー、テストなどの指示があります。
4. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドが、適用対象をリポジトリ ルートからの glob (`**/*.test.ts` に一致する TypeScript のテスト ファイルなど) で指定しています。
5. このプロジェクトでのユニットテスト作成に関する指示を確認します。
6. `.github/instructions/drizzle.instructions.md` を開き、末尾までスクロールします。`unit-tests.instructions.md` などの指示ファイルや、プロジェクト内の既存ファイルへのリンクがあります。大きな指示セットを小さな再利用可能ファイルに分け、Copilot が参考にできるファイルを指定できます。ここにあるパスはリポジトリのルートではなく、指示ファイルからの相対パスです。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションではプロジェクトのコーディング標準を説明していますが、コード内のドキュメントはまだ必須ではありません。次の手順で、TSDoc ドキュメント コメントとファイル ヘッダーの規則を追加します。

## リポジトリ全体の標準を追加する

ここで行う編集は、コード内のドキュメントを TSDoc ドキュメント コメントとファイル レベルのコメント ヘッダーで記述するプロジェクト全体の規則を追加することです。後続の演習で issue を割り当てると、cloud agent がこの規則を参照します。

編集する前に、作業用のブランチを作成します。cloud agent は issue の対象ブランチから指示を読み取りますが、編集をきれいにコミットするため、ブランチを作成します。

1. Codespace のターミナルで、次のコマンドを実行してブランチを作成し、切り替えます。

   ```bash
   git checkout -b custom-instructions-cloud
   ```

前の説明のとおり、`.github/copilot-instructions.md` には Copilot に対するプロジェクト レベルの情報を記載します。コードの提案を改善するため、リポジトリのコーディング標準を更新します。

1. `.github/copilot-instructions.md` を開き直します。
2. 27 行目付近にある **Code formatting requirements** セクションを探します。現在のコーディング標準が記載されていますが、コード内のドキュメントに関する規則がありません。そのため、生成されたヘルパーにドキュメント コメントがありませんでした。
3. 既存の標準の直下に、次の Markdown の行を追加します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 前のレッスンで確認したように、リポジトリ全体の指示 (`.github/copilot-instructions.md`) は全体に適用する標準に、`*.instructions.md` は特定の言語、ファイル タイプ、タスクに使います。今回追加したドキュメント コメントの規則など、プロジェクト全体の標準にはリポジトリ レベルのファイルが適しています。

## 指示の変更をコミット、プッシュ、マージする

cloud agent は issue の対象ブランチにある指示ファイルを読み込みます。次の演習で Copilot に issue を割り当てると、Copilot は `main` からブランチを作成します。cloud agent がこの指示を使えるように、変更を `main` にマージしてください。

1. ステージングしてコミットします。

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. ブランチをプッシュします。

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. github.com で `custom-instructions-cloud` から `main` へのプルリクエストを作成し、マージします。次の演習で issue に割り当てた cloud agent は、これらの指示を読み取ります。

> [!TIP]
> このワークショップで `main` に直接作業する場合は、ブランチを省略して `main` に直接コミットしてもかまいません。実際のプロジェクトでの進め方に近づけるため、ここではブランチを作成しています。

## まとめと次のステップ

このプロジェクトの指示ファイルから Copilot がコンテキストを読み取る方法を確認し、リポジトリ全体に適用する標準を追加しました。cloud agent がハーネスの残りで作成するプルリクエストを通じて、その標準の効果を確認します。

次は、最初の issue を Copilot cloud agent に[割り当てます][next-lesson]。

## リソース

- [GitHub Copilot のカスタマイズに使う指示ファイル][instruction-files]
- [カスタム指示を作成するためのベスト プラクティス][instructions-best-practices]
- [Copilot のカスタム指示を改善する 5 つのヒント][copilot-instructions-five-tips]
- [Awesome Copilot — 指示ファイルなどのコレクション][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
