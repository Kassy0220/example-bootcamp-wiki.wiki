Production環境では実際のメールを送信しますが、Develop環境ではメールは実際には送信しません。開発段階でメールの送信処理や内容を確認するために、仮想的に閲覧、操作する方法があります。

現在、``letter_opener_web``はGemfileに導入済みなので、すでに使用可能です。

新たにインストールや設定の必要はありませんが、簡単なgemの紹介記事を読むと、より理解が進むかもしれません。
- [【Rails】開発環境で送信したメールを確認する \- Qiita](https://qiita.com/d0ne1s/items/48196c78e23d78a7fe9a)

## 手順例（パスワード再発行の場合）

### 手順 1

ログイン画面にて、「パスワードを忘れた」リンクからメールアドレス（例：``kimura@fjord.jp``）を入力してメールを飛ばす。

![image](https://user-images.githubusercontent.com/50036730/120415636-d7ebd600-c396-11eb-8852-96d59448f239.png)

### 手順 2

ルートURLに``/letter_opener``を付けたページにて、飛ばしたメールが閲覧可能（複数件可能）です。送受信の情報や文面が確認できます。

![image](https://user-images.githubusercontent.com/50036730/120415650-de7a4d80-c396-11eb-808e-2f0200b0d64f.png)

![image](https://user-images.githubusercontent.com/50036730/120415657-e20dd480-c396-11eb-84f7-964875eb1812.png)

### 手順 3

リンクなどの機能確認ができます。パスワード変更の場合、「パスワード再設定」のリンクが正常に働いていることも確認できます。

![image](https://user-images.githubusercontent.com/50036730/120415665-e639f200-c396-11eb-9c7f-dbafdb805545.png)
