## .zshrc に追記

このプロジェクトのトップディレクトリに `.nvmrc` というファイルが含まれています。このファイルには、このプロジェクトで使う Node.js のバージョンが書かてています（[.nvmrc](https://github.com/fjordllc/bootcamp/blob/master/.nvmrc)）。

https://github.com/nvm-sh/nvm#zsh
こちらのコードを .zshrc に追記します。

すると、cd でこのプロジェクトのディレクトリに移動したときに、自動でそのバージョンの Node.js を使うようになります。

## .zshrc に追記しない場合

以下のコマンドを打つと `.nvmrc` が指定するバージョンの Node.js を使うようになります。

```bash
$ nvm use
```
