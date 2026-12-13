[[Home]] > [[SWF 形式|Format]]

# SWF 形式

Flash の SWF ファイルの中身がどう並んでいるかを、段階を追って説明します。
はじめての人は「レベル 1」から、形式を知っていて IO_SWF で読みたい人は「レベル 3」から読んでください。
SWF はタグの種類が 60 以上あって大きいので、このページでは全体の構造、タグの形、よく使うタグとレコードに絞ります。個々のタグの細かいフィールドは仕様書 (ページの最後) を見てください。
IO_SWF での扱いは [[設計|Design]]、タグの一覧は [[対応タグ|Tags]]、使い方は [ライブラリとして使う](https://github.com/yoya/IO_SWF/wiki/API) にあります。

| レベル | 対象 | 内容 |
|---|---|---|
| 1. 入門 | Flash を見たことがある人 | SWF とは何か、全体の形 |
| 2. 基礎 | バイナリを読んでみたい人 | ヘッダとタグ、エンディアンとビット、実際のバイト列 |
| 3. 詳細 | パーサを書く・直す人 | ヘッダ、タグヘッダ、主なタグ、主なレコード (RECT、MATRIX、図形、アクション) |
| 4. 実務 | 実際のファイルを扱う人 | 読み方、版の違い、圧縮、落とし穴、安全、道具 |

例に使う `sample.swf` は、swftools の `swfc` で作った 97 バイトの SWF 6 のファイルです (zlib で圧縮)。200×100 ピクセルの画面に、青い四角 (100×50) を 1 つ置いています。
アクションの例には、同じく `swfc` で作った SWF 4 の `action.swf` (`stop();` だけ) を使います。

# レベル 1: 入門

## SWF とは

SWF は、Flash Player で動くアニメーションやゲーム、広告などのファイルです。FutureSplash Animator を Macromedia が買って「Flash」として売り出し、2005 年に Macromedia ごと Adobe に移りました。
図形 (ベクタ)、画像、音、動画、文字、スクリプト (ActionScript) をまとめて 1 つのファイルに入れ、時間に沿って (フレームごとに) 表示します。
日本では携帯電話向けの Flash Lite でも広く使われました。IO_SWF はおもに Flash Lite 1.x/2.x を対象にしています。

Flash Player は 2020 年で終わりましたが、SWF の中身を取り出したり、Ruffle などの互換プレイヤーで動かしたりする用途は残っています。

## 全体の形

SWF は、ヘッダの後に「タグ」が並ぶ形です。タグは「種類 (タグコード) と長さ」の後に中身が続くので、知らない種類のタグは長さだけ見て飛ばせます。

![SWF ファイルの全体像](https://raw.githubusercontent.com/wiki/yoya/IO_SWF/images/swf-overview.svg)

- **ヘッダ**: シグネチャ (`FWS` `CWS` `ZWS`)、版、ファイル長、画面の大きさ、フレームレート、フレーム数。`CWS` と `ZWS` では、先頭の 8 バイトの後ろが全部圧縮されています。
- **定義タグ**: 図形、画像、フォント、音などを、キャラクタ ID という番号を付けて「辞書」に登録します。登録しただけでは表示されません。
- **制御タグ**: 辞書の ID を「深さ」(重なりの順番) に置いたり、動かしたり、消したりします。`ShowFrame` で 1 フレームを表示し、`End` で終わります。
- **ムービークリップ**: `DefineSprite` の中にもう 1 つのタグの列があり、入れ子のタイムラインになります。

# レベル 2: 基礎

## 数はリトルエンディアン、ビットは上位から

SWF のバイト単位の整数は、下の桁のバイトが先に来ます (リトルエンディアン)。たとえば `61 00 00 00` は 0x61 = 97 です。
一方、RECT や MATRIX などのレコードは、値をビット単位で詰めて書きます。このときはバイトの上位ビットから順に使います。レコードの終わりでは、次のバイト境界まで 0 で埋めます。
座標の単位は twip (1/20 ピクセル) です。

## 実際のバイト列

`sample.swf` の先頭はこうなっています。

```
00000000: 4357 5306 6100 0000 78da cb60 9077 6060  CWS.a...x..`.w``
```

`CWS` なので、9 バイト目からは zlib で圧縮されています (`78 da` は zlib のヘッダ)。
展開して、シグネチャを `FWS` にすると、こうなります (IO_SWF の `sample/swfcompress.php -d` でも同じことができます)。

```
00000000: 4657 5306 6100 0000 6800 1f40 0003 e800  FWS.a...h..@....
00000010: 000c 0100 4302 ffff ff24 0801 0060 003e  ....C....$...`.>
00000020: 8000 1f40 0100 0000 ffff 0100 00ff 0000  ...@............
00000030: ff11 2c1f 43e8 72be 8e88 30e5 8300 0005  ..,.C.r...0.....
00000040: 0a01 0062 3100 070e 0100 0100 6231 008c  ...b1.......b1..
00000050: 0626 0100 0100 14c8 3200 6231 0040 0000  .&......2.b1.@..
00000060: 00                                       .
```

- 0〜7 バイト目: `FWS`、版 `06`、ファイル長 `61 00 00 00` (97)。
- 8〜15 バイト目: 画面の大きさ (RECT)。ビット単位で詰めてあります (レベル 3)。
- 16〜19 バイト目: フレームレート `00 0c` (12)、フレーム数 `01 00` (1)。
- 20 バイト目から: タグの列。最初の `43 02` は、リトルエンディアンで 0x0243 で、上位 10 ビットがタグコード 9 (SetBackgroundColor)、下位 6 ビットが長さ 3 です。続く `ff ff ff` が白です。
- 次の `24 08` (0x0824) は、タグコード 32 (DefineShape3)、長さ 36 です。

## IO_SWF で見る

`sample/swfdump.php` は、ヘッダとタグを順に表示します ([サンプル一覧](https://github.com/yoya/IO_SWF/wiki/Samples))。

```
% php sample/swfdump.php -f sample.swf
Signature: CWS
Version: 6
FileLength: 97
FrameSize: Xmin: 0 Xmax: 200 Ymin: 0 Ymax: 100
FrameRate: 12
FrameCount: 1
Tags:
Code: 9(SetBackgroundColor)  Length: 3
    Color: #ffffff
Code: 32(DefineShape3)  Length: 36
    ShapeId: 1
    ShapeBounds: Xmin: 0 Xmax: 100 Ymin: 0 Ymax: 50
    FillStyles:
        [1] solid fill: #0000ff(ff)
    LineStyles:
        [1] Width:0  Color: #ff0000(ff)  
    ShapeRecords:
    ChangeStyle: MoveTo: (0, 0) State: 0 1 0 1 1
            FillStyle: 1|0  LineStyle: 1
    StraightEdge: MoveTo: (100, 0)
    StraightEdge: MoveTo: (100, 50)
    StraightEdge: MoveTo: (0, 50)
    StraightEdge: MoveTo: (0, 0)
    EndOfShape
Code: 40(unknown)  Length: 5
Code: 56(ExportAssets)  Length: 7
	Assets (count:1)
	[0] Tag: 1  Name: b1
Code: 26(PlaceObject2)  Length: 12
    Flags: 26  Move: false
    Depth: 1
    CharacterId: 1
    Matrix:
        | 1.000 0.000 |  20.00
        | 0.000 1.000 |  20.00
    Name: b1
Code: 1(ShowFrame)  Length: 0 (FrameNum=0)
Code: 0(End)  Length: 0
```

- 座標はピクセルに直して (twip を 20 で割って) 表示します。図形の辺は、差分を足し上げた位置で表示します。
- タグコード 40 は swftools が付ける NameCharacter で、仕様書 v19 には無いので `unknown` と出ます。中身はバイト列のまま残ります。
- `Flags: 26` は 16 進です (0x26)。

# レベル 3: 詳細

## ヘッダ

![SWF ヘッダのバイト配置](https://raw.githubusercontent.com/wiki/yoya/IO_SWF/images/swf-header.svg)

| 位置 | 大きさ | 内容 | IO_SWF のキー (`_headers`) |
|---|---|---|---|
| 0 | 3 | シグネチャ: `FWS` (無圧縮)、`CWS` (zlib、SWF 6 以降)、`ZWS` (LZMA、SWF 13 以降) | `Signature` |
| 3 | 1 | 版 (SWF 6 なら 0x06。文字の `6` ではない) | `Version` |
| 4 | 4 | FileLength: ファイル全体の長さ (圧縮したファイルでは展開後の長さ) | `FileLength` |
| 8 | 可変 | FrameSize: 画面の大きさ (RECT、twip)。Xmin と Ymin は 0 | `FrameSize` (`Xmin` `Xmax` `Ymin` `Ymax`) |
| | 2 | FrameRate: フレームレート (8.8 の固定小数点) | `FrameRate` (256 倍の値のまま) |
| | 2 | FrameCount: フレーム数 | `FrameCount` |

`CWS` と `ZWS` では、8 バイト目 (FileLength の後) からファイルの最後までが圧縮されています。

## タグヘッダ

![タグヘッダの配置](https://raw.githubusercontent.com/wiki/yoya/IO_SWF/images/swf-tag-header.svg)

| 形式 | 大きさ | 内容 |
|---|---|---|
| 短い形式 | 2 | UI16 の上位 10 ビットがタグコード、下位 6 ビットが長さ (0〜62) |
| 長い形式 | 2 + 4 | 長さの 6 ビットを 0x3F にし、続く UI32 に長さを入れる |

UI16 として読んでからビットを分けます。ファイルのバイト列をそのままビットで区切ると、リトルエンディアンのせいで値が変わります。
IO_SWF では `IO_SWF_Tag` の `code` がタグコード、`content` が中身のバイト列です ([[設計|Design]] の「データの持ち方」)。

## 主なタグ

| コード | 名前 | 種類 | 版 | 内容 |
|---:|---|---|---:|---|
| 0 | End | 制御 | 1 | タグの列の終わり |
| 1 | ShowFrame | 制御 | 1 | 今の表示リストを 1 フレーム表示する |
| 2, 22, 32, 83 | DefineShape, 2, 3, 4 | 定義 | 1, 2, 3, 8 | 図形。番号が上がると色の透明度や線の種類が増える |
| 4, 26, 70 | PlaceObject, 2, 3 | 制御 | 1, 3, 8 | キャラクタを深さに置く・動かす |
| 5, 28 | RemoveObject, 2 | 制御 | 1, 3 | 深さからキャラクタを外す |
| 6, 21, 35, 90 | DefineBits, JPEG2, JPEG3, JPEG4 | 定義 | 1, 2, 3, 10 | JPEG 画像 (3 以降はアルファ付き) |
| 20, 36 | DefineBitsLossless, 2 | 定義 | 2, 3 | zlib で圧縮したビットマップ (2 はアルファ付き) |
| 9 | SetBackgroundColor | 制御 | 1 | 背景色 |
| 10, 48, 75, 91 | DefineFont, 2, 3, 4 | 定義 | 1, 3, 8, 10 | フォント |
| 11, 33, 37 | DefineText, 2, DefineEditText | 定義 | 1, 3, 4 | 文字 |
| 12, 59 | DoAction, DoInitAction | アクション | 3, 6 | AS1/AS2 のアクション (バイトコード) |
| 14, 15, 18, 19 | DefineSound, StartSound, SoundStreamHead, SoundStreamBlock | 定義・制御 | 1 | 音 |
| 39 | DefineSprite | 定義 | 3 | ムービークリップ (中にタグの列を持つ) |
| 43 | FrameLabel | 制御 | 3 | フレームの名前 |
| 69 | FileAttributes | 制御 | 8 | ファイルの属性 (AS3 か、ネットワークを使うかなど)。SWF 8 以降は最初のタグ |
| 82 | DoABC | アクション | 9 | AS3 のバイトコード (ABC) |

版は、そのタグが使えるようになった SWF の版です (IO_SWF のタグ表の値。[[対応タグ|Tags]] に全部あります)。

## RECT と MATRIX

RECT (矩形) は、ビット数 5 ビットの後に、Xmin、Xmax、Ymin、Ymax をそのビット数の符号付き整数で並べます (ヘッダの図)。

MATRIX (変換行列) は、拡大縮小、回転、平行移動を持ちます。どれもビット数を持ち、拡大縮小と回転は 16.16 の固定小数点、平行移動は twip の整数です。

![MATRIX のビット配置](https://raw.githubusercontent.com/wiki/yoya/IO_SWF/images/swf-matrix.svg)

| フィールド | 型 | 内容 |
|---|---|---|
| HasScale | 1 ビット | 1 なら次の 3 つがある |
| NScaleBits, ScaleX, ScaleY | 5 ビット, FB, FB | 拡大縮小 |
| HasRotate | 1 ビット | 1 なら次の 3 つがある |
| NRotateBits, RotateSkew0, RotateSkew1 | 5 ビット, FB, FB | 回転と傾き |
| NTranslateBits, TranslateX, TranslateY | 5 ビット, SB, SB | 平行移動 (twip) |

FB はビット単位の固定小数点、SB はビット単位の符号付き整数です。

## そのほかのレコード

| レコード | 形 |
|---|---|
| RGB / RGBA / ARGB | 1 バイトずつの色 (RGBA は最後、ARGB は最初にアルファ) |
| CXFORM / CXFORMWITHALPHA | 色の変換 (掛ける値と足す値)。ビット単位 |
| STRING | 0 で終わる文字列。SWF 6 以降は UTF-8、SWF 5 以前は ANSI か Shift_JIS (再生する環境で決まる) |

## 図形 (DefineShape)

DefineShape の中身は、図形の ID (UI16)、外接矩形 (RECT)、そして SHAPEWITHSTYLE です。
SHAPEWITHSTYLE は、塗りのスタイルの配列、線のスタイルの配列、それを指す番号のビット数 (4 ビット × 2)、そして図形のレコードの列でできています。

図形のレコードは、先頭のビットで 2 つに分かれ、全部ビット単位で詰めて書きます。

| 先頭 | 次 | レコード | 内容 |
|---|---|---|---|
| 0 | 5 ビットが全部 0 | EndShapeRecord | 図形の終わり |
| 0 | 5 ビットのどれかが 1 | StyleChangeRecord | 移動 (MoveTo)、塗りと線のスタイルの切り替え、新しいスタイルの配列 |
| 1 | 1 | StraightEdgeRecord | 直線。今の位置からの差分 (水平・垂直だけなら片方を省く) |
| 1 | 0 | CurvedEdgeRecord | 2 次ベジエ曲線。制御点と終点を差分で持つ |

- StyleChangeRecord の 5 ビットは、上位から StateNewStyles、StateLineStyle、StateFillStyle1、StateFillStyle0、StateMoveTo です。IO_SWF のダンプの `State: 0 1 0 1 1` はこの順です。
- MoveTo の位置は図形の原点からの値ですが、辺の差分は今の位置からの値です。
- 辺のビット数は「実際のビット数 − 2」で書きます。
- 塗りは FillStyle0 と FillStyle1 の 2 つがあり、辺の左右の塗りを表します。

## 置く (PlaceObject2)

PlaceObject2 は、先頭の 8 ビットのフラグで、後ろにどのフィールドがあるかを決めます。

| ビット | フラグ | あるときに続くもの |
|---|---|---|
| 7 | HasClipActions | ClipActions (SWF 5 以降、スプライトだけ) |
| 6 | HasClipDepth | ClipDepth (UI16) |
| 5 | HasName | Name (STRING) |
| 4 | HasRatio | Ratio (UI16、モーフの進み具合) |
| 3 | HasColorTransform | ColorTransform (CXFORMWITHALPHA) |
| 2 | HasMatrix | Matrix (MATRIX) |
| 1 | HasCharacter | CharacterId (UI16) |
| 0 | Move | 既にあるキャラクタを変える |

フラグの後に Depth (UI16) が必ずあり、その後にフラグの立ったものが上の表の下から順 (CharacterId、Matrix、ColorTransform、Ratio、Name、ClipDepth、ClipActions) に続きます。
`sample.swf` のフラグ 0x26 は HasName、HasMatrix、HasCharacter で、ID 1 を深さ 1 に、名前 `b1` で置いています。

Move と HasCharacter の組み合わせで意味が変わります。

| Move | HasCharacter | 意味 |
|---|---|---|
| 0 | 1 | 新しいキャラクタを置く |
| 1 | 0 | その深さのキャラクタを変える (動かすなど) |
| 1 | 1 | その深さのキャラクタを外して、新しいキャラクタを置く |

## アクション (DoAction)

DoAction の中身は、アクションのレコードの列で、コード 0 で終わります。アクションは、そのフレームの ShowFrame のところで実行されます。

| フィールド | 型 | 内容 |
|---|---|---|
| ActionCode | UI8 | アクションの番号 |
| Length | UI16 (ActionCode が 0x80 以上のときだけ) | 続くデータの長さ |
| データ | Length バイト | 引数 |

`action.swf` の DoAction は `02 03 07 00` です。タグヘッダ 0x0302 (コード 12、長さ 2) の後に、ActionStop (0x07) と終わり (0x00) が続きます。

```
% php sample/swfdump.php -f action.swf
(略)
Code: 12(DoAction)  Length: 2
    Actions:
  0000 [0] Stop(Code:0x07)
  0001 [1] End(Code:0x00)
  0002
(略)
```

AS3 (SWF 9 以降) のスクリプトは、DoAction ではなく DoABC に、まったく別の形式 (AVM2 のバイトコード) で入ります。IO_SWF での扱いは [[AS3toAS1]] と [[ActionScript]] にあります。

# レベル 4: 実務

## 読み方

1. 先頭 3 バイトでシグネチャを見て、`CWS` なら 8 バイト目から zlib で、`ZWS` なら LZMA で展開します。
2. RECT を読み、バイト境界に揃えてから、FrameRate と FrameCount を読みます。
3. タグヘッダを読み、長さの分だけ中身を取ります。知らないタグは飛ばします。
4. `End` (コード 0) まで繰り返します。DefineSprite の中も同じ形のタグの列です。

IO_SWF はこの順に読み、各タグの中身はバイト列のまま持ちます。中身は必要になったときに解釈します ([[設計|Design]] の「遅延解釈」)。

## 版の違い

| 版 | 主な変化 |
|---|---|
| SWF 3 | PlaceObject2、DefineSprite、DoAction |
| SWF 5 | ActionScript (AS1) のアクションが増える。ClipActions |
| SWF 6 | zlib 圧縮 (`CWS`)。文字列が UTF-8 に |
| SWF 8 | FileAttributes が必須。PlaceObject3 (フィルタ、ブレンド)、DefineShape4、DefineFont3 |
| SWF 9 | AS3 (DoABC、SymbolClass) |
| SWF 10 | DefineBitsJPEG4、DefineFont4 |
| SWF 13 | LZMA 圧縮 (`ZWS`) |

新しいタグを古い版に変えるときの扱いは [[swfdowngrade.php]] にあります。

## よくある落とし穴・互換性

- **タグヘッダのビット**: 2 バイトを UI16 として読んでからビットを分けます。
- **ビット単位のレコードの後は境界に揃える**: RECT や MATRIX の後は、次のバイト境界から読みます。IO_SWF では IO_Bit の `byteAlign()` で揃えます。
- **FileLength を信じすぎない**: 実際のファイルの長さや展開後の長さと合わないファイルもあります。
- **長い形式のタグ**: 短く書ける長さを長い形式で書いたファイルもあります。DefineBits 系と SoundStreamBlock は常に長い形式で書く決まりです。
- **文字コード**: SWF 5 以前の文字列は ANSI か Shift_JIS で、どちらかはファイルからは分かりません。IO_SWF は SWF 5 以前のダンプで Shift_JIS とみなして表示します。
- **作り直すとバイト列が変わる**: ビット数の決め方は自由なので、同じ内容でもバイト列は 1 通りではありません。IO_SWF は作り直したタグのビット数を最小に詰めます。

## 安全

SWF は、Flash Player の脆弱性を突く攻撃に長く使われました。SWF を読むプログラムでは、次の点に気を付けます。

- **展開後の大きさ**: `CWS` や `ZWS` は、小さなファイルが巨大なデータに展開されることがあります。FileLength を上限の目安にし、展開しながら大きさを確かめます。
- **長さとビット数**: タグの長さ、配列の個数、ビット数 (5 ビットで最大 31) を、残りのデータと照らしてから読みます。
- **中のデータ**: JPEG、ビットマップ、音、動画は、それぞれのデコーダに渡ります。デコーダの脆弱性を突くデータのことがあります。
- **スクリプト**: アクションや ABC は、読むだけなら安全ですが、実行するとネットワークやファイルに触れます。

## 道具

| 道具 | 使い方 |
|---|---|
| `php sample/swfdump.php -f file.swf` | IO_SWF でヘッダと全タグを出す |
| `php sample/swfcompress.php -d -f file.swf` | `CWS` を展開して `FWS` にする (IO_SWF) |
| `swfdump file.swf` | タグの一覧 (swftools) |
| `swfextract file.swf` | 画像や音を取り出す (swftools) |
| `swfc file.sc` | 簡単な記述から SWF を作る (swftools) |
| JPEXS Free Flash Decompiler | 中身を一覧し、ActionScript を逆コンパイルする |
| Ruffle | SWF の互換プレイヤー |

## IO_SWF でどこまで読めるか

- `FWS` と `CWS` は読めます。`ZWS` (LZMA) は読めず、例外になります。
- 仕様書 v19 のタグはおおむね解釈し、編集して書き戻せます。解釈しないタグもバイト列のまま書き戻します。
- PlaceObject3 の一部のフラグなど、解釈しないものがあります。

詳しくは [既知の制限](https://github.com/yoya/IO_SWF/wiki/Known-Issues) と [[設計|Design]] の「対応フォーマット」にあります。

## DefineSprite のフレーム数とルートのフレーム数

`sprite.swf` のルートは 2 フレームですが、character ID 4 の DefineSprite は 3 フレームを宣言しています。DefineSprite の中の ShowFrame は、そのスプライト自身の制御タグの列を区切るものです。そのため、ファイルの中の ShowFrame を入れ子まで含めて数えても、ルートの FrameCount とは合いません。

ルートの 1 フレーム目では ID 4 を depth 1 に置きます。2 フレーム目では同じ depth に Move フラグ付きの PlaceObject2 を使い、character ID を指定し直さずに matrix だけを変えます。ID は辞書に登録した定義の番号、depth はタイムラインの上の置き場所の番号です。この 2 つが別の番号なので、同じ ID のインスタンスをいくつも置けます。

```mermaid
flowchart TD
A["辞書の ID 4"] --> B["子タイムライン 3 フレーム"]
A --> C["ルートの depth 1 に配置"]
C --> D["ルート第 2 フレームで matrix 更新"]
```

[テストデータ生成コード](https://github.com/yoya/IO_SWF/blob/master/tests/data/make.php) · [テストの期待値](https://github.com/yoya/IO_SWF/blob/master/tests/run.php)

## 仕様

- [SWF File Format Specification Version 19](https://yoya.github.io/Flash/Adobe%2Fswf-file-format-spec-v19.pdf) (Adobe、2012 年。タグとレコードの全フィールドはここ)
- ActionScript Virtual Machine 2 (AVM2) Overview (Adobe。DoABC の中身)
- [How to read SWF](https://www.slideshare.net/yoyayoya1/how-to-read-swf) (スライド)
