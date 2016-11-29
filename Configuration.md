## rocket.sh

Rocket でビルドやテストを行うために必要なファイルです。
Pull Request をトリガーした後に実行されます。

```bash
#!/usr/bin/env bash
# shebang が必要です

set -e
# ビルド中などにエラーが発生した場合に、スクリプトの実行を止めます

mkdir -p "${HOME}/.gradle"
if [[ -d $ROCKET_CACHE/.gradle ]];then
    cp -r $ROCKET_CACHE/.gradle $HOME
fi 
# 環境変数 ROCKET_CACHE にはキャッシュのパスが入っています

./gradlew assemble
# ビルドを実行します
```


## 利用可能な環境変数

- `ROCKET_WORKSPACE`: ビルドを行うディレクトリのフルパス
- [`ROCKET_CACHE`](Caching): キャッシュされるディレクトリのパス
- `ANDROID_HOME`: Android SDK がインストールされているディレクトリ
- `ANDROID_SDK_HOME`: Android SDK がインストールされているディレクトリ
- `ANDROID_SDK_ROOT`: Android SDK がインストールされているディレクトリ
- `ANDROID_NDK_HOME`: Android NDK がインストールされているディレクトリ
- `ANDROID_NDK_ROOT`: Android NDK がインストールされているディレクトリ
