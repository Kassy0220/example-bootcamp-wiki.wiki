## nvm を使っている場合

### .zshrc に追記

このプロジェクトのトップディレクトリに `.nvmrc` というファイルが含まれています。このファイルには、このプロジェクトで使う Node.js のバージョンが書かてています（[.nvmrc](https://github.com/fjordllc/bootcamp/blob/master/.nvmrc)）。

https://github.com/nvm-sh/nvm#zsh
こちらのコードを .zshrc に追記します。

### .zshrc に追記しない場合

以下のコマンドを打つと `.nvmrc` が指定するバージョンの Node.js を使うようになります。

```bash
$ nvm use
```

## nodebrew を使っている場合

### .zshrc に追記

このプロジェクトのトップディレクトリに `.node-version` というファイルが含まれています。このファイルには、このプロジェクトで使う Node.js のバージョンが書かてています（[.node-version](https://github.com/fjordllc/bootcamp/blob/master/.node-version)）。

以下を `.zshrc` に追記すると、このアプリのディレクトリに入った際に、例えば `$ nodebrew user XXX` などのコマンドを打たなくても自動で `.node-version` が指定するバージョンの Node.js を使うようになります。

```bash
# カレントディレクトリの変更で自動的にNode.jsのバージョンを変える
function chpwd_node_version() {
  if [ -e ".node-version" ]; then
    version=`cat .node-version`
    nodebrew use $version
  fi
}
autoload -Uz add-zsh-hook
add-zsh-hook chpwd chpwd_node_version
```

### .zshrc に追記しない場合

以下のコマンドを打つと `.node-version` が指定するバージョンの Node.js を使うようになります。

```bash
nodebrew use $(cat .node-version)
```