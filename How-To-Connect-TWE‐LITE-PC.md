## 接続に際して

接続/プログラムの書き込みには TWELITE R が必須。<br>
PCのTX/RXをTWE-LITEに接続してもプログラムの書き込みはおろか、TWE-LITEの検出/認識も不可能であるため、注意する。

**各TWELITE Rのバージョン別サイトへ**

[TWELITE R](https://mono-wireless.com/jp/products/TWE-LITE-R/twelite-r1/index.html)&emsp;
[TWELITE R2](https://mono-wireless.com/jp/products/TWE-LITE-R/index.html)&emsp;
[TWELITE R3](https://mono-wireless.com/jp/products/twelite-r/index.html)

## 接続の手順

TWE-LITEを接続するときは、必ず以下の手順を守ってPCとの接続を行うこと。

1. TWE-LITE R の PRG ボタンを**押下し続ける**
2. TWE-LITE の**電源を切ったまま** TWELITE R に接続する
3. TWE-LITE の電源を入れる
4. TWELITE R の PRG ボタンを放す
5. PCのアプリ側で接続を試みる（接続できない場合は 1. から再度試してみる）

> プログラム書き込み時には PRG ピンがGNDに落ちている必要がある<br>
> PRG ボタンは PRG ピンをGNDに落とすためのボタン

## 接続時の注意

* TWE-LITE は3.3V駆動マイコンであるため、**PCの電源をそのまま TWE-LITE の電源として供給してはならない**<br>（PCのUSB端子は5.0Vを電源電圧として出力しているため）
* インタラクティブモードに入れない時は、あらかじめ TWELITE R の **RST ボタンを1度押下**してから再度接続を試みる
* TWELITE R と TWE-LITE は **TXどうし、RXどうし** を接続すること（通常はTX-RX/RX-TXで接続する/実機にて動作確認済み）