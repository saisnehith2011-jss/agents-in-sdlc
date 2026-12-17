---
title: "演習 4 - エージェントを監視して管理する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前のいくつかの演習では、Copilot cloud agent にユーザー エクスペリエンスの改善や機能追加を目的とする 3 つのタスクを依頼しました。cloud agent は非同期かつ自律的に動作しますが、タスクを監視できることも重要です。

cloud agent に割り当てたタスクを管理する方法はいくつかあります。GitHub.com の[agents ページ][agents-page]もその 1 つです。mission control では、オープンなプルリクエスト (PR) があるすべてのエージェント タスクを確認できます。実行された操作を調べたり、進行中のセッションに指示を追加したりできます。

このレッスンでは、次の内容を学習します。

- agents ページから cloud agent のタスクを監視します。
- 進行中のセッションに追加の機能を依頼します。

## シナリオ

ハイコントラスト モードを作成するようエージェントに依頼した後、チームはライトモードも追加するよい機会だと考えました。サイトのスタイル更新と切り替え機能をすでに実装しているため、一緒に追加するのが適切です。ハイコントラストとライトモードの両方を実装するよう、エージェントの作業を調整します。

## Copilot cloud agent のタスクを確認する

Copilot cloud agent に割り当てたすべてのタスクの状態を確認しましょう。

1. [Copilot agents ページ](https://github.com/copilot/agents)に移動します。
2. メイン ペインと左ペインのタスク一覧を確認します。Copilot に割り当てた次のタスクなどが表示されます。
    - コードベースのドキュメントを更新する。
    - ゲーム変更用の API を生成する。
    - Web サイトにハイコントラスト モードを追加する。
3. 実行中のタスクを選択し、Copilot が行った作業を確認します。たとえば、コードのチェックアウト、作業環境の作成、MCP サーバーの設定、タスク完了に必要な各種操作などがあります。

> [!NOTE]
> 表示される手順は、Copilot の作業状況や実施方法によって異なります。

4. 右側に表示されるプルリクエスト (PR) ペインも確認します。ここから PR と変更されたファイルを確認して、作業をさらに監視できます。

## cloud agent の作業に指示を追加する

進行中のタスクを確認したので、ハイコントラスト モードの作業中にライトモードの切り替えも追加するよう Copilot に依頼します。

1. ハイコントラスト モードの追加に関連するセッションを選択します。正確なタイトルは Copilot が付けた名前や作業状況によって異なります。

    ![mission control の Accessibility セッション](../../../_images/ex6-accessibility-session.png)

2. セッションを数分間確認し、セットアップが完了して作業が始まったことを示すメッセージが表示されるまで待ちます。
3. **Copilot の作業中にアクティブなセッションに指示を追加する**ダイアログに、次のプロンプトを入力します。

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![agents ページで開いた cloud agent タスク。作業中のセッションに指示を追加するダイアログが強調されています。](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押してプロンプトを送信します。
5. Copilot がプロンプトを受け取り、作業に反映することを確認します。

## Copilot に作業を続けてもらう

これまでと同様に、Copilot は更新されたタスクに取り組みます。メッセージを送信した時点で実行中のステップが完了すると、新しい依頼が作業に加わります。

今回も数分かかります。作業中に、ここまで学習した内容を振り返りましょう。

## まとめと次のステップ

Copilot cloud agent のタスクを監視し、案内する中心的な場所である Copilot agents ページについて学びました。mission control で、進行中および完了したタスクを追跡し、作業内容を確認し、進行中のタスクの範囲を変更したり追加の指示を出したりできます。

このレッスンでは、次の内容を行いました。

- mission control と agents ページで cloud agent のタスクを監視しました。
- 進行中のセッションに追加の機能を依頼しました。

Copilot がアクセシビリティ機能を実装している間に、Copilot が作成したプルリクエストを[繰り返し改善する][next-lesson]方法を確認します。

## リソース

- [Copilot agents ページ][agents-page]
- [カスタムエージェントについて][custom-agents]

---

| [← 前のレッスン: カスタムエージェント][previous-lesson] | [次のレッスン: Copilot の作業を改善する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
