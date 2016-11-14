### Android アプリをビルドする `rocket.sh`

```bash
#!/usr/bin/env bash

set -u -o -x -v
./gradlew assemble
```
