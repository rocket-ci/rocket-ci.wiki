## Android アプリをビルドする

```bash
#!/usr/bin/env bash

set -u -o -x -v
./gradlew assemble
```

## Android エミュレータを利用してテストを行う

```bash
set -u -o -x -v
echo no | $ANDROID_HOME/platform-tools/android create avd --force -n test -t android-23
$ANDROID_HOME/emulator -avd test -no-skin -no-audio -no-window -port 5554
./gradlew connectedAndroidTest
```

## Examples

https://github.com/rocket-ci/android-example