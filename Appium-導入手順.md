# Appium のインストール手順メモ

## インストール手順

http://appium.io/getting-started.html

## nodejs のインストール

### Debian

nodejs を直接インストールすると、後に npm で sudo 権限が必要となったが、
sudo 権限で appium をインストールするとエラーになるという問題があった。
そのため npm で sudo 権限が不要になるように nvm を使うことにした。

#### nvm を使用

http://codedehitokoto.blogspot.jp/2012/03/sudo-npm-install-g.html
v0.12.4 をインストール


### Windows

https://nodejs.org/download/

## npm で appium のインストール

```
$ npm install -g appium
```

## appium をバックグラウンドで実行

```
$ appium &
```