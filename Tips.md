# 概要
開発で役に立つコマンドなど

## 削除済みのリモートブランチのローカル参照を削除
### ユースケース
* ローカル環境で、もう使っていない（GitHubで削除済み）のブランチが残ってて邪魔

### 手順
* 以下コマンドを実行することで、リモートでのブランチ削除がローカル環境にも反映される
```bash
$ git remote prune origin
```

### 参考
* [削除されたremoteブランチがローカルのRepoに残っていて、それを削除する方法](http://qiita.com/kony/items/f0fb18b04bd5337132e3)

## マージ済みのローカルブランチを一括削除
### ユースケース
* ローカル環境で、マージ済みのブランチが残ってて邪魔

### 手順
* 以下コマンドを実行することで、`master`と`develop`を除くマージ済みのブランチを一括削除できる
```bash
$ git branch --merged | grep -vE '^\*|master$|develop$' | xargs -I % git branch -d %
```

### 参考
* [Git でマージ済みのブランチを一括削除する](http://qiita.com/kyanny/items/10a57a4f1d2806e3a3b8)

## ブランチのコードを Heroku で動かす
### ユースケース
* ブランチで実装・テスト中のコードを Heroku で動かして確認したい（スマートフォンでの動作確認とか）

### 前提
* チームのではなく、自分の Heroku 環境に直接デプロイして実行する設定が済んでいる

### 手順
* 作業中のブランチ名を `branch_test` とした場合に、以下コマンドを実行

```bash
$ git push heroku branch_test:master --force
```

### 参考
* [Herokuにmasterブランチ以外をdeployする方法](http://qiita.com/wroc/items/d15b1015c899b0cf77da)

## Git コミット時のエディターを変更する
### 手順
* nano

 ```bash
$ git config --global core.editor 'nano'
 ```

* vi

 ```bash
$ git config --global core.editor 'vi'
 ```

## Heroku のログ確認
### 手順

```bash
$ heroku logs --app puzzveg
```

## Link
* [Git Tips - RakuTabi](https://github.com/tnumata3632/RakuTabi/wiki/Git-Tips)