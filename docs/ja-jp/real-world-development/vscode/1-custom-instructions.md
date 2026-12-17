---
title: "演習 1 - カスタム指示 (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: エージェント モード →][next-lesson]

生成 AI を使うときは、コンテキストが重要です。特定の方法でタスクを実行する必要がある場合や、Copilot が背景情報を知る必要がある場合は、コンテキストを参照できるようにします。Copilot に特定のコンテキストを伝える方法はいくつかあります。その中心となるのが[指示ファイル][instruction-files]です。指示ファイルを使うと、コード生成のガイダンスを Copilot に伝えられます。

この演習では、次の内容を学習します。

- リポジトリのカスタム指示とパスに対応した指示ファイルを通じて、プロジェクト固有のコンテキスト、コーディング ガイドライン、ドキュメント標準が Copilot に伝わる方法を確認します。
- 現在の指示を使って、フィルター機能の最初のデータ部分（発行元ヘルパー）を生成します。
- `.github/copilot-instructions.md` にリポジトリ全体の標準を追加します。
- 同じプロンプトをもう一度実行し、生成コードが新しい標準に従うことを確認します。
- 次の演習で Copilot が更新されたガイダンスを使えるように、指示の更新とフィルター機能の部分を `main` にコミットします。

> [!CAUTION]
> 生成コードが指定した標準の一部に従わない場合があります。Copilot は確率的に動作します。この演習では、出力の一字一句を一致させるのではなく、指示を更新した後の動作の**傾向**を確認します。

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

- `.github/copilot-instructions.md` は、リポジトリに関する **すべての** リクエストで Copilot に送信される単一の指示ファイルです。技術スタック、開発中の内容の概要、ベスト プラクティスなど、Copilot に送信するほとんどのチャットや CLI リクエストに関係するプロジェクト レベルの情報を記載します。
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

指示ファイルの作成方法は 1 つではありません。AI を使うほかの作業と同様に、試しながらプロジェクトに合った方法を見つけます。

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

リポジトリには、中心となる `copilot-instructions.md` と、さまざまなタスク向けの `*.instructions.md` ファイルがあります。エディターまたは GitHub Web UI で開き、内容を確認します。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの簡潔な説明と **Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** の下には、**GitHub Actions Workflows** のガイダンスもあります。これらは Copilot とのあらゆるやり取りに適用されます。
3. `.github/instructions` フォルダーを開き、内容を確認します。Astro ファイル、Drizzle データレイヤー、テストなどの指示があります。
4. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドが、適用対象をリポジトリ ルートからの glob (`**/*.test.ts` に一致する TypeScript のテスト ファイルなど) で指定しています。
5. このプロジェクトでのユニットテスト作成に関する指示を確認します。
6. `.github/instructions/drizzle.instructions.md` を開き、末尾までスクロールします。`unit-tests.instructions.md` などの指示ファイルや、プロジェクト内の既存ファイルへのリンクがあります。大きな指示セットを小さな再利用可能ファイルに分け、Copilot が参考にできるファイルを指定できます。ここにあるパスはリポジトリのルートではなく、指示ファイルからの相対パスです。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションではプロジェクトのコーディング標準を説明していますが、コード内のドキュメントはまだ必須ではありません。次の手順で、TSDoc ドキュメント コメントとファイル ヘッダーの規則を追加します。

## 変更用ブランチを作成する

ベスト プラクティスに従って、変更用のブランチを作成します。

1. 前の演習で使った Codespace に戻ります。
2. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押して、新しいターミナルを開きます。
3. 次のコマンドを実行してブランチを作成し、切り替えます。

   ```bash
   git checkout -b custom-instructions
   ```

## 指示を更新する**前**に Copilot Chat を使う

> [!TIP]
> **Copilot Chat を開く**
>
> 次の演習を始める前に、Codespace に戻り、Copilot Chat パネルを開き、**新しいチャット**を選択して新しい会話を始めます。モードとモデルの選択は演習ごとに異なります。必要な場合は、各手順で説明します。

カスタム指示の効果を確認するため、まず現在の指示ファイルを使ってプロンプトを送信します。その後、指示を更新して同じプロンプトを再送信し、違いを確認します。

1. 前の演習のエディター タブが開いている場合は閉じます。Copilot が必要なコンテキストだけを取得するようにします。
2. `src/lib/publishers.ts` を開き、ヘルパーの配置場所を Copilot に示します。
3. Chat ビューのエージェント ドロップダウンから **Agent** を選択し、Copilot がファイルを変更できるようにします。

   ![Chat ビューでエージェント ピッカーを表示した画面](../../../_images/shared-chat-mode-selector.png)

4. 次のプロンプトを送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot はプロジェクトを確認してコードを更新します。多くの場合、ヘルパー ファイルとテストの両方が変更されます。
6. 提案されたヘルパーは、型付けされた関数であり、最初の引数に `db` クライアントを受け取り、型付けされた発行元の配列を返します。これは `src/lib/*.ts` に適用される `.github/instructions/drizzle.instructions.md` のデータレイヤー規則に基づいています。
7. 提案されたコードに TSDoc ドキュメント コメントとファイル レベルのコメント ヘッダーが**ない**ことを確認します。

