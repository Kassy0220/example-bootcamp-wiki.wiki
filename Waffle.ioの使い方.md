## 概要

[Waffle.io](https://waffle.io/)はタスク管理ツールです。Githubに標準で付いているタスク管理ツール[Github Issues](https://github.com/fjordllc/kowabana/issues)を[カンバン方式](http://ja.wikipedia.org/wiki/%E3%81%8B%E3%82%93%E3%81%B0%E3%82%93_(%E3%82%BD%E3%83%95%E3%83%88%E3%82%A6%E3%82%A7%E3%82%A2%E9%96%8B%E7%99%BA))で表示するツールです。

## ログインする

ログインページから__Get Started Now__をクリックして、__Private Respos__を選んでログインします。ログインにはGithubの認証が使われます。

![how-to-login](https://i.gyazo.com/a46a7db4f5e0ac62a9cbde999460d32c.png)

ログインしたら[Kowabanaプロジェクトのタスク一覧](https://waffle.io/fjordllc/kowabana)にアクセスしましょう。
<br>
※GitHubから届くメールのURLをクリックし、FJORDからの招待を受けたのちにアクセスする

## タスクを作成する

画面右上の__Add Issue__ボタンからタスクを作成できます。

![Add Issue](https://i.gyazo.com/52b8fa3d74402bdce3580035f6892deb.png)

__Title__は簡潔にわかりやすく書きましょう。__Description__には詳細を書きます。バグ報告の場合はバグを直す人がやりやすいようにそのバグを再現させる方法を書いておきましょう。バグの場合は__Select Labels__にbugを設定します。

Waffle.ioでは(GitHub Issue)ではTwitterのような@をつけてのmentionが送れます。基本メールで相手に飛ぶのでスルーされづらいです。誰かに向けてのメッセージの場合mentionを活用しましょう。

## タスクを分類する

Waffle.ioのタスクは下記の４つに分類できます。（Github Issue上ではLabelとして扱われます。）

<dl>
  <dt>Backlog</dt>
  <dd>いつかやる</dd>
  <dt>Ready</dt>
  <dd>次にやる</dd>
  <dt>In Progress</dt>
  <dd>作業中</dd>
  <dt>Done</dt>
  <dd>終わった</dd>
</dl>

![waffleio-category](https://i.gyazo.com/d751493dff90d01c65328232386df1f5.png)

Waffle.ioの画面上で一番左にある__Backlog__に入れられたものが右に移っていくイメージです。みんなが何をやってるのか、どの状態にあるのかがわかりやすいですね。

## IssueとPRをくっつける
Waffleでは普通にPRを送るとIssueとPRが別々で管理されてしまいます。

見た目的にすっきりさせるために、IssueとPRを引っ付けてみましょう。

**※この作業事態は、PR終わったあとでもくっつけることも可能です。**

[waffleでIssueとPRをくっつける](http://docs.komagata.org/5298)
[![https://gyazo.com/913c35d297a94c994f37b5619841895e](https://i.gyazo.com/913c35d297a94c994f37b5619841895e.png)](https://gyazo.com/913c35d297a94c994f37b5619841895e)

## 作業の仕方

Readyの中の一番上のものをやる。担当が既に決まっていたらIssue上で話し合って誰がやるか決める。

Backlogのものはやるかどうか決まってないのでReadyに入っているものだけをやる。ReadyにすべきIssueが見逃されていたら @machida か @komagata に確認する。（やることが決まったら2人のどちらかがReadyに移します）
ユーザーからのメールで発覚したバグについては自分でReadyに移す．  
ReadyにできるIssueがない場合は@machida か @komagataに相談する。

## Issue cardをDoneに移動するタイミング
デザインやシステムに修正や追加が必要な作業の場合、本番環境にプロジェクトがアップされ、動作確認がされてからIssue cardをDoneへ移動する。