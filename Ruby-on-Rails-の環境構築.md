- WSLで環境構築
  - <https://qiita.com/yonori/items/f42ab868d4e1ab42d891>
  - <http://exrecord.net/how-to-construct-ruby-on-rails-environment-in-ubuntu>

```
// gitのインストール
$ sudo apt-get install git

// rbenv(Rubyのバージョン管理ツール)のインストール
$ git clone https://github.com/sstephenson/rbenv.git ~/.rbenv
$ git clone https://github.com/sstephenson/ruby-build.git ~/.rbenv/plugins/ruby-build
$ git clone https://github.com/sstephenson/rbenv-gem-rehash.git ~/.rbenv/plugins/rbenv-gem-rehash

// パスの設定
$ echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.bashrc
$ echo 'eval "$(rbenv init -)"' >> ~/.bashrc
$ echo 'export PATH="$HOME/.rbenv/plugins/ruby-build/bin:$PATH"' >> ~/.bashrc
$ source ~/.bashrc

// Rubyのインストール
$ sudo apt-get update
$ sudo apt-get install gcc build-essential libssl-dev libreadline-dev zlib1g-dev clang libboost-all-dev    
$ rbenv install 2.6.3
$ rbenv rehash
$ rbenv global 2.6.3
$ ruby -v

// Ruby on Railsのインストール
$ sudo apt-get install libsqlite3-dev nodejs
$ gem install rails
$ rails --version

// アプリ作成
$ rails new room_reservation	//数分かかる
$ cd room_reservation
$ rails server	// "http://localhost:3000" にアクセスしてテストページが表示されれば準備完了
```
