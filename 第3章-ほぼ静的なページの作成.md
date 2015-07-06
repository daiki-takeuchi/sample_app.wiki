### 悩んだところ

次に、Test::Unitの代わりにRSpecを使うように、Railsの設定を変更します。これを行うには、rails generate rspec:installを実行します。

    $ rails generate rspec:install

と書いてあったが、これをRubyMineでやる方法がわからなかった。
以下のようにやったらできて、spec_helperとrails_helperが自動でできた。

Tools > Run Rails Script > rails generate rspec:install

ちなみに
Tools > Run Rails Script で generate とやるのと
Tools > Run Rails Generator でやるのでは違いがあるのかな？


リスト3.10
Capybara DSLをRSpecヘルパーファイルに追加する。
spec/spec_helper.rb

    # This file is copied to spec/ when you run 'rails generate rspec:install'
    .
    .
    .
    RSpec.configure do |config|
      .
      .
      .
      config.include Capybara::DSL
    end

これはやらなくてもテストは動いた。