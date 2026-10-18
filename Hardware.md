# ハードウェア

| 項目 | 内容 |
| --- | --- |
| ボード | Sunton ESP32-8048S050C（カラーバー、GT911 の ID "911"、タッチで確認済み） |
| モジュール | ESP32-S3-WROOM-1、16 MB flash、8 MB PSRAM（chip rev v0.2） |
| LCD | 800×480 RGB565、PCLK 14 MHz（#5。ベンダー設定は 16 MHz） |
| タッチ | GT911 静電容量式 |
| USB | CH340 USB-UART（UART0、GPIO43/44）。ネイティブ USB はコネクタに出ていない |
| アンテナ | PCB アンテナのみ |

ピン配置は `main/board.h` にある。

## LCD の注意点

- PCLK を 12 MHz（約 29 Hz）まで下げると、パネルが信号を失って白・赤・青・緑のテストパターンを表示する
- バウンスバッファは必須。GDMA が PSRAM を直接読むと、CPU の PSRAM アクセスに帯域を取られて画像が横にずれる

## WSL からの接続

Windows 側で `usbipd attach --wsl --busid <id>` を実行すると `/dev/ttyUSB0` が見える。

- USB/IP 経由の CH340 は約 230 kbaud を超えるとバイトを落とす（460800 で確認）。書き込みは 115200 で行う
- 工場出荷時のフラッシュダンプはローカルの `backup/` にある（git 管理外）。復元方法は README を参照
