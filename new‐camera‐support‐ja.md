Tethrはオープンソースプロジェクトです。お使いのカメラをサポートさせるには、自分でコードを書いてプルリクエストを送るか、誰かに依頼するかのいずれかの方法があります。

# 自分でコードを書く

もしあなたが開発者であれば、自分で新しいカメラをサポートするためのコードを書くのが最も早い方法です。特にこのテキストを読んでくださっている日本語話者であるあなたは、SonyやCanon、NikonやSigmaといった国産ベンダーのための実装をするにはうってつけかもしれません。なぜなら、カメラのSDKやAPIのドキュメントはまず日本語で書かれていることが多いため、英語のドキュメントよりも自然で読みやすいからです。

Tethrは以下の技術スタックによって成り立っています。

- [WebUSB API](https://developer.mozilla.org/en-US/docs/Web/API/WebUSB_API): USBデバイスをブラウザから制御するためのAPI
- [Picture Transfer Protocol](http://www.staroceans.org/documents/usb_still_img10.pdf) (PTP): デジタルカメラを制御したり、画像を取得するためのプロトコル

**WebUSB**は、USB接続されたデバイスに対し、バイトバッファの送受信などより低レイヤーな通信機能を提供しています。しかしセキュリティの観点から、現時点では[限られたブラウザでのみサポート](https://caniuse.com/webusb)されています。

**PTP**は2000年代に標準化された通信プロトコルで、そのUSB実装がTethrでは使用されています。しかしながら多くのベンダーはPTPに対して独自の拡張を行なっているため、カメラごとに追加の実装が必要となります。新しいカメラのサポートをするということは、主にそうした拡張に対応するコードを書くことを意味します。[gPhoto2](http://www.gphoto.org/)といったテザー撮影のためのCLIや、[Capture One](https://www.captureone.com/)、[Dragonframe](https://www.dragonframe.com/)といった撮影アプリの内部では、様々なカメラに対応するための個別的な実装が行われています。

## Tethrのクラス階層

Tethrは、USB接続されたカメラに限らず、Webカメラや将来的には無線越しのカメラにも対応するように設計されているため、このようなクラス階層を持っています。

- [Tethr](./src/Tethr.ts): カメラオブジェクトを表現抽象クラス。全ての設定やオペレーションに `'unsupported'`（非サポート）を返す
  - [TethrWebcam](./src/TethrWebcam.ts): Webカメラ
  - [TethrPTPUSB](./src/TethrPTPUSB/TethrPTPUSB.ts): USB接続されたPTPカメラ

恐らくあなたが追加したいであろうカメラは `TethrPTPUSB`のサブクラスとして実装することになります。

## 実装の手順

リポジトリをforkし、以下の手順に従ってサポートコードの実装を行ってください。デバッグのためのデモ画面は、`yarn dev`で起動できます。

1. [TethrPTPUSB](./src/TethrPTPUSB/TethrPTPUSB.ts)を継承したサブクラスを作成し、 `src/TethrPTPUSB/Tethr{YourCamera}.ts` というファイル名で保存します。
2. 新しいクラスのメゾッドを独自拡張に従ってオーバーライドします。
   - 例: `open`, `close`, `set{ConfigName}`, `get{ConfigName}Desc`
   - `get{ConfigName}`は、`get{ConfigName}Desc`を元に既に実装されているため、オーバーライドする必要はありません。
   - カメラとの通信には多くの場合、PTP規格に準じた通信機能を提供する [`this.device: PTPDevice`](/src/PTPDevice.ts) メンバを使用します。より低レイヤーな通信のために　[`this.device.usb: USBDevice`](/src/USBDevice.ts)　にアクセスすることもできます。
3. [`getVendorSpecificPTPUSBClass`](./src/TethrPTPUSB/getVendorSpecificPTPUSB.ts) に、新しいカメラを検出し対応するサブクラスを返すコードを追加します。

## どうUSBプロトコルをリバースエンジニアリングするか

多くのカメラのSDKは、WindowsやmacOSで読み込むことのできるダイナミックライブラリとして提供されているため、JavaScriptで動作させるために必要な、バイト列の構造といった情報はリバースエンジニアリングによって得る必要があります。そのためには次のような方法があります。

### 公式SDKを解読する

SDKに含まれているドキュメントやライブラリのヘッダーから、独自のOpCodeやEvenCode、DevicePropCodeを推測することが出来ます。たとえば、以下はPanasonic製LUMIXのSDKのヘッダーですが、ここからシャッタースピードのDevicePropCodeが`0x02000030`であることが読み取れます。

```cpp
enum Lmx_event_id : UINT32 {
  // Event/Callback registration ID:ISO information
  LMX_DEF_LIB_EVENT_ID_ISO = 0x02000020,
  // Event/Callback registration ID:ShutterSpeed information
  LMX_DEF_LIB_EVENT_ID_SHUTTER = 0x02000030,
  // Event/Callback registration ID:Apertuer information
  LMX_DEF_LIB_EVENT_ID_APERTURE = 0x02000040,
  // Event/Callback registration ID:WhiteBalance information
  LMX_DEF_LIB_EVENT_ID_WHITEBALANCE = 0x02000050,
  // Event/Callback registration ID:Exposure
  LMX_DEF_LIB_EVENT_ID_EXPOSURE = 0x02000060,
};
```

また、SDKに同梱されているサンプルアプリの中には、通信内容をログ表示するものもあります。以下はSigma fpの例ですが、ここから通信に使われているプロトコルを解析することができます。

![image](https://github.com/baku89/tethr/assets/2124392/4d89810b-a2d9-4b0d-8898-6a69dcfa7ad5)


### [libgphoto2](https://github.com/gphoto/libgphoto2)からコードリーディングする

例えば[ptp.h](https://github.com/gphoto/libgphoto2/blob/master/camlibs/ptp2/ptp.h)にはベンダー固有のIDやコードの定数が宣言されています。リポジトリから対応したいカメラ名を検索すると、ヒントとなるような実装が見つかるかもしれません。ただし、参考にする場合はソースコードのライセンスを遵守し、必要な場合は適切に参考にしたソースコードへのURLやアトリビュートをコメントとして加えてください。

### Wiresharkを使う

そのカメラに対応したテザー撮影アプリを操作しながら、[Wireshark]でUSB通信を覗き見する方法方法が、最もローレイヤーかつ確実にパケット解析をすることが出来ます。


起動後、USB通信の解析に必要なモジュールをインストールし、リストからカメラのUSB接続に該当するポート（`XHC20`など）を選択します。次に、フィルターに `_ws.col.info contains "(completed)"`を入力し、青い右矢印で反映させます。行それぞれがカメラとPCの通信を表しています。
 - `URB_BULK out (completed)`: PC → カメラ
 - `URB_BULK in  (completed)`: カメラ → PC

![image](https://github.com/baku89/tethr/assets/2124392/ea96830f-bc32-40f3-a4ba-6769b44103c3)

Hexコードのうち、PTPに関わる部分は、Leftover Capture Data（青色でハイライトされている箇所）となります。[PTPの仕様](./ptp-spec-ja)を参考にしつつ解析してください。

ただしApple Silicon搭載のMacは以下の手順が必要です。

1. リカバリーモードで起動し、SIPを無効にする
2. Wiresharkに表示されているXHCから始まるポートそれぞれに、`sudo ifconfig XHC# up` を実行する


## 誰かに依頼する
