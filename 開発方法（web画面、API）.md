# 開発方法

## 背景
* web画面やAPIを作るための資料がない

## この資料で達成できること
* この資料を読めば、web画面 or APIを簡単に作ることができる

## この資料に含んでいない内容
* gitのインストール方法
* railsのインストール方法
* rubyの書き方

## その他
ここの資料を読むよりもググった方が早いことが多いと思うので、ググってみてください。

## 開発準備

### リポジトリのインストール方法

このリポジトリをクローンする。コマンドでクローンする場合（http経由）は、
`git clone https://github.com/monokies/bibtaro.git`

### 動作を確認する
コマンドから、以下をうつと、サーバが起動する。
`rails server`

ブラウザから、`http://localhost:3000`で確認可能。

## 開発方法

### 共通
大きな流れとしては、以下。（[20140802
rails generateコマンドのよく使うコマンドまとめ](http://ruby-rails.hatenadiary.com/entry/20140802/1406948695)を見ていると他にもいくつかありそう）

* アプリケーションを作成する ... コントローラを作成
* データベースを作成する ... モデルを作成
コントローラの作成は、  
```bash
rails generate controller `コントローラ名` [`ビュー名`]
# `コントローラ名`でURL名が作成され、`ビュー名`でビューの名前を削除できる
# 例えば`rails generate controller sandbox hoge`だと
# http://domain/sandbox/xxx のページが作成される。
# `ビュー名`がないばあい、自分で作成する必要がある。ので、慣れるまではビュー付きで作った方が良さそう
```

モデルの作成は
```bash
rails generate model `テーブル名` `テーブル定義`
# 例は `rails generate model sampledb name:string age:integer`
# 上記で作成した後は、
rails db:migrate
# dbの初期値を登録したい場合は、db/seeds.rb にデータを追加し、
rails db:seed
# を実行すると反映される。
```

### web画面
* view（表示部分）を触るためには`app/views/`以下の自分が作成したcontroller名を触る
* controller（ロジック部分）を触るためには`app/controllers/`の自分が作成したcontroller名を触る

### API
web画面と基本は同じ。jsonで返すためには、以下の変更が必要。
```ruby
class SandboxController < ApplicationController
  def sample_www
  end

  def sample_api
    # 以下の2行を加える。
    # renderをjsonにすれば良さそう
    res = {'header' => 'hogehoge', 'body' => 'ほげほげ'}
    render :json => res
  end
end
```

### モデル（DB）

#### 作成
_作成は上記「共通」で書いた通り。細かい設定内容は、今後調べて書く。_

#### 呼び出し
コントローラー側から呼び出すためには以下の様に書く（db名がsampledbの場合）
```ruby
@sampledbs = Sampledb.all
```
_細かい呼び方はもう少し調べて見て記載する_

## 参考課題 or PullRequest
* [サンプル用のページを作成 #14](../pull/14)
* [開発方法を作成する #12](../issues/12)
* [Rails環境をローカルで動く様にする #2](../issues/2)

## 参考
* [railsコマンド(rails)](http://railsdoc.com/rails)
* [3 Railsアプリケーションの作成](http://www.techscore.com/tech/Ruby/Rails/quick-start/Rails3/)
* [アプリケーションの作成](http://www.rubylife.jp/rails/ini/index1.html)
* [モデルとは](http://blog.codebook-10000.com/entry/20130811/1376198404)
* [rake db:seedを使った初期データの投入](http://www.rubylife.jp/rails/model/index10.html)
* [Rails 自分なりのapp以下のディレクトリ構成](http://yamakichi.hatenablog.com/entry/2016/06/18/144532)