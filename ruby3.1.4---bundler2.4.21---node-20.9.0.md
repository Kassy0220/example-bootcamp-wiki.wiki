mainをruby3.1.4 + bundler2.4.21 + node 20.9.0にしました。
動かない人のためのドキュメント。（基本macです）

## ruby

rbenvなどで3.1.4をインストールしてください。（rbenvなどで）

apple siliconの場合はlibyaml, readlineをhomebrewでインストールする必要があります。

```sh
$ brew install libyaml readline
```

## bundler

bundlerを2.4.21にアップグレードしてください。

```sh
$ gem install bundler -v 2.4.21
```

古いgemが残って問題になる場合があるので、gemが入ってる場所（デフォルトでは`vendor/bundle`）を削除して`bundle install`しなおしたほうがいいかもです。

```sh
$ rm -rf vendor/bundle
$ bundle install
```

## node

nodenvなどで20.9.0にアップデートしてください。

```sh
$ nodenv install 20.9.0
$ nodenv local 20.9.0
```

古いnpmが残って問題になる場合があるので、npmが入っている場所を削除（デフォルトでは`node_modules`）して`yarn install`しなおしたほうがいいかもです。

```sh
$ rm -rf node_modules
$ yarn cache clean
$ yarn install
```