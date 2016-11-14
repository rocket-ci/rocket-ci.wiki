## rocket.sh

Rocket でビルドやテストを行うために必要なファイルです。
Pull Request をトリガーした後に実行されます。

## 利用可能な環境変数

- `ROCKET_WORKSPACE`: ビルドを行うディレクトリのフルパス
- [`ROCKET_CACHE`](Caching): キャッシュされるディレクトリのパス
- `ANDROID_HOME`: Android SDK がインストールされているディレクトリ
- `ANDROID_SDK_HOME`: Android SDK がインストールされているディレクトリ
- `ANDROID_SDK_ROOT`: Android SDK がインストールされているディレクトリ
- `ANDROID_NDK_HOME`: Android NDK がインストールされているディレクトリ
- `ANDROID_NDK_ROOT`: Android NDK がインストールされているディレクトリ
