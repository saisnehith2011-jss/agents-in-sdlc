---
title: "演習 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: カスタム指示][previous-lesson] |
|:--|

技術的負債に悩む組織は少なくありません。未解決のセキュリティ問題、更新が必要なレガシ コード、実装する時間がなくバックログに残った機能リクエストなどがあります。GitHub Copilot の cloud agent は、コードの更新や機能追加などのタスクを自律的に実行します。作業が終わると、人間の開発者がレビューできるドラフト PR を作成します。時間のかかるタスクを任せることで、開発プロセスを加速し、より重要な作業に集中できます。

Copilot cloud agent を使って、次の内容を学習します。

- コード生成用の環境をカスタマイズする方法。
- 操作を安全に実施する方法。
- 明確に範囲を定めた issue の重要性。
- issue を Copilot に割り当てる方法。

## シナリオ

Tailspin Toys には対処したい技術的負債があります。最初のサイトを作成した委託先が、ドキュメントを適切に整備していませんでした。実際に確認すると、ドキュメントはまったくありません。最初のステップとして、アプリケーションのエクスポートされた関数に TSDoc ドキュメント コメントを追加します。

また、デザイン チームはゲームを見つけやすくしたいと考えています。各ゲームの詳細ページに、同じカテゴリに属する関連ゲームを表示し、ユーザーが続けて閲覧できるようにします。まだ完成度の高い実装は必要ありませんが、UX の受け入れテストに使えるものを求めています。この作業は現在ブロッカーですが、優先度がより高い issue もあります。

このようなタスクは優先順位が下がりやすいため、Copilot cloud agent に任せるのに適しています。Copilot cloud agent は非同期に作業するので、開発者は別のタスクに集中し、後から戻って作業をレビューできます。

## GitHub Copilot cloud agent について

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) は、人間の開発者と同様にバックグラウンドでタスクを実行できます。たとえば、[GitHub issue を Copilot に割り当てる][assign-issue]方法があります。割り当てると、Copilot は進行状況を追跡するドラフト プルリクエストを作成し、環境をセットアップしてタスクに取り組みます。作業中または完了後に Copilot のセッションを確認できます。提案された解決策のレビュー準備ができると、プルリクエストで通知されます。

## 範囲を明確に定めた指示の重要性

GitHub Copilot に魔法はありません。考える作業を省略できるわけではありません。一見簡単な操作でも、詳しく調べると複雑さが明らかになります。[Copilot cloud agent に依頼するタスクの範囲][cloud-agent-best-practices]を慎重に決めてください。AI ペア プログラマーとして扱い、段階的に作業し、学び、試し、必要に応じて調整します。生成 AI が加わっても、ソフトウェア開発の基本は変わりません。

## このリポジトリのカスタム指示

前の演習では、カスタム指示と Copilot の作業への影響を確認しました。カスタム指示の演習をすでに完了している場合は、`.github/copilot-instructions.md` が機能することを確認済みです。まだの場合は、このタイミングで内容を確認しましょう。Copilot cloud agent にタスクを割り当てる前に、このリポジトリに含まれる指示ファイルを読み取り専用で確認して、後で効果を見分けられるようにします。

GitHub Web UI でリポジトリの次のファイルを開きます。Codespace が起動済みの場合は、そちらで開いてもかまいません。

- `.github/copilot-instructions.md` — 特に TypeScript 規則と TSDoc ドキュメント コメントに関する **Code standards** セクションを確認します。
- `.github/instructions/unit-tests.instructions.md` — `**/*.test.ts` ファイルに指示を適用する `applyTo` フロントマターを確認します。

次のセクションで **Code lacks documentation** issue を cloud agent に割り当てたら、生成される PR に TSDoc ドキュメント コメント、TypeScript 規則、コメント ヘッダーがあるか確認します。これらの指示ファイルの効果については、後の演習で改めて確認します。

## Copilot cloud agent の開発環境を設定する

誰が作業する場合でも、コードを作成するには通常、特定の環境とセットアップが必要です。依存関係やツールが正常に使えるよう、スクリプトを実行する場合もあります。同様に、Copilot にタスクを割り当てるときも環境を準備します。Copilot はソフトウェア エンジニアのように作業します。

cloud agent は作業環境として [GitHub Actions][github-actions] を使います。`.github/workflows/copilot-setup-steps.yml` ファイルに設定する[専用のセットアップ ワークフロー][setup-workflow]を作成すると、作業を始める前に実行するステップをカスタマイズできます。これにより、必要な開発ツールや依存関係を利用できます。このラボのために、すでにセットアップが構成されています。Node.js、プロジェクトの依存関係、エンドツーエンド テスト用のブラウザー バイナリ、単一 Astro アプリ用に移行とシードを済ませた SQLite データベースを利用できます。

```yaml
name: "Copilot Setup Steps"

# リポジトリの "Actions" タブからセットアップ手順をテストできます
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # *各ステップ* に必要な最小限のアクセス許可を設定します。Copilot の操作には専用のトークンが使われます。
    permissions:
      # 依存関係のインストールなど、セットアップの一部としてリポジトリをクローンする場合は `contents: read` 権限が必要です。セットアップでクローンしない場合は、ステップの完了後に Copilot が自動的にクローンします。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # フロントエンド / アプリのセットアップ - Node.js (アプリ全体は Astro + Drizzle/libSQL)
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

      # ローカルの SQLite データベースを移行・シードし、ビルドとテスト用のデータを用意します。
      - name: Set up the database
        run: npm run db:setup
```

