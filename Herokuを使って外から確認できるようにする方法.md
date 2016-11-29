_この資料はまだ確定ではないので、動かないことがあります。_

##この資料の目的

* ステージング兼、本番環境をHeroku上で手軽に誰でも用意できる様にするため

##この資料で書かないこと

* Herokuの細かい設定
* Herokuを使って、このリポジトリを運営する方法

##Herokuとは

PaaS(Platform as a Service)のサービスの一つ。  
サーバを用意せずに、webアプリを動かすことができるようにしてくれるサービス。  
サーバーの設定などをしなくて良いので、本来必要なコードを書く作業に集中できる様になる。  
[【5分でわかる】herokuとは？概要や特徴をわかりやすく解説](http://www.sejuku.net/blog/7858)が簡単でわかりやすい資料。  
シンプルな設定なら無料で利用できる。

##使い方

###Herokuを使える様にする
[Heroku](https://dashboard.heroku.com/)にアカウントを作成する。

###Herokuをインストール

####コマンドラインで使える様インストール
[Download and install](https://devcenter.heroku.com/articles/heroku-command-line)にしたがってインストール。

###bibtaroをHerokuで見れる様にする
主に以下の流れですすめた。

1. Herokuへログイン
```bash
heroku login
```
2. Heroku場でのアプリ動作環境を作成する。  
（下記の`bibtaro-staging`はアプリの名前のため、自由。この名前がサブドメインになる)
```bash
heroku create bibtaro-staging
```
3. Heroku場にアプリをデプロイ  
マスターブランチの場合は以下でOK。  
```bash
git push heroku master
```
特定のブランチの場合は  
```bash
git push heroku feature/create_frame:master
```
4. （不要？）postgresqlのaddonを追加する
```bash
heroku addons:add heroku-postgresql
```
5. dbの設定を追加する
```bash
heroku run rake db:migrate
```
6. dbの初期設定（`seed`で初期のdbの値を設定でき、それを反映させる）
```bash
heroku run rake db:seed
```

これで確認可能（URLは http://your-application-name.herokuapp.com で、`your-application-nameに2で作成したアプリケーションの場所の名前を入れる。

##注意
* すでにHerokuにリモートブランチを作成済みの場合は、リモートブランチの削除が必要。（[#6](../issues/6)に対応を書いているので確認すること）
* おそらく、GUI上でも作成可能と思われるが、未検証である。
* githubから直接、パイプラインを作ったりもできるので、まだまだRailsを使うなら、便利な方法はあるかも。
* アクセスがすごいあると、課金もあるかも？（そこまで見切れていない）