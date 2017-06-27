
![MVC](https://railstutorial.jp/chapters/images/figures/mvc_detailed.png)

何が起きているかを以下で説明します。
```
1. ブラウザから「/users」というURLのリクエストをRailsサーバーに送信する。
2. 「/users」リクエストは、Railsのルーティング機構 (ルーター) によってUsersコントローラ内のindexアクションに割り当てられる。
3. indexアクションが実行され、そこからUserモデルに、「すべてのユーザーを取り出せ」(User.all)と問い合わせる。
4. Userモデルは問い合わせを受け、すべてのユーザーをデータベースから取り出す。
5. データベースから取り出したユーザーの一覧をUserモデルからコントローラに返す。
6. Usersコントローラは、ユーザーの一覧を@users変数 (@はRubyのインスタンス変数を表す) に保存し、indexビューに渡す。
7. indexビューが起動し、ERB (Embedded RuBy: ビューのHTMLに埋め込まれているRubyコード) を実行して HTMLを生成 (レンダリング) する。
8. コントローラは、ビューで生成されたHTMLを受け取り、ブラウザに返す3。
```


わかったようなわからなかったような感じで次に進みます。  
config/routes.rb を覗いてみましょう。  
scaffold によって **勝手** に作られたコードがあるはずです。
```config/routes.rb
# config/routes.rb
Rails.application.routes.draw do
  resources :users
  root 'application#hello'
end
```

さて、 [http://localhost:3000](http://localhost:3000)にアクセスした時に `hello world`が表示されたのを覚えていますか？　　
その時には以下のように設定しました。
```
root 'application#hello'
```

これによりルート（/）にアクセスした時に  
application コントローラーの  
hello アクションに  
アクセスされています。  
  
それでは /users がルートになるように設定してみましょう。

```config/routes.rb
# config/routes.rb
Rails.application.routes.draw do
  resources :users
  root 'users#index'
end
```
