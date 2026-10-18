# esp32s3_sdr_hmi Wiki

ESP32-S3 の 5" HMI ボード（Sunton ESP32-8048S050C）だけで動く、受信専用の 2.4 GHz スペクトラムアナライザ。

- ビルド手順・測定結果・ファイル構成 → [README（日本語）](https://github.com/Nero-198/esp32s3_sdr_hmi/blob/main/README.ja.md)
- 進捗 → [Milestones](https://github.com/Nero-198/esp32s3_sdr_hmi/milestones)

## ページ

- [[設計方針|Design]]: 何を作るか、何を作らないか、その理由
- [[ハードウェア|Hardware]]: ボード、配線、WSL からの接続
- [[RF メモ|RF-Notes]]: ESP-SDR の受信特性で分かったこと
- [[開発の進め方|Workflow]]: Issue、マイルストーン、Claude との作業の流れ

## 現在地

| マイルストーン | 状態 |
| --- | --- |
| v0.1 MVP | 完了（2026-10-15、~19.5 fps） |
| v0.2 性能・安定化 | 進行中（#5 三重バッファ化で ~22.5 fps を確認中） |
| v0.3 機能拡張 | 候補の洗い出しのみ |
