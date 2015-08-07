## 概要

注意：HuBoardはもう使われていません！Waffle.ioに移行しました。[こちら](https://github.com/fjordllc/interns/wiki/Waffle.io%E3%81%AE%E4%BD%BF%E3%81%84%E6%96%B9)を御覧ください！

[HuBoard](https://huboard.com)はタスク管理ツールです。Githubに標準で付いているタスク管理ツール[Github Issues](https://github.com/fjordllc/kowabana/issues)を[カンバン方式](http://ja.wikipedia.org/wiki/%E3%81%8B%E3%82%93%E3%81%B0%E3%82%93_(%E3%82%BD%E3%83%95%E3%83%88%E3%82%A6%E3%82%A7%E3%82%A2%E9%96%8B%E7%99%BA))で表示するツールです。

![huboard](http://i.gyazo.com/8333d40765ab5b865cef24de70772b9d.png)

## ログインする

[ログインページ](https://huboard.com/login)から__Allow private access__をクリックしてログインします。ログインにはGithubの認証が使われます。

![how-to-login](https://lh6.googleusercontent.com/-chZY8aIN8DI/Uz_Z1pXOShI/AAAAAAAAOSw/e-93V4BkUQU/w987-h869-no/Screen+Shot+2014-04-05+at+19.21.35.png)

ログインしたら[Kowabanaプロジェクトのタスク一覧](https://huboard.com/fjordllc/kowabana)にアクセスしましょう。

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

![huboard-category](https://lh5.googleusercontent.com/-3jy-GZ2nqu8/Uz_iHdg6dEI/AAAAAAAAOTY/hlAeRwt61AQ/w987-h869-no/Screen+Shot+2014-04-05+at+19.55.49-2.png)

HuBoardの画面上で一番左にある__Backlog__に入れられたものが右に移っていくイメージです。みんなが何をやってるのか、どの状態にあるのかがわかりやすいですね。