> [!CAUTION]
> Copilot は確率的に動作するため、指示しなくてもドキュメント コメントを追加する可能性があります。その場合でも問題ありません。指示の更新後に一貫性が高まることが、この演習の目的です。

## リポジトリ全体の標準を追加する

前述のとおり、`.github/copilot-instructions.md` にはプロジェクト レベルの情報を記載します。コードの提案を改善するため、リポジトリのコーディング標準を更新します。

1. `.github/copilot-instructions.md` を開き直します。
2. 27 行目付近にある **Code formatting requirements** セクションを探します。現在のコーディング標準が記載されていますが、コード内のドキュメントに関する規則がありません。そのため、生成されたヘルパーにドキュメント コメントがありませんでした。
3. 既存の標準の直下に、次の Markdown の行を追加します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 前のレッスンで確認したように、リポジトリ全体の指示 (`.github/copilot-instructions.md`) は全体に適用するガイダンスに、`*.instructions.md` は特定の言語、ファイル タイプ、タスクに使います。今回追加したドキュメント コメントの規則など、プロジェクト全体の標準にはリポジトリ レベルのファイルが適しています。

## プロンプトを再送信して変更を確認する

1. Copilot Chat に戻り、**新しいチャット**を選択して会話を新しくします。
2. `src/lib/publishers.ts` を再び開き、Copilot が適切なファイルに注目するようにします。
3. 先ほどと**同じプロンプト**を送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. 提案されたファイルの先頭に、次のようなコメント ブロックが追加されていることを確認します。

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. 提案された関数に、次のような TSDoc コメントが追加されていることを確認します。

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

新しいプロジェクト標準に従うよう Copilot をガイドし、次の演習で利用する実際のコードに適用しました。

## 指示をコミットしてブランチをプッシュする

指示ファイルもリポジトリのほかのファイルと同様、ソース管理で管理します。変更をコミットしてブランチをリポジトリにプッシュしましょう。

1. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押して、新しいターミナルを開きます。
2. ターミナルで次のコマンドを実行し、指示とヘルパーの変更が存在することを確認します。

   ```bash
   git status
   ```

3. ターミナルで、指示の更新とヘルパーの基盤に関して Copilot が変更したすべてのファイルをステージングしてコミットします。

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # git status に追加の変更 (テストなど) が表示された場合は、それらのファイルも追加します。
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. ターミナルでブランチをリポジトリにプッシュします。

   ```bash
   git push -u origin custom-instructions
   ```

## プルリクエストを作成してマージする

ブランチをプッシュしたら、バックログにあるドキュメント標準の issue に関連付けたプルリクエストを作成します。手動で作成することもできますが、接続済みの GitHub ツールを Copilot に使わせて、issue を探し、issue をクローズする PR を作成してからマージすることもできます。

> [!NOTE]
> Copilot に GitHub 上の操作を依頼するのは、今回が初めてです。プロジェクト テンプレートでは GitHub ツールがすでにワークスペースに接続されているため、セットアップは不要です。Copilot が初めてツールを使うときに、VS Code から GitHub へのサインインを求められる場合があります。表示される手順に従って許可してください。この接続 (Model Context Protocol) の仕組みは、後の演習で説明します。

1. Codespace 内で Copilot Chat を開きます。
2. <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> (Windows/Linux) を押して Copilot Chat ビューを開き、エージェント ピッカーで **Agent** が選択されていることを確認します。
3. 指示ファイルの更新に関連する issue を探し、指示の変更と今後のフィルター機能のために追加した発行元ヘルパーの基盤を説明する、現在のブランチからの PR を作成するよう Copilot に依頼します。

   ```
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Copilot が issue を探して PR を作成します。
5. Copilot に GitHub 操作の実行を許可するよう求められた場合は、コマンドを確認して、適切な場合に **Allow** を選択します。
6. PR が作成されたら、次のプロンプトでマージし、ローカル ブランチを `main` に戻すよう Copilot に依頼します。

   ```
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

7. Copilot に GitHub 操作やシェル コマンドの実行を許可するよう求められた場合は、コマンドを確認して、適切な場合に **Allow** を選択します。

GitHub Copilot のサポートを受けて、プルリクエストを作成し、マージできました。

## まとめと次のステップ

このプロジェクトの指示ファイルから Copilot がコンテキストを読み取る方法を確認し、VS Code の Copilot Chat を使って次の作業を行いました。

- **既存の**指示を使ってコード生成プロンプトを送り、Copilot が生成する内容を確認しました。
- `.github/copilot-instructions.md` にリポジトリ全体の標準を追加しました。
- 同じプロンプトを再送信し、提案されたコードが新しい標準に従うことを確認しました。
- 次の演習で利用できるように、指示の更新とヘルパーの基盤を `main` にコミットしました。

次は[エージェント モード][next-lesson]で指示を活用し、Copilot にコードベース全体にまたがる新機能を追加してもらいます。

## リソース

- [GitHub Copilot のカスタマイズに使う指示ファイル][instruction-files]
- [カスタム指示を作成するためのベスト プラクティス][instructions-best-practices]
- [Copilot のカスタム指示を改善する 5 つのヒント][copilot-instructions-five-tips]
- [GitHub Copilot の個人用カスタム指示][personal-instructions]
- [Awesome Copilot — 指示ファイルなどのコレクション][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
