# 方法

```sh
$ rails s
```

`rails server`でRailsアプリを立ち上げ、  
別ターミナルで次のコマンドを実行します。

```sh
$ ./bin/webpack-dev-server
```

VueないしJSを変更する作業をする際には、このコマンドを実行しておかないと、  
変更がある度に0から全てをビルドし、ビルドに時間がかかり待機時間が増加してしまいます。 

# 参考リンク

仕組みなどについては、下記をご参照ください。

- [【rails/webpacker】#development](https://github.com/rails/webpacker#development)
- [【Railsガイド】 Webpacker の概要](https://railsguides.jp/webpacker.html#webpack%E3%81%AEhot-module-replacement%EF%BC%88hmr%EF%BC%89%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)
- [【カクカクしかじか】Railsアプリでwebpackerを使う場合はbin/webpack\-dev\-serverコマンド実行しておかないと生産性落ちるぞ！ ](https://fuqda.hatenablog.com/entry/2019/03/10/185043)