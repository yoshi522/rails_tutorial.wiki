
さて、今度はツイートのモデル（Microposts）を作成してみましょう。  
モデルの構造は以下の通りです。  
![Micropost](https://railstutorial.jp/chapters/images/figures/demo_micropost_model.png)

Userモデルと同様に`rails generate scaffold`を使用して Micropost を作成してみましょう。  
```
$ rails generate scaffold Micropost 〇〇:〇〇 〇〇:〇〇
```

それを終えたらきちんとマイグレーションをします。
```
$ rails db:migrate
```

config/routes.rb を見てみましょう。  
新しいコードが書き加えられています。  
``` config/routes.rb
# config/routes.rb
Rails.application.routes.draw do
  resources :microposts
  resources :users
  root 'users#index'
end
```

#### Micropost をマイクロにする

今のままではツイートする時に何文字でもかけてしまいます。  
Twitterのように **140文字制限** にしてみましょう。

``` app/models/micropost.rb
# app/models/micropost.rb
class Micropost < ApplicationRecord
  validates :content, length: { maximum: 140 }
end
```
CHECK!! 実際に140文字以上入れて確認してみましょう。  
140文字のテキストはこれ  
```
親譲りの無鉄砲で小供の時から損ばかりしている。小学校に居る時分学校の二階から飛び降りて一週間ほど腰を抜かした事がある。なぜそんな無闇をしたと聞く人があるかも知れぬ。別段深い理由でもない。新築の二階から首を出していたら、同級生の一人が冗談に、いくら威張っても、そこから飛び降りる事は
```

142文字のテキストはこれ  
```
Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim 
```
Lorem ipsum は世界でもっとも有名なダミーテキストです。


### ユーザーはたくさんマイクロポストを持っている

異なるデータモデル同士の関連付けは、Railsの強力な機能です。  
これまで作った User と Micropost との関係を記述します。  
それぞれモデルに以下のように書き込むと関連づけを表現できます。  

``` app/models/user.rb
# app/models/user.rb
class User < ApplicationRecord
  has_many :microposts
end
```

``` app/models/micropost.rb
# app/models/micropost.rb
class Micropost < ApplicationRecord
  belongs_to :user
  validates :content, length: { maximum: 140 }
end
```
この関連付けを図で表したものが下の図です。  
micropostsテーブルにはuser_idカラムを作成してあったので、それによってRailsがマイクロポストとユーザーを関連付けることができるようになっています。

![Relation](https://railstutorial.jp/chapters/images/figures/micropost_user_association.png)


### Rails console で遊んでみよう

Rails console はRailsアプリケーションを対話的に操作することができる便利なツールです。  
それでは `$ rails console`と入力して console を起動させてみましょう。

```
$ rails console
# それぞれのコマンドを走らせてみましょう。何が起きるかな？
>> first_user = User.first
>> first_user.microposts
>> micropost = first_user.microposts.first   
>> micropost.user

# exit で console を終了します。
>> exit
```


### 演習
1. ユーザーのshowページを編集し、ユーザーの最初のマイクロポストを表示してみましょう。
同ファイル内の他のコードから文法を推測してみてください。
うまく表示できたかどうか、/users/1 にアクセスして確認してみましょう。

2. 空のツイートはできません。 Micropost のモデルを編集して、空のポストができないようにしてみましょう。
3. User　モデルに関して、name と email がそれぞれ空欄にならないようにしてみましょう。 FILL_IN を別の文字に書き換えてみましょう。

``` app/models/user.rb
# app/models/user.rb
class User < ApplicationRecord
  has_many :microposts
  validates FILL_IN, presence: true    # 「FILL_IN」をコードに置き換えてください
  validates FILL_IN, presence: true    # 「FILL_IN」をコードに置き換えてください
end
```