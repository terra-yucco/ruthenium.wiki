## 概要
仮想環境を起動させるのが面倒な人へ。
手順はおおよそです。。。

## ポイント
* 必要なソフトウェアは全て Homebrew でインストール可能
* バージョンを合わせるのが重要

## 手順
### Ruby
1. `Homebrew` で `rbenv` をインストールする
1. `rbenv` で、特定のバージョン（2.2.5）の `ruby` をインストールする

### PostgreSQL
> `.travis.yml` に書いてある PostgreSQL のバージョンが 9.3 だから、9.3 を指定してみたけど、Vagrant のローカル環境は 9.4.8 で、Heroku は 9.5.4 なので、あまり意味ない気がしてきました。

1. [ここ](http://kkkw.hatenablog.jp/entry/mac/homebrew-install-specify-version) を参考にして、Homebrew でバージョンを指定してパッケージを入れられるようにする

 ```bash
$ brew tap homebrew/versions
 ```

1. PostgreSQL 9.3 をインストールする

 ```bash
$ brew install postgresql93
 ```

1. [ここ](http://qiita.com/takuya0301/items/c0720753de98572703b8) を参考にして、PostgreSQL 9.3 の起動・停止を行う
 * 起動
 ```bash
$ brew services start postgresql93
 ```
 * 停止
 ```bash
$ brew services stop postgresql93
 ```
 * 状態確認
 ```bash
$ brew services list
 ```