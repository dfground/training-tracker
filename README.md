# テニス練習トラッカー

自重サーキット + HIIT の練習を曜日ごとに記録するアプリ。タイマー、週間達成、連続日数・累積日数の称号つき。

## ダウンロード (Android)

最新版の APK:
https://github.com/dfground/training-tracker/releases/latest/download/training-tracker.apk

スマホのブラウザで開いてダウンロードし、インストールする(初回は「提供元不明のアプリ」の許可が必要)。

## 仕組み

- `www/index.html` がアプリ本体(単一 HTML)
- Capacitor で Android の WebView アプリに包む
- `main` に push すると GitHub Actions が APK をビルドし、Releases に公開する

## 記録の保存

記録は端末内(WebView の localStorage)に保存される。アンインストールすると消えるので、
画面下部の「記録をファイルに書き出す」で表示される JSON を控えておき、
「記録の引き継ぎ」欄に貼り付けて「この内容を読み込む」で戻す。

## 署名鍵(上書き更新のため)

リポジトリの Secret `DEBUG_KEYSTORE_B64` に keystore を base64 で登録すると、
毎回同じ鍵で署名され、記録を残したまま上書き更新できる。未登録の場合は
ビルドごとに鍵が変わるため、更新時はアンインストール -> 再インストールが必要。

```sh
keytool -genkeypair -keystore debug.keystore -storepass android \
  -alias androiddebugkey -keypass android -keyalg RSA -keysize 2048 \
  -validity 10000 -dname "CN=Android Debug,O=Android,C=US"
base64 -w0 debug.keystore   # 出力を Settings > Secrets and variables > Actions に登録
```
