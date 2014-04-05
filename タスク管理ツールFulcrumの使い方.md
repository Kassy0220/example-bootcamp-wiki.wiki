<em>※現在Fulcrumは使われていません。[HuBoard](https://github.com/fjordllc/interns/wiki/HuBoard%E3%81%AE%E4%BD%BF%E3%81%84%E6%96%B9)を使ってください。</em>

## 概要

タスク管理ツールです。  
[PivotalTracker](http://www.pivotaltracker.com/)という有名なタスク管理サービスのオープンソース版クローンです。

* [FJORDのFulcrumの怖話プロジェクト](http://fulcrum.fjord.jp/projects/2)

## ログインできないとき

以下のリンクに行ってみる

* [http://fulcrum.fjord.jp/users/password/new](http://fulcrum.fjord.jp/users/password/new)
* [http://fulcrum.fjord.jp/users/confirmation/new](http://fulcrum.fjord.jp/users/confirmation/new)


## Story(タスク)を開始する

* 右にある「Start」のボタンをクリックすることで、ストーリー（タスク）を開始できます。
* Storyタイトルの横に書かれた名前とアイコンが、そのストーリーの担当が誰になっているかを表してます。
* Owned by(後に説明が記載されています)は、Storyがstartするまでは仮に当てられているだけです。自分でやりたいタスクがあったら担当者を自分に変えてstartしてかまいません。

![ful1](https://lh5.googleusercontent.com/-FidVhZxZUf4/UJyPjgGmwBI/AAAAAAAAAIc/G_dFUApdQqs/s800/%25E5%2585%25A8%25E7%2594%25BB%25E9%259D%25A2%25E3%2582%25AD%25E3%2583%25A3%25E3%2583%2597%25E3%2583%2581%25E3%2583%25A3%252020121109%2520140705.jpg)

* Startボタンを押して開始されたStoryは、ボタンがFinishに変わります。

![ful3](https://lh6.googleusercontent.com/-RD_rp-aTeH0/UJyQKmSPEDI/AAAAAAAAAIs/FunS2DArA3w/s800/%25E5%2585%25A8%25E7%2594%25BB%25E9%259D%25A2%25E3%2582%25AD%25E3%2583%25A3%25E3%2583%2597%25E3%2583%2581%25E3%2583%25A3%252020121109%2520140947.jpg)

* またStory名の左にある「＞」マークをクリックすると、そのストーリーの詳細を開く事ができます。

![ful6](https://lh5.googleusercontent.com/--81flQIsNFM/UJyP4dFzqMI/AAAAAAAAAIk/KKLCQq5FCUc/s800/%25E5%2585%25A8%25E7%2594%25BB%25E9%259D%25A2%25E3%2582%25AD%25E3%2583%25A3%25E3%2583%2597%25E3%2583%2581%25E3%2583%25A3%252020121109%2520140805.jpg)

* EstimateはStoryの優先度です。数値が大きいほど優先度が高いです。
* Story Typeは作業の種類を表してます。
* StateはStoryの進行状況を表します。
* Requested byはそのStoryの依頼者（登録者）です。
* Owned byはStoryを引き受ける担当の人物を表します。

## Story Typeについて

* feature … 新機能
* chore … 雑用
* bug … バグ
* release … リリース

の四種があります。
基本的にユーザーに価値を与えないものにはfeatureは適用しません。ユーザーに価値を与えないものにはEstimateのポイントはつきません。例えば、XXXについて考える、XXXの見積りを出す、XXXXのスケジュールを確認する、などはchoreとします。
bugは、提供できている機能のはずなのに、提供できていない、ということで、こちらもユーザーに価値を与えないどころか、ユーザーとの約束が守られていないという非常事態のため、Estimateのポイントはつきません。優先度は高くなります。
releaseについては、大きい機能をリリースするときの目印として使います。例えば、初めてiPhoneアプリをリリースする、などに使います。

## Storyの完了報告

※ 常に何かしらのストーリーがスタートされている状態を維持してください。もし、やるべきストーリーが見つからない場合は、チャットで聞いてください。

* Storyに登録された作業が終了したら、ストーリー名右にあるFinishボタンを押してください。

![ful4](https://lh6.googleusercontent.com/-RD_rp-aTeH0/UJyQKmSPEDI/AAAAAAAAAIs/FunS2DArA3w/s800/%25E5%2585%25A8%25E7%2594%25BB%25E9%259D%25A2%25E3%2582%25AD%25E3%2583%25A3%25E3%2583%2597%25E3%2583%2581%25E3%2583%25A3%252020121109%2520140947.jpg)

* するとボタンが黄色い「Deliver」に変わります。その後、「Deliver」をクリックして、「Accept」と「Reject」を表示させます。

![ful5](https://lh4.googleusercontent.com/-NoM6CVlKbmA/UJyQWv91flI/AAAAAAAAAI0/X3WrM-WijO8/s800/%25E5%2585%25A8%25E7%2594%25BB%25E9%259D%25A2%25E3%2582%25AD%25E3%2583%25A3%25E3%2583%2597%25E3%2583%2581%25E3%2583%25A3%252020121109%2520141041.jpg)

* 他のメンバーがStoryを確認し、登録内容がAccept（承認）されたらそのStoryは完了です。

※ 通常、テスト環境にデプロイをして、確認をしたら、deliverをクリックしますが、現時点では、Storyを「Start」を押して、作業を開始し、作業が完了したら「Finish」、「Deliver」を押して、「Accept」（承認）か「Reject」（拒否）されるのを待ちます。

## Storyを登録する

* Storyを登録するには、ホーム画面の右上にある「Add Story」のボタンを押します。

![ful5](https://lh5.googleusercontent.com/-EaSILDSrWt8/UJyPTo6aaLI/AAAAAAAAAIU/10PH2tTgEoI/s800/%25E5%2585%25A8%25E7%2594%25BB%25E9%259D%25A2%25E3%2582%25AD%25E3%2583%25A3%25E3%2583%2597%25E3%2583%2581%25E3%2583%25A3%252020121109%2520140543.jpg)

* 内容を記入して、Saveボタンを押すことでStoryを登録できます。

![ful2](https://lh3.googleusercontent.com/-alLddvtK1Mo/UJyPNW5JqjI/AAAAAAAAAIM/NzMn_tLR8VY/s800/%25E5%2585%25A8%25E7%2594%25BB%25E9%259D%25A2%25E3%2582%25AD%25E3%2583%25A3%25E3%2583%2597%25E3%2583%2581%25E3%2583%25A3%252020121109%2520140543.jpg)

* 見た目のバグを報告するときは、内容が伝わるように[gyazo](https://gyazo.com/ja)などを使ってキャプチャを取って、Storyのdescriptionに入れます。


## パネルについて
初期状態でStoryはDone, In Progress, Backlog, Chilly Binの４つに分かれていると思います。
これらをパネルと呼びます。  
![パネル](http://i.gyazo.com/f3f371e121f80fd40487eb7f8dcf36ea.png)  
パネルには以下のように、Storyを入れておきます。
* Chilly Bin : いつ取り掛かるのか決まっていないStory。
* Backlog : 予定は立っているが、今取り掛からなくても良いStory。  
表示されている日付は、取り掛かる日付。(厳密にはイテレーションの開始日)
* In Progress : 今やるべきStory
* Done : 「Accept」（承認）されたStory

#### Storyの流れ
1. Add StoryからStoryを作成すると、まずはChilly Binに入ります。
1. いつ、Storyをstartさせるか決まったら、StoryをBacklogかIn Progressにドラッグします。  
BacklogのStoryは日付が過ぎれば勝手にIn Progressに移動します。
1. In Progressの中でまだstartされていないStoryを開始しましょう。
1. Storyの作業が完了したら、finishとdeliverを押します。
1. 他の人がacceptを押すと、StoryがDoneに移動します。

下にFulcrumのクローン元であるPivotalTrackerの解説があります。アジャイル開発の用語を知らないと読みづらいかも。  
[Fulcrumのクローン元のPivotalTrackerの解説](http://agile.esm.co.jp/pivotaltracker/help/gettingstarted_ja)

## はじめにやること

* 「怖話を一通り使って改善点と自分ができることをブログに書く」というタスクを自分で登録し、自分でやる。  

## 作業週で作業が特に無いとき
* こちらのルーチンワークを行う  https://github.com/fjordllc/kowabana/wiki/%E3%83%AB%E3%83%BC%E3%83%81%E3%83%B3%E3%83%AF%E3%83%BC%E3%82%AF  
* Twitterのアカウントなどはこちら  
https://github.com/fjordllc/kowabana/wiki/%E3%82%A2%E3%82%AB%E3%82%A6%E3%83%B3%E3%83%88%E4%B8%80%E8%A6%A7


## 参照

ストーリーベースのアジャイル開発という手法にフィットするように作られているので下記が参考になります。

* [アジャイルサムライ](http://www.amazon.co.jp/dp/4274068560)
* [アジャイルな見積りと計画づくり](http://www.amazon.co.jp/dp/4839924023/)
* [ストーリーベースのアジャイル開発に。Railsのプロジェクト管理「Fulcrum」](http://www.moongift.jp/2011/09/20110904-2/)