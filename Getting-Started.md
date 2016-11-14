Rocket へようこそ。Rocket は Github と連携して自動的にソースコードのビルド、テスト、デプロイなどを行うためのツールです。このページでは基本的な利用方法を説明します。

## Getting Started 🚀

 1. [Rocket](https://rocket-ci.com/login) へサインアップします
 1. [Repositories](https://rocket-ci.com/repositories) からビルドをしたいリポジトリを選びます
 1. [`rocket.sh`](Configuration) を作成してリポジトリのルートに追加します
 1. Rocket のビルドを開始させるために Pull Request を作ります
 1. [Builds](https://rocket-ci.com/builds) からビルドステータスを確認します

## rocket.sh

Rocket でビルドやテストを行うために必要なファイルです。
Pull Request をトリガーした後に実行されます。

### Android アプリをビルドする `rocket.sh`

```bash
#!/usr/bin/env bash

set -u -o -x -v
./gradlew assemble
```

- 利用可能な環境変数
 - ROCKET_WORKSPACE: ビルドを行うディレクトリのフルパス
 - ANDROID_HOME, ANDROID_SDK_HOME, ANDROID_SDK_ROOT: Android SDK のインストールされているディレクトリです
 - ANDROID_NDK_HOME, ANDROID_NDK_ROOT: Android NDK のインストールされているディレクトリです

### go 言語のコードをビルドする

go 言語をコンパイルするためのツールはインストールされていないので、 インストールします。


```bash
#!/usr/bin/env bash
set -e -x -u -x -v -o pipefail
# Go 言語のインストール
curl https://storage.googleapis.com/golang/go1.7.1.linux-amd64.tar.gz | tar xz -C /usr/local
export PATH=$PATH:/usr/local/go/bin
# GOPATH の設定
export GOPATH=${GOPATH-/go}
mkdir -p $GOPATH
# 依存ライブラリのインストール
go get github.com/nlopes/slack
go build
go test ./...
```

## Github 連携

Rocket は Pull Request をトリガーにビルドを開始し、Github の Pull Request ページのビルドステータスを変更します。

1. ビルド対象のリポジトリで Pull Request を作ります
1. しばらくするとビルドが開始され、 Pull Request ページの `checks` が `pending` に変更されます
1. ビルドが完了すると `checks` にビルド結果 (`success`, `failure` or `error`) が表示されます

また、Pull Request のコメント欄へ `retest this please` とコメントをすることでビルドをリトライすることが可能です。

## ビルド結果

ビルドが完了するとビルド結果が残されます。

- success: ビルドに成功すると success となります
- failure: `rocket.sh` やソースコードのエラーでビルドに失敗すると failure となります
- error: Rocket のシステムで問題が発生した場合には error となります

## ビルド成果物 🔨

Rocket はビルド成果物ファイルの保存やダウンロード機能を提供していません。
クラウドストレージサービスへファイルを転送する機能を今後提供する予定です。

## キャッシュを利用する 📼

キャッシュを利用することで、依存ライブラリの取得などにかかるコストを減らしビルドを高速化することが可能です。キャッシュは環境変数 `ROCKET_CACHE` で参照することができます。

Android のプロジェクトの場合

```bash
mkdir -p "${HOME}/.gradle"
if [[ -d $ROCKET_CACHE/.gradle ]];then
    cp -r $ROCKET_CACHE/.gradle $HOME
fi 
./gradlew assemble
cp -r ${HOME}/.gradle $ROCKET_CACHE
```

とすることで、 gradle が解決した依存ライブラリをキャッシュに保存することができます。

なお、キャッシュの最大容量は 1GB です。1GB 以上のキャッシュを保存した場合エラーが発生してビルドが失敗となる可能性があります。
またキャッシュは最新の成功したビルドの物のみが保存されます。

## What next? 🌔

`rocket.sh` を自分の環境に合わせて拡張や編集を行ってください。

## ビルド実行環境

- OS: ubuntu 14.04
- java: oraclejava8
- Android
 - sdk: android-sdk_r24.4.1-linux
 - ndk: ndk-r12b


## サポートしている機能

Rocket の提供する環境で利用可能なテストツールなどです。

- Android アプリ、ライブラリのビルド、 JVM 上でのテスト
- gradle を利用したプロジェクトのビルド

## サポートしていない機能

Rocket が現在提供していない環境です。 `rocket.sh` に記述をすることで利用可能になる機能もあります。

- Android エミュレータを利用したテスト
- java 以外の言語のプロジェクトのビルド

Android エミュレータを利用してテストを行うサンプル


```bash
set -u -o -x -v
echo no | $ANDROID_HOME/platform-tools/android create avd --force -n test -t android-23
$ANDROID_HOME/emulator -avd test -no-skin -no-audio -no-window -port 5554
./gradlew connectedAndroidTest
```

## システム上の制約

- ビルドを実行するマシンは最大で24時間しか稼働しません。ビルド中にシャットダウンすることがあります

## 今後追加予定の機能

- 成果物のダウンロード
- キャッシュの削除、無効化

詳細は[マイルストーン](/milestones)を参照してください。

## その他

- ビルドは Docker 仮想マシンイメージの中で root 権限で実行されます