一般的な GitHub ワークフローに似ていますが、次の点を確認してください。

- `copilot-setup-steps` という 1 つのジョブがあります。このジョブは、Copilot がプルリクエストで作業を始める前に GitHub Actions で実行されます。
- `workflow_dispatch` トリガーが設定されています。リポジトリの **Actions** タブから手動でワークフローを実行できます。Copilot の実行を待たずに、正常に動くかテストする場合に便利です。

## ドキュメントを追加する

ドキュメントの重要性は広く認識されていますが、多くのプロジェクトでは情報が古いか、ドキュメントが不足しています。この種の技術的負債は対処されないままになることがあり、生産性を下げ、コードベースの保守や新しい開発者の参加を難しくします。Copilot はドキュメントの作成を得意とするため、Copilot cloud agent に依頼するのに適したタスクです。バックグラウンドで必要なドキュメントを生成します。後の演習で作業をレビューします。

1. 新しいブラウザー タブで github.com のリポジトリに移動します。
2. **Issues** タブを選択します。
3. **新しい issue** を選択してダイアログを開きます。
4. **空白の issue** を選択します。
5. **タイトル**に `Code lacks documentation` と入力します。
6. **説明**に次の内容を入力します。

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

7. **作成**を選択して issue を作成します。
8. 右側にある **Copilot に割り当てる**を選択して、割り当てダイアログを開きます。

  ![issue への Copilot の割り当て](../../../_images/shared-assign-copilot.png)

9. **割り当て**を選択します。
10. **Pull Requests** タブを選択します。
11. 新しく作成されたプルリクエスト (PR) を開きます。タイトルは `[WIP]: Code lacks documentation` のようなものです。一覧に新しい PR が表示されない場合は、少し待ってからブラウザーを更新します。
12. 数分後、Copilot が todo リストを作成したことを確認できます。

> [!NOTE]
> Copilot が PR に todo リストを表示するまで、数分かかる場合があります。前述のワークフローを実行して環境を準備し、プロジェクトを分析して、タスクに取り組む方法を決めるためです。

13. リストと、Copilot が実行するタスクを確認します。
14. プルリクエストのタイムラインを下にスクロールし、Copilot が issue の作業を始めたことを示す更新を確認します。
15. **セッションを表示**ボタンを選択します。

  ![Copilot セッションの表示](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 更新された表示を確認するため、ウィンドウを更新する必要がある場合があります。

16. ライブ セッションをスクロールして、Copilot が問題を解決する様子を確認します。コードを調べて状態を理解し、適切な計画を考えるために一時停止し、コードを作成します。

この作業には数分かかります。Copilot cloud agent の主な目的は、非同期にタスクを実行して、ほかの作業に集中できるようにすることです。この利点を活かすため、cloud agent にもう 1 つのタスクを割り当ててから、アプリに機能を追加する作業を始めます。

## ゲーム詳細ページに関連ゲームのセクションを追加する

GitHub Copilot cloud agent の利点の 1 つは、作業を分けられることです。デザイン チーム向けに関連ゲームのセクションを追加するのに時間がかからない場合でも、その時間をほかの作業に使えます。Copilot cloud agent に依頼しましょう。

1. github.com のリポジトリに戻ります。
2. **Issues** タブを選択します。
3. **新しい issue** を選択してダイアログを開きます。
4. 空白のテンプレートを使うため、**空白の issue** を選択します。
5. **タイトル**に `Show related games on the game details page` と入力します。
6. **説明**に次の内容を入力します。

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
    ```

7. **作成**を選択して issue を作成します。
8. 右側にある **Copilot に割り当てる**を選択して、割り当てダイアログを開きます。

  ![issue への Copilot の割り当て](../../../_images/shared-assign-copilot.png)

9. **割り当て**を選択します。

まもなく、Copilot が作業を始めたことを示す 👀 が issue の最初のコメントに表示されます。

![issue の作業を開始したことを eyes 絵文字で示す Copilot](../../../_images/ex4-issue-eyes-emoji.png)

Copilot は 2 つ目の依頼に取り組んでいます。Copilot cloud agent はソフトウェア エンジニアと同じように作業するため、常に監視する必要はありません。完了後にレビューできます。次は、カスタムエージェントの作成と使用を確認します。

## まとめと次のステップ

[GitHub Copilot cloud agent][copilot-agents]について学びました。cloud agent に issue を割り当て、非同期に作業を任せられます。技術的負債への対処、新機能の作成、別のフレームワークからのコード移行などに Copilot を活用できます。

このレッスンでは、次の内容を学びました。

- コード生成用の環境をカスタマイズする方法。
- 操作を安全に実施する方法。
- 明確に範囲を定めた issue の重要性。
- issue を Copilot に割り当てる方法。

cloud agent がバックグラウンドで作業している間に、カスタムエージェントの作成と使用に進みます。[Copilot cloud agent は MCP サーバーも利用でき][cloud-agent-mcp]、前のモジュールで確認したカスタム指示にも対応しています。

## リソース

- [Copilot cloud agent について][copilot-agents]
- [GitHub issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent のセットアップ ワークフローに関するベスト プラクティス][cloud-agent-best-practices]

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
