## 概要

[Waffle.io](https://waffle.io/)はタスク管理ツールです。Githubに標準で付いているタスク管理ツール[Github Issues](https://github.com/fjordllc/kowabana/issues)を[カンバン方式](http://ja.wikipedia.org/wiki/%E3%81%8B%E3%82%93%E3%81%B0%E3%82%93_(%E3%82%BD%E3%83%95%E3%83%88%E3%82%A6%E3%82%A7%E3%82%A2%E9%96%8B%E7%99%BA))で表示するツールです。

![waffleio](http://i.gyazo.com/8333d40765ab5b865cef24de70772b9d.png)

## ログインする

ログインページから__Get Started Now__をクリックして、__Private Respos__を選んでログインします。ログインにはGithubの認証が使われます。

![how-to-login](https://i.gyazo.com/a46a7db4f5e0ac62a9cbde999460d32c.png)

ログインしたら[Kowabanaプロジェクトのタスク一覧](https://waffle.io/fjordllc/kowabana)にアクセスしましょう。

## タスクを作成する

画面右上の__Create new issue__ボタンからタスクを作成できます。

![create-isssue](http://i.gyazo.com/6f0eddb953325d3f101809014f1400a7.png)

タイトルは簡潔にわかりやすく書きましょう。__Compose__には詳細を書きます。バグ報告の場合はバグを直す人がやりやすいようにそのバグを再現させる方法を書いておきましょう。バグの場合は__Labels__にbugを設定します。__Assignee__には担当者を設定します。誰に割り振るかチャット等で話し合って、なるべく誰かしらをアサインしましょう。

HuBoard(GitHub Issue)ではTwitterのような@をつけてのmentionが送れます。基本メールで相手に飛ぶのでスルーされづらいです。誰かに向けてのメッセージの場合mentionを活用しましょう。

## タスクを分類する

HuBoardのタスクは下記の４つに分類できます。（Github Issue上ではLabelとして扱われます。）

<dl>
  <dt>Backlog</dt>
  <dd>いつかやる</dd>
  <dt>Ready</dt>
  <dd>次にやる</dd>
  <dt>Working</dt>
  <dd>作業中</dd>
  <dt>Done</dt>
  <dd>終わった</dd>
</dl>

![waffleio-category](https://i.gyazo.com/fe27c3e08de42b01cd0ecb465baaa822.png)

HuBoardの画面上で一番左にある__Backlog__に入れられたものが右に移っていくイメージです。みんなが何をやってるのか、どの状態にあるのかがわかりやすいですね。