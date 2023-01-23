## ログインする方法

[any_login](https://github.com/igorkasyanchuk/any_login) という gem を使っています。<br>
any_login の UI からユーザーを選択し、ログインをすることができます。

または、下記のファイルにコメントでパスワードが書いてあります。

https://github.com/fjordllc/bootcamp/blob/main/db/fixtures/users.yml

### any_login の UI

画面の左下に以下のような UI が表示されています。

<p>
<img src="https://camo.githubusercontent.com/79ab879058f3befab92a3a878c7c28b90a245d01bbe075bab450fc57163d89a3/68747470733a2f2f692e6779617a6f2e636f6d2f33393664663664386638666432613264333734313065303431316139393562632e706e67" alt="" data-canonical-src="https://i.gyazo.com/396df6d8f8fd2a2d37410e0411a995bc.png" width="700">
</p>

プルダウンセレクト Select User からユーザーを選択肢、Login をクリックします。<br>
これだけで、そのユーザーとしてログインしたことになります。

ID を指定してユーザーを選択する場合は、ID の input[type="text"] に ID を入力し、Login をクリックします。<br>
ID を指定してログインすることは通常ありません。

前にログインしたユーザーで再度ログインする場合は、右端にある History のプルダウンセレクトからユーザーを選択します。


## ユーザー一覧

|ユーザー名|特徴|
| --- | --- |
| komagata | admin |
| machida | admin |

## ログインフォームからログインする場合

下記のいずれかのアカウントでログイン

```
インターン名 : komagata/machida/tanaka/mineo/yameo
パスワード : testtest
```