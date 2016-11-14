### Go 言語のコードをビルドする

Go 言語をコンパイルするためのツールをインストールし、テストを実行します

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

## Examples

https://github.com/rocket-ci/gae-go-example