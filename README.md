# research-room-ui

[Research Room](https://github.com/SEIJITKD/research-room)（private）をスマホから見て、コメントするための画面です。GitHub Pages で配信する静的ページ1枚で、ビルド工程はありません。

- **このリポジトリに研究データは含まれません。** ページを開いたあと、ブラウザが GitHub API を通じて private リポジトリを読み書きします。
- 外部ライブラリは Markdown の描画用の `marked` と、サニタイズ用の `DOMPurify` だけです（jsDelivr から、改ざん検知用のハッシュ付きで読み込む）。

## 画面

| タブ | 内容 |
|---|---|
| 会話 | テーマ、状態、要約（digest）を先頭に表示し、その下に Slack のような会話のタイムラインを表示。「💬 議論を見る」で要約を隠し、全ラウンドの発言と進行中のラウンドをリアルタイム（約6秒ごと）に表示。発言への返信（返信ボタンか長押し）、メモ・方針の送信、「今すぐ1ラウンド」「一時停止／再開」 |
| コメント | 方針・メモの送信、有効な方針と取り下げ、未処理／反映済みのコメント（司会の対応つき） |
| 設定 | 接続情報とトークン、接続テスト、全ログの Markdown ダウンロード、theme.md / roles.yaml の閲覧 |

## 初期設定

1. **トークンを作る**: GitHub の Settings → Developer settings → Personal access tokens → **Fine-grained tokens** → Generate new token
   - Repository access: **Only select repositories** → `research-room` だけ
   - Permissions: **Contents: Read and write**、**Actions: Read and write**（Metadata: Read は自動で付く）
2. ページを開き、設定タブに GitHub ユーザー名とトークンを入れて「保存して接続テスト」を押す。
3. iPhone の Safari で共有ボタン →「ホーム画面に追加」すると、アプリのように起動できる。

トークンはその端末のブラウザ（localStorage）にだけ保存されます。個人利用を前提とした簡易な方式です。端末を手放すときは設定タブの「トークンを削除」を押すか、GitHub でトークンを無効化してください。

## デプロイ

Settings → Pages → Build and deployment → Source: **Deploy from a branch**、Branch: **main** / **/(root)**。

## ローカルで試す

```bash
python3 -m http.server 8000   # http://localhost:8000 を開く
```
