# Alius-Terra Task Board セットアップ / 運用メモ

このリポジトリは、Alius-Terra 開発用の共同タスク工程表です。

## 現在の構成

- Webアプリ: `index.html`
- 設定: `app-config.js`（表示・メンバー・作業ブランチ）、`firebase-config.js`（既存のAliusTerra接続先）
- 公開: GitHub Pages
- ログイン: Firebase Authentication（Google）
- データ保存: Firebase Realtime Database
- Database Path: `aliusTerraBoard`
- 共有データ: `tasks / history / milestones / debugIssues / agendaItems`
- 担当者: `きむち / しぶ / いつ / いちご`

GoogleアカウントでFirebase Authenticationにログインできたユーザーは、タスクボードを利用できます。
タスク上の「担当者」はGoogleアカウントとは別で、ボード内の固定メンバー名から選択します。

---

## 1. Firebase Authentication

Firebase Consoleで次を設定します。

1. Alius-Terra用Firebaseプロジェクトを開く
2. `Authentication`
3. `Sign-in method`
4. `Google`
5. `Enable` をON
6. `Save`

GitHub Pages公開後は、Authenticationの `Settings` → `Authorized domains` にGitHub Pagesのドメインを追加します。

例:

```text
GitHub Pages URL
https://example.github.io/AliusTerra-TaskBoard/

Authorized domainsへ追加
example.github.io
```

URL全体ではなく、ドメイン部分だけを登録します。

---

## 2. Realtime Database Rules

Authentication動作確認後、Realtime Database → `Rules` を次のように設定します。

```json
{
  "rules": {
    "aliusTerraBoard": {
      ".read": "auth != null",
      ".write": "auth != null"
    }
  }
}
```

これにより、未ログインユーザーは `aliusTerraBoard` の読み書きができません。

---

## 3. GitHub Pages

GitHub上で:

1. `AliusTerra-TaskBoard` リポジトリを開く
2. `Settings`
3. `Pages`
4. `Build and deployment`
5. Source: `Deploy from a branch`
6. Branch: `main`
7. Folder: `/(root)`
8. `Save`

公開後に表示されるURLをメンバーへ共有します。

---

## 4. 初回動作確認

1. GitHub Pages URLをChromeで開く
2. `Googleでログイン` を押す
3. Googleアカウントを選択する
4. 必要なら「あなたは誰ですか？」でボード上の担当者名を選ぶ
5. 既存タスクが表示されることを確認
6. 新しいタスクを1件追加
7. 「デバッグシート」タブで問題を追加し、問題名の右クリックから概要を保存
8. Firebase Console → Realtime Database → Data で反映を確認
9. 別ブラウザまたは別端末でも同じURLを開き、リアルタイム同期を確認

---

## 5. HTMLを変更したときの運用

1. VS Codeで `index.html` を編集
2. GitHub DesktopでDiff確認
3. Unityとは無関係なので、タスクボード用リポジトリだけをCommit
4. `Push origin`
5. GitHub Pagesへ自動反映
6. 公開URLで動作確認

Firebase上のタスク追加・進捗変更・履歴追加はGitの変更にはなりません。
GitHubはWebアプリ本体を管理し、Firebaseは共同編集データを管理します。

---

## 6. 役割の整理

```text
VS Code
  └─ index.htmlを編集
       ↓
GitHub Desktop
  └─ Commit / Push
       ↓
GitHub Repository
  └─ Webアプリのソースコード
       ↓
GitHub Pages
  └─ みんながアクセスするURL
       ↓
Firebase Authentication
  └─ Googleログイン
       ↓
Realtime Database Rules
  └─ ログイン済みか判定
       ↓
Realtime Database
  └─ tasks / history / milestones / debugIssues / agendaItems などを保存
```
GitHub Pages deployment enabled.

## 作業履歴とアジェンダシート

作業履歴は上端の境界を上下にドラッグして高さを調整できます。エリア全体の最大高さは画面の3分の1です。三角ボタンで内容を開閉できます。高さと開閉状態は端末で記憶し、閉じた状態で履歴を追加すると自動で展開します。

タスクエリアも同じ操作で高さ調整・開閉できます。タスクの「作業ブランチ」はAliusTerraリポジトリで確認した `main` 以外の候補から選び、優先度は低・中・高で管理できます。従来の履歴の「Unity」「イラスト」などは保存済みの値として保持します。

「アジェンダシート」では議題・要望、対応状況、対応者、起票日、完了日を共有できます。「デバッグシート」にも対応者があります。行を右クリックすると概要を編集できます。議題は `agendaItems` に保存し、選択したタブは端末で記憶します。

ヘッダーには「アリウステラ開発管理ツール」と表示します。各ページ下部の「トップに戻る」を押すとページの先頭へ戻ります。右上の太陽・月ボタンでライト／ダークを切り替えます。設定は端末で記憶します。

「担当者で絞り込み」から、しぶ・いちご・きむち・いつの順に選べます。「全員を表示」または同じ担当者をもう一度選ぶと絞り込みを解除します。未完了のタスクには期限の翌月同日（同日がない場合は翌月末）から、タスク名の左に警告アイコンが付きます。

## 7. Discord管理ログ

作業履歴の右端の「未登録」ボタンを押すと、Discord管理ログへの投稿を登録します。
内容を編集すると「未登録」に戻り、再度ボタンを押した時だけ更新内容を投稿します。手動履歴の通常の保存・編集・削除では自動投稿しません。

「タスク管理」タブの「タスク完了時のDiscord通知」は全員共通です。初期値はオンです。オフでも完了時に作業履歴を作り、「未登録」から個別に投稿できます。オンに戻しても、オフの間に作った履歴をまとめて投稿しません。登録済みの通知は取り消しません。

不具合・議題の解決時には設定にかかわらず自動通知します。再完了でも同じ履歴は重複作成しません。

青の「未登録」は投稿を登録できる状態、緑の「登録済み」は受付済みまたは送信済みです。ボタンにカーソルを重ねると、送信待ち／Discordへ投稿済みを確認できます。約1分を目安に反映します。送信結果が不明な場合は「要確認」と表示し、自動再投稿しません。旧ページの登録状態は引き継ぎ、既存の送信台帳と照合します。
投稿先はチャンネル専用Webhookで設定します。新規設置時はWorker側でも通知の有効化が必要です。
初回接続、動作確認、停止方法は [discord/README.md](discord/README.md) を参照してください。
