# Appium のインストール手順メモ

## インストール手順

http://appium.io/getting-started.html

## nodejs のインストール

### Debian

https://github.com/joyent/node/wiki/Installing-Node.js-via-package-manager

root 権限で以下を実行

```
apt-get install curl
curl -sL https://deb.nodesource.com/setup | bash -
apt-get install -y nodejs
```

### Windows

https://nodejs.org/download/

## npm で appium のインストール

```
$ npm install -g appium
```