## 概要
Develop環境でのDiscord通知をDiscordアプリ上で確認する方法を説明します。

## 設定手順

### 1. ウェブフックURLの取得
Discordのホーム画面で「+」をクリックしてサーバーを追加します。

<img src="https://user-images.githubusercontent.com/65595901/236709657-3d9381e8-41f1-4a0a-b52d-ef8ed8c3d7ff.png" width="320px">

追加したサーバー > テキストチャンネル > チャンネルの編集

<img width="570" alt="1-2" src="https://user-images.githubusercontent.com/65595901/236710478-e033db06-f777-47ed-b525-abca8bdac21f.png">

連携サービス > ウェブフックを作成

<img src="https://user-images.githubusercontent.com/65595901/236710723-fceeee01-aff6-4329-8d1e-b54a4cd1e6a0.png" width="640px">

作成したウェブフックを選択

<img src="https://user-images.githubusercontent.com/65595901/236709789-d6455c79-c68e-48cf-ab74-c99d498035a1.png" width="640px">

「ウェブフックURLをコピー」を選択

<img src="https://user-images.githubusercontent.com/65595901/236710885-9973da15-730e-4515-9757-eb633e5b97f6.png" width="640px">

### 2. app/models/chat_notifier.rbの編集
`app/models/chat_notifier.rb`を以下のように編集します。
```diff
    if Rails.env.production?
      Discord::Notifier.message(message, username: username, url: webhook_url)
    else
+     Discord::Notifier.message(message, username: username, url: '取得したウェブフックURL')
      Rails.logger.info 'Message to Discord.'
    end
```

以上で、追加したサーバーのテキストチャンネル内に通知が送られるようになります。

## 補足
- Discord通知をコード上で確認する場合は、`log/development.log`内で`Message to Discord.`を確認する
- 追加したサーバーの削除
  - サーバーのアイコンを右クリック > サーバー設定 > サーバーを削除