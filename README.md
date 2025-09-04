# Blink

## 概要
このリポジトリは、Arduino用の基本的なLED点滅プログラム「Blink」を収録しています。Arduinoボード上のLED（通常はLED_BUILTINピン）を1秒間隔で点灯・消灯を繰り返します。

## 制御ロジック
- `setup()`関数でLED_BUILTINピンを出力モードに設定します。
- `loop()`関数でLED_BUILTINピンをHIGH（点灯）にし、1秒待機後LOW（消灯）にして再度1秒待機します。
- この処理を無限に繰り返します。

## ボール位置の推定
本プログラムではボール位置の推定は行っていません。

## ファイル構成
- `Blink.ino` : LED点滅の制御ロジックを記述したArduinoスケッチファイル

## 使用方法
1. Arduino IDEで`Blink.ino`を開きます。
2. 対応するArduinoボードに書き込みます。
3. ボード上のLEDが1秒ごとに点滅します。

## 参考
- [Arduino公式チュートリアル](http://www.arduino.cc/en/Tutorial/Blink)

---

### コミット文（三行）
- Arduino用LED点滅サンプル（Blink）追加
- LED_BUILTINピンを1秒間隔でON/OFF制御
- サンプルコードとREADMEを作成

---

### 推奨リポジトリ名
**arduino-blink-sample**
