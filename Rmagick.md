## 概要
画像サイズを一括変更する方法。

## 手順
### インストール
1. imagemagick のインストール

 ```bash
$ sudo apt-get install imagemagick
 ```

### 画像サイズの一括変換
1. 画像を配置してあるフォルダへ移動
1. 画像のサイズ変更（例）

 ```bash
$ mogrify -resize 96×96 [0-9]*.png
 ```
 * 対象: ファイル名が数字のみ: 例) `10.png`
 * 変更内容: 縦横比を維持して 96×96 以下のサイズに変更

1. 画像の余白埋め（例）

 ```bash
$ mogrify -background none -gravity center -extent 96×96 [0-9]*.png
 ```
 * 対象: ファイル名が数字のみ: 例) `10.png`
 * 変更内容: `96×96` のサイズになるように中央揃えで余白埋め

## 参考
* http://t4traw.github.io/ruby/20160315ruby.html
* http://imagemagick.rulez.jp/archives/93
* http://imagemagick.rulez.jp/archives/550