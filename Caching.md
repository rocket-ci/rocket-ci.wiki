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