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

- [Android](Android)
- [Go](Go)
- [node](node)

## Github 連携

- Pull Request をトリガーにビルドを開始し、Github の Pull Request ページのビルドステータスを変更します
- Pull Request のコメント欄へ `retest this please` とコメントをすることでビルドをリトライすることが可能です

## ビルド結果

ビルドが完了するとビルド結果が残されます。

- success: ビルドに成功すると success となります
- failure: `rocket.sh` やソースコードのエラーでビルドに失敗すると failure となります
- error: Rocket のシステムで問題が発生した場合には error となります

## ビルド実行環境

- OS: ubuntu 14.04
- java: oraclejava8
- Android
 - sdk: android-sdk_r24.4.1-linux
 - ndk: ndk-r12b

## システムの仕様

- ビルドは Docker 仮想マシンイメージの中で root 権限で実行されます
- ビルドを実行するマシンは最大で24時間しか稼働しません。ビルド中にシャットダウンすることがあります
- ビルド成果物の保存やダウンロード機能を提供していません。クラウドストレージサービスへファイルを転送する機能を今後提供する予定です
- 上りの通信量を一回のビルドにつき 500MB までに制限しています

今後追加予定の機能については[マイルストーン](https://rocket-ci.com/milestones)を参照してください。