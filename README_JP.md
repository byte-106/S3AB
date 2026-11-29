# s3ab (S3 AdBlock)

`s3ab` は、[M-Abozaid/esp32-c3-adblock](https://github.com/M-Abozaid/esp32-c3-adblock) のアイデア/コードをベースにした、**ESP32-S3 (N16R8 UNO 向け)** 用の DNS 広告ブロッカーです。

日本語の詳細ドキュメントは未整備です。セットアップ手順・使い方は [README.md](README.md) を参照してください。

## クイックスタート

```bash
cp src/secrets.example.h src/secrets.h
# src/secrets.h を編集（WEB_USER/WEB_PASS/OTA_PASS は必ず変更）

python3 tools/build_blocklist.py data/blocklist.bin
pio run -e s3ab -t upload
pio run -e s3ab -t uploadfs
pio device monitor
```

- ダッシュボード: `http://s3ab.local`
- WiFi 未設定時のセットアップ AP: `s3ab-XXXX`
- OTA (WiFi経由): `pio run -e s3ab -t upload --upload-port s3ab.local --upload-protocol espota`
