# gem installでpermissionエラー

The date this article was written : 2021/08/19

Mac OSにgemをインストールしようとしたら、Permissionエラーが出ました。  
Mac OSのシステムにインストールされているrubyの実行権限がないためです。  
sudoを付ければ上手くいくときもありますが、いかないこともあります…（あぁ面倒くさい😓）

**rbenv** をインストールして、rubyのバージョン管理しちゃおう！  
ということで、以下はセットアップメモです。

[rbenv](https://github.com/rbenv/rbenv)

[ruby-build | rbenv日本語リファレンス | Ruby STUDIO](https://ruby.studio-kingdom.com/rbenv/ruby_build/)

## 🔹 前提

[Homebrew](https://brew.sh/index_ja) がインストールされていること

## 🔹 手順

### １．現在のrubyとgemのパスを確認しておこう

ターミナルで以下のコマンドを実行すると、現在のパスが表示されると思います。

```
$ which ruby
/usr/bin/ruby
```

```
$ which gem
/usr/bin/gem
```

### ２．rbenvをインストール

ターミナルで以下を実行。

```
$ brew install rbenv
```

### ３．rbenvで管理されているrubyを確認

ターミナルで以下のコマンドを実行する。

```
$ rbenv versions
* system (set by /Users/xxxxxxxx/.rbenv/version)
```

Mac OSに現在インストールされているrubyが利用されています。

### ４．rubyをインストール

```
$ rbenv install -l
```

ターミナルで上記コマンドを実行すると、インストール可能なrubyのバージョン一覧が取得できます。その中からインストールするバージョンを選びましょう。

```
$ rbenv install 2.6.8
```

ruby 2.6.8をインストールする場合は、上記のように打って実行します。

### ５．rbenvで管理されているrubyを再度確認

```
$ rbenv versions
* system (set by /Users/xxxxxxxx/.rbenv/version)
2.6.8
```

systemの他に、インストールした2.6.8も表示されました。

### ６．インストールしたバージョンのrubyを使用するように設定

ターミナルで以下のコマンドを実行する。

```
$ rbenv global 2.6.8
```

### ７．rbenvで管理されているrubyを再再確認

```
$ rbenv versions
system 
* 2.6.8(set by /Users/xxxxxxxx/.rbenv/version)
```

2.6.8がアクティブになりました。

### ８．パスを通す

ターミナルで以下のコマンドを実行する。

```
$ echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.bash_profile
$ echo 'eval "$(rbenv init -)"' >> ~/.bash_profile
```

### ９．ターミナルを起動し直す

### １０．rubyとgemのパスを確認する

ターミナルで以下のコマンドを実行する。

```
$ which ruby
/Users/xxxxxx/.rbenv/shims/ruby
```

```
$ which gem
/Users/xxxxxx/.rbenv/shims/gem
```

これでsudoとか付けなくても、gem install できるようになりました！