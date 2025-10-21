# GitHubタスク＋日報作成ツール

| 機能                               | 触れるReact要素                           | 技術的ポイント                                                                 |
| -------------------------------- | ------------------------------------ | ----------------------------------------------------------------------- |
| ① GitHubリポジトリ／Issue一覧取得          | useEffect, fetch, 非同期処理, ローディングUI    | REST API 呼び出しの基本。`https://api.github.com/repos/:owner/:repo/issues` でOK |
| ② タスク選択（今日やるもの）                  | useState, props, イベントハンドラ            | チェックボックスやボタンによる状態管理                                                     |
| ③ 今日の予定リスト                       | 状態リフトアップ, 配列操作                       | 「今日やる」タスクだけ抽出して別コンポーネント表示                                               |
| ④ 日報入力欄                          | Controlled component（フォーム）, useState | テキストエリア・フォームバリデーション                                                     |
| ⑤ 日報プレビュー                        | 条件付きレンダリング                           | Markdownで表示するなら `marked` など使ってもよい                                       |
| ⑥ 日報生成・コピー                       | イベント処理, useRef, Clipboard API        | 出力整形とブラウザAPI活用                                                          |
| ⑦ UIルーティング（例：`/issues` `/daily`） | React Router                         | ページ切り替え体験                                                               |
| ⑧ テーマ切替 or 状態共有                  | Context API                          | 全体設定（ダークモードなど）を扱う練習にもなる                                                 |

## 認証
認証はGithubアカウントで行います。  
https://docs.github.com/ja/apps/creating-github-apps/writing-code-for-a-github-app/building-a-login-with-github-button-with-a-github-app

## ①GitHubリポジトリ／Issue一覧取得

ログインユーザーに紐づくIssue一覧を取得します。
https://docs.github.com/en/rest/issues/issues?apiVersion=2022-11-28

>List issues assigned to the authenticated user across all visible repositories including owned repositories, member repositories, and organization repositories. You can use the filter query parameter to fetch issues that are not necessarily assigned to you.

## ② タスク選択（今日やるもの）

①で取得したissueをリスト表示、チェックボックスで選択して今日のタスクを選択する。  
選択したタスクは③に引き継がれる

## ④ 日報入力欄

テキストエリアを表示する。  
②で選択したタスクを以下の形に成形する

```
{yyyy-mm-dd} 本日の作業

{repo.title}
 - [ ] [{issue.number}](issue.url) {issue.title} 
 - [ ] [{issue.number}](issue.url) {issue.title} 

{repo.title}
 - [ ] [{issue.number}](issue.url) {issue.title} 
 - [ ] [{issue.number}](issue.url) {issue.title} 
```

## ⑤ 日報プレビュー

③のテキストエリアの入力をマークアップしてHTMLとして表示する

## ⑥ 日報生成・コピー

クリップボードにコピーするボタンの作成

## ⑦ UIルーティング（例：`/issues` `/daily`）

 - `/issues` 自分の手持ちタスク一覧
 - `/daily` 日報作成画面

## ⑧ テーマ切替 or 状態共有

ダークモード対応
