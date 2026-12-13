[[Home]] > [[SWF 形式|Format]]

# SWF 形式

Flash の SWF ファイルの中身がどう並んでいるかを、段階を追って説明します。
はじめての人は「レベル 1」から、形式を知っていて IO_SWF で読みたい人は「レベル 3」から読んでください。
SWF はタグの種類が 60 以上あって大きいので、このページでは全体の構造、タグの形、よく使うタグとレコードを説明し、タグとアクションは番号の一覧だけを載せます。個々のタグの細かいフィールドは仕様書 (ページの最後) を見てください。
IO_SWF での扱いは [[設計|Design]]、タグの一覧は [[対応タグ|Tags]]、使い方は [ライブラリとして使う](https://github.com/yoya/IO_SWF/wiki/API) にあります。

| レベル | 対象 | 内容 |
|---|---|---|
| 1. 入門 | Flash を見たことがある人 | SWF とは何か、全体の形 |
| 2. 基礎 | バイナリを読んでみたい人 | ヘッダとタグ、エンディアンとビット、実際のバイト列 |
| 3. 詳細 | パーサを書く・直す人 | ヘッダ、特別な値、タグヘッダ、主なタグ、タグコードの全一覧 (97 個)、主なレコード (RECT、MATRIX、図形)、アクションとアクションコードの全一覧 (101 個)、ActionPush の型、列挙値 |
| 4. 実務 | 実際のファイルを扱う人 | 読み方、版の違い、ZWS の本当の形、落とし穴、仕様書の誤り・食い違い、IO_SWF のアクション表の違い、安全と脆弱性、道具、うんちく |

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

## 特別な値

| 場所 | 値 | 意味 |
|---|---|---|
| シグネチャ | `46 57 53` / `43 57 53` / `5A 57 53` | `FWS` 無圧縮、`CWS` zlib (SWF 6 以降)、`ZWS` LZMA (SWF 13 以降) |
| 版 | 1 バイトの 2 進数 | `text.swf` は `08` で SWF 8。文字の `8` (`38`) ではない |
| FrameRate | 8.8 の固定小数点 (UI16、リトルエンディアン) | `text.swf` の `80 0c` は 12 + 128/256 = 12.5 fps |
| 座標 | twip | 1/20 ピクセル。RECT の Nbits は 5 ビットなので、1 つの値は 31 ビットまで |
| タグヘッダの長さ | `0x3F` | 長い形式の印。続く UI32 が本当の長さ |
| タグコード 0 | End | タグの列の終わり。長さは 0 |
| ActionCode | `0x80` 以上 | 後ろに UI16 の Length が付く。`0x7F` 以下は 1 バイトだけ |
| ActionCode | `0x00` | アクションの列の終わり |
| DefineBits の中身 | `FF D9 FF D8` で始まる | SWF 8 より前の DefineBits 系は、JPEG の前にこの誤ったヘッダが付くことがある |
| BlendMode | 0 と 1 | どちらも normal。15〜255 は予約 |
| LanguageCode | 0 | 言語の指定なし。動きは Flash Player の動く地域に任される |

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

## タグコードの全一覧

![タグコードの使われ方](https://raw.githubusercontent.com/wiki/yoya/IO_SWF/images/swf-tag-map.svg)

仕様書 v19 の付録 B にある 65 個と、仕様書には無く Ruffle (`swf/src/tag_code.rs`) か swftools (`lib/rfxswf.h`) が名前を付けている 14 個、名前の無い 18 個で、全部で 97 行です。

- 版は仕様書の各タグの説明に書かれた、使えるようになった SWF の版です。DoAction のように版が書かれていないタグは「(記載なし)」にしました。上の「主なタグ」の版は IO_SWF のタグ表の値で、DoAction の 3 などはここから来ています。
- IO_SWF の列は `IO_SWF_Tag::$tagMap` の中身です。「解釈する」はクラスがあって中身を読むもの、「名前だけ」は表に名前はあるがクラスが無いもの、「名前なし」は表に無いものです。どれもバイト列のまま書き戻せます。
- 長い形式のタグヘッダ (`RECORDHEADER (long)`) で書くと仕様書が決めているのは、DefineBits、DefineBitsJPEG2、3、4、DefineBitsLossless、2、SoundStreamBlock の 7 つです。

| コード | 16 進 | 名前 | 種類 | 版 | 内容 | IO_SWF |
|---:|---|---|---|---|---|---|
| 0 | `00` | End | 制御 | 1 | タグの列の終わり。DefineSprite の中にも置く | 解釈する (中身なし) |
| 1 | `01` | ShowFrame | 制御 | 1 | ここまでの表示リストを 1 フレームとして表示する | 解釈する (中身なし) |
| 2 | `02` | DefineShape | 定義 | 1 | 図形 (RGB の塗りと線) | 解釈する |
| 3 | `03` | (仕様に無し) | | | 実装での名前 (swftools: FREECHARACTER) | 生のまま (名前なし) |
| 4 | `04` | PlaceObject | 制御 | 1 | キャラクタを深さに置く (最初の形) | 解釈する |
| 5 | `05` | RemoveObject | 制御 | 1 | キャラクタ ID と深さを指定して外す | 解釈する |
| 6 | `06` | DefineBits | 定義 | 1 | JPEG の画像データ。表 (JPEGTables) は別のタグ | 解釈する |
| 7 | `07` | DefineButton | 定義 | 1 | ボタン (状態ごとのキャラクタとアクション) | 解釈する |
| 8 | `08` | JPEGTables | 定義 | 1 | DefineBits が共通に使う JPEG の量子化表とハフマン表 | 解釈する |
| 9 | `09` | SetBackgroundColor | 制御 | 1 | 背景色 (RGB) | 解釈する |
| 10 | `0A` | DefineFont | 定義 | 1 | グリフの形だけのフォント | 解釈する |
| 11 | `0B` | DefineText | 定義 | 1 | 静的な文字 (RGB) | 解釈する |
| 12 | `0C` | DoAction | アクション | (記載なし) | AVM1 のアクションの列。ShowFrame のときに実行 | 解釈する |
| 13 | `0D` | DefineFontInfo | 定義 | 1 | DefineFont の名前と文字コードの対応 | 解釈する |
| 14 | `0E` | DefineSound | 定義 | 1 | イベント音のデータ | 解釈する |
| 15 | `0F` | StartSound | 制御 | 1 | DefineSound の音を鳴らす・止める | 解釈する |
| 16 | `10` | (未使用) | | | 仕様にも Ruffle・swftools にも名前が無い | 生のまま (名前なし) |
| 17 | `11` | DefineButtonSound | 定義 | 2 | ボタンの状態が変わったときの音 | 解釈する |
| 18 | `12` | SoundStreamHead | 制御 | 1 | ストリーム音の形式 | 解釈する |
| 19 | `13` | SoundStreamBlock | 制御 | 1 | ストリーム音の 1 フレーム分のデータ | 解釈する |
| 20 | `14` | DefineBitsLossless | 定義 | 2 | zlib で圧縮したビットマップ | 解釈する |
| 21 | `15` | DefineBitsJPEG2 | 定義 | 2 | 表を中に持つ JPEG。PNG と、アニメーションしない GIF89a も入れられる | 解釈する |
| 22 | `16` | DefineShape2 | 定義 | 2 | 図形。スタイルを 255 個より多く持てる | 解釈する |
| 23 | `17` | DefineButtonCxform | 定義 | 2 | DefineButton の色変換 | 解釈する |
| 24 | `18` | Protect | 制御 | 2 | オーサリングツールでの読み込みを禁じる印。MD5 crypt のパスワードを入れられる | 解釈する |
| 25 | `19` | (未使用) | | | 仕様にも Ruffle・swftools にも名前が無い | 生のまま (名前なし) |
| 26 | `1A` | PlaceObject2 | 制御 | 3 | 置く・動かす・置き換える。クリップアクションも持てる | 解釈する |
| 27 | `1B` | (未使用) | | | 仕様にも Ruffle・swftools にも名前が無い | 生のまま (名前なし) |
| 28 | `1C` | RemoveObject2 | 制御 | 3 | 深さだけを指定して外す | 解釈する |
| 29 | `1D` | (未使用) | | | 仕様にも Ruffle・swftools にも名前が無い | 生のまま (名前なし) |
| 30 | `1E` | (未使用) | | | 仕様にも Ruffle・swftools にも名前が無い | 生のまま (名前なし) |
| 31 | `1F` | (仕様に無し) | | | 実装での名前 (swftools: FREEALL) | 生のまま (名前なし) |
| 32 | `20` | DefineShape3 | 定義 | 3 | 図形 (RGBA) | 解釈する |
| 33 | `21` | DefineText2 | 定義 | 3 | 静的な文字 (RGBA) | 解釈する |
| 34 | `22` | DefineButton2 | 定義 | 3 | ボタン (色変換を持ち、状態遷移ごとのアクション) | 解釈する |
| 35 | `23` | DefineBitsJPEG3 | 定義 | 3 | JPEG と、zlib で圧縮したアルファ | 解釈する |
| 36 | `24` | DefineBitsLossless2 | 定義 | 3 | アルファ付きのビットマップ | 解釈する |
| 37 | `25` | DefineEditText | 定義 | 4 | テキストフィールド (入力や変数との結び付け) | 解釈する |
| 38 | `26` | (仕様に無し) | | | 実装での名前 (swftools: DEFINEMOVIE) | 生のまま (名前なし) |
| 39 | `27` | DefineSprite | 定義 | 3 | ムービークリップ。中にタグの列を持つ | 解釈する |
| 40 | `28` | (仕様に無し) | | | 実装での名前 (Ruffle: NameCharacter) | 生のまま (名前なし) |
| 41 | `29` | (仕様に無し) | | | 実装での名前 (Ruffle: ProductInfo、swftools: SERIALNUMBER) | 生のまま (名前なし) |
| 42 | `2A` | (仕様に無し) | | | 実装での名前 (swftools: GENERATORTEXT) | 生のまま (名前なし) |
| 43 | `2B` | FrameLabel | 制御 | 3 | フレームの名前 (名前付きアンカーにもできる) | 解釈する |
| 44 | `2C` | (未使用) | | | 仕様にも Ruffle・swftools にも名前が無い | 生のまま (名前なし) |
| 45 | `2D` | SoundStreamHead2 | 制御 | 3 | SoundStreamHead の、形式の制限をなくしたもの | 解釈する |
| 46 | `2E` | DefineMorphShape | 定義 | 3 | 2 つの図形の間を変形するモーフ | 解釈する |
| 47 | `2F` | (未使用) | | | 仕様にも Ruffle・swftools にも名前が無い | 生のまま (名前なし) |
| 48 | `30` | DefineFont2 | 定義 | 3 | グリフ、文字コード、レイアウトをまとめたフォント | 解釈する |
| 49 | `31` | (仕様に無し) | | | 実装での名前 (swftools: TEMPLATECOMMAND) | 生のまま (名前なし) |
| 50 | `32` | (未使用) | | | 仕様にも Ruffle・swftools にも名前が無い | 生のまま (名前なし) |
| 51 | `33` | (仕様に無し) | | | 実装での名前 (swftools: GENERATOR3) | 生のまま (名前なし) |
| 52 | `34` | (仕様に無し) | | | 実装での名前 (swftools: EXTERNALFONT) | 生のまま (名前なし) |
| 53 | `35` | (未使用) | | | 仕様にも Ruffle・swftools にも名前が無い | 生のまま (名前なし) |
| 54 | `36` | (未使用) | | | 仕様にも Ruffle・swftools にも名前が無い | 生のまま (名前なし) |
| 55 | `37` | (未使用) | | | 仕様にも Ruffle・swftools にも名前が無い | 生のまま (名前なし) |
| 56 | `38` | ExportAssets | 制御 | 5 | キャラクタに名前を付けて外に公開する | 解釈する |
| 57 | `39` | ImportAssets | 制御 | 5〜7 | ほかの SWF の公開されたキャラクタを使う | 解釈する |
| 58 | `3A` | EnableDebugger | 制御 | 5 のみ | デバッガを許す (MD5 crypt のパスワード) | 解釈する |
| 59 | `3B` | DoInitAction | アクション | (記載なし) | スプライトの初期化アクション。最初に 1 回だけ実行 | 解釈する |
| 60 | `3C` | DefineVideoStream | 定義 | 6 | 埋め込み動画の形式 | 解釈する |
| 61 | `3D` | VideoFrame | 制御 | 6 | 埋め込み動画の 1 フレーム | 解釈する |
| 62 | `3E` | DefineFontInfo2 | 定義 | 6 | DefineFontInfo に言語コードを足したもの | 解釈する |
| 63 | `3F` | (仕様に無し) | | | 実装での名前 (Ruffle: DebugId、swftools: MX4) | 生のまま (名前なし) |
| 64 | `40` | EnableDebugger2 | 制御 | 6 | SWF 6 以降のデバッガの許可 | 解釈する |
| 65 | `41` | ScriptLimits | 制御 | 7 | 再帰の深さとスクリプトのタイムアウトの上限 | 解釈する |
| 66 | `42` | SetTabIndex | 制御 | 7 | 深さごとのタブ順 | 解釈する |
| 67 | `43` | (未使用) | | | 仕様にも Ruffle・swftools にも名前が無い | 生のまま (名前なし) |
| 68 | `44` | (未使用) | | | 仕様にも Ruffle・swftools にも名前が無い | 生のまま (名前なし) |
| 69 | `45` | FileAttributes | 制御 | 8 | AS3 か、ネットワークを使うかなど。SWF 8 以降は最初のタグ | 解釈する |
| 70 | `46` | PlaceObject3 | 制御 | 8 | フィルタ、ブレンド、キャッシュ、クラス名を持てる PlaceObject | 解釈する |
| 71 | `47` | ImportAssets2 | 制御 | 8 | ImportAssets の SWF 8 以降の形 | 解釈する |
| 72 | `48` | (仕様に無し) | | | 実装での名前 (Ruffle: DoAbc、swftools: RAWABC) | 生のまま (名前なし) |
| 73 | `49` | DefineFontAlignZones | 定義 | 8 | FlashType のグリフの整列ゾーン | 解釈する |
| 74 | `4A` | CSMTextSettings | 定義 | 8 | FlashType の文字のアンチエイリアスの設定 | 解釈する |
| 75 | `4B` | DefineFont3 | 定義 | 8 | 座標を 20 倍の精度で持つフォント | 解釈する |
| 76 | `4C` | SymbolClass | 制御 | (記載なし) | キャラクタ ID と AS3 のクラス名の対応 | 解釈する |
| 77 | `4D` | Metadata | 制御 | 1 | XMP の RDF (XML) で書いたメタデータ | 解釈する |
| 78 | `4E` | DefineScalingGrid | 制御 | 8 | 9 スライスの拡大縮小の格子 | 解釈する |
| 79 | `4F` | (未使用) | | | 仕様にも Ruffle・swftools にも名前が無い | 生のまま (名前なし) |
| 80 | `50` | (未使用) | | | 仕様にも Ruffle・swftools にも名前が無い | 生のまま (名前なし) |
| 81 | `51` | (未使用) | | | 仕様にも Ruffle・swftools にも名前が無い | 生のまま (名前なし) |
| 82 | `52` | DoABC | アクション | (記載なし) | AVM2 のバイトコード (ABC)。フラグと名前が付く | 解釈する |
| 83 | `53` | DefineShape4 | 定義 | 8 | 線の太さの扱いなどを足した図形 | 解釈する |
| 84 | `54` | DefineMorphShape2 | 定義 | 8 | DefineShape4 相当のモーフ | 解釈する |
| 85 | `55` | (未使用) | | | 仕様にも Ruffle・swftools にも名前が無い | 生のまま (名前なし) |
| 86 | `56` | DefineSceneAndFrameLabelData | 制御 | (記載なし) | シーンとフレームラベルの一覧 | 解釈する |
| 87 | `57` | DefineBinaryData | 定義 | (記載なし) | 任意のバイナリ (AS3 の埋め込みデータ) | 解釈する |
| 88 | `58` | DefineFontName | 定義 | 9 | フォントの名前と著作権表示 | 解釈する |
| 89 | `59` | StartSound2 | 制御 | 9 | クラス名で音を鳴らす | 解釈する |
| 90 | `5A` | DefineBitsJPEG4 | 定義 | 10 | DefineBitsJPEG3 にデブロッキングの値を足したもの | 解釈する |
| 91 | `5B` | DefineFont4 | 定義 | 10 | CFF (OpenType) のフォントをそのまま入れる | 解釈する |
| 92 | `5C` | (未使用) | | | 仕様にも Ruffle・swftools にも名前が無い | 生のまま (名前なし) |
| 93 | `5D` | EnableTelemetry | 制御 | (記載なし) | テレメトリ (実行時のプロファイル情報の送信) の詳しい機能を許す。パスワードは SHA-256 | 生のまま (名前なし) |
| 94 | `5E` | (仕様に無し) | | | 実装での名前 (Ruffle: PlaceObject4) | 生のまま (名前なし) |
| 777 | `309` | (仕様に無し) | | | 実装での名前 (swftools: REFLEX) | 生のまま (名前だけ) |
| 778 | `30A` | (仕様に無し) | | | 実装での名前 (swftools: GLYPHNAMES) | 生のまま (名前なし) |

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

## アクションコードの全一覧

仕様書 v19 の「SWF 3 actions」〜「SWF 7 actions」の節にあるアクション 99 個と、終わりの `00`、IO_SWF だけにある `2D` です。版は、そのアクションが載っている節の版です。`0x80` 以上は Length 付きで、引数を持ちます。

| コード | 名前 | 版 | 引数 | 内容 | IO_SWF |
|---|---|---|---|---|---|
| `00` | (終わり) | 3 | なし | アクションの列の終わり | 解釈する |
| `04` | ActionNextFrame | 3 | なし | 次のフレームへ | 解釈する |
| `05` | ActionPreviousFrame | 3 | なし | 前のフレームへ | 解釈する |
| `06` | ActionPlay | 3 | なし | 再生を始める | 解釈する |
| `07` | ActionStop | 3 | なし | 再生を止める | 解釈する |
| `08` | ActionToggleQuality | 3 | なし | 表示品質を切り替える | 解釈する |
| `09` | ActionStopSounds | 3 | なし | すべての音を止める | 解釈する |
| `0A` | ActionAdd | 4 | なし | 足し算 (数として) | 解釈する |
| `0B` | ActionSubtract | 4 | なし | 引き算 | 解釈する |
| `0C` | ActionMultiply | 4 | なし | 掛け算 | 解釈する |
| `0D` | ActionDivide | 4 | なし | 割り算 | 解釈する |
| `0E` | ActionEquals | 4 | なし | 等しいか (数として) | 解釈する |
| `0F` | ActionLess | 4 | なし | 小さいか (数として) | 解釈する |
| `10` | ActionAnd | 4 | なし | 論理積 | 解釈する |
| `11` | ActionOr | 4 | なし | 論理和 | 解釈する |
| `12` | ActionNot | 4 | なし | 論理否定 | 解釈する |
| `13` | ActionStringEquals | 4 | なし | 文字列が等しいか | 解釈する |
| `14` | ActionStringLength | 4 | なし | 文字列の長さ | 解釈する |
| `15` | ActionStringExtract | 4 | なし | 部分文字列 | 解釈する |
| `17` | ActionPop | 4 | なし | スタックから捨てる | 解釈する |
| `18` | ActionToInteger | 4 | なし | 整数にする | 解釈する |
| `1C` | ActionGetVariable | 4 | なし | 変数を読む | 解釈する |
| `1D` | ActionSetVariable | 4 | なし | 変数に書く | 解釈する |
| `20` | ActionSetTarget2 | 4 | なし | 対象をスタックの文字列で切り替える | 解釈する |
| `21` | ActionStringAdd | 4 | なし | 文字列の連結 | 解釈する |
| `22` | ActionGetProperty | 4 | なし | プロパティを読む | 解釈する |
| `23` | ActionSetProperty | 4 | なし | プロパティに書く | 解釈する |
| `24` | ActionCloneSprite | 4 | なし | スプライトを複製 | 解釈する |
| `25` | ActionRemoveSprite | 4 | なし | 複製したスプライトを消す | 解釈する |
| `26` | ActionTrace | 4 | なし | trace の出力 | 解釈する |
| `27` | ActionStartDrag | 4 | なし | ドラッグを始める | 解釈する |
| `28` | ActionEndDrag | 4 | なし | ドラッグを終える | 解釈する |
| `29` | ActionStringLess | 4 | なし | 文字列が小さいか | 解釈する |
| `2A` | ActionThrow | 7 | なし | 例外を投げる | Unknown と表示 |
| `2B` | ActionCastOp | 7 | なし | 型の変換 (キャスト) | Unknown と表示 |
| `2C` | ActionImplementsOp | 7 | なし | インタフェースの実装を宣言 | Unknown と表示 |
| `30` | ActionRandomNumber | 4 | なし | 乱数 | 解釈する |
| `31` | ActionMBStringLength | 4 | なし | 文字列の長さ (マルチバイト) | 解釈する |
| `32` | ActionCharToAscii | 4 | なし | 文字を文字コードに | 解釈する |
| `33` | ActionAsciiToChar | 4 | なし | 文字コードを文字に | 解釈する |
| `34` | ActionGetTime | 4 | なし | 起動からのミリ秒 | 解釈する |
| `35` | ActionMBStringExtract | 4 | なし | 部分文字列 (マルチバイト) | 解釈する |
| `36` | ActionMBCharToAscii | 4 | なし | 文字を文字コードに (マルチバイト) | 解釈する |
| `37` | ActionMBAsciiToChar | 4 | なし | 文字コードを文字に (マルチバイト) | 解釈する |
| `3A` | ActionDelete | 5 | なし | オブジェクトのプロパティを消す | 解釈する |
| `3B` | ActionDelete2 | 5 | なし | 変数を消す | 解釈する |
| `3C` | ActionDefineLocal | 5 | なし | ローカル変数を定義して値を入れる | 解釈する |
| `3D` | ActionCallFunction | 5 | なし | 関数を呼ぶ | 解釈する |
| `3E` | ActionReturn | 5 | なし | 関数から戻る | 解釈する |
| `3F` | ActionModulo | 5 | なし | 剰余 | 解釈する |
| `40` | ActionNewObject | 5 | なし | new でオブジェクトを作る | 解釈する |
| `41` | ActionDefineLocal2 | 5 | なし | ローカル変数を定義する | 解釈する |
| `42` | ActionInitArray | 5 | なし | 配列を作る | 解釈する |
| `43` | ActionInitObject | 5 | なし | オブジェクトを作る | 解釈する |
| `44` | ActionTypeOf | 5 | なし | typeof | 解釈する |
| `45` | ActionTargetPath | 5 | なし | ムービークリップのパス | 解釈する |
| `46` | ActionEnumerate | 5 | なし | for..in の列挙 (名前で) | 解釈する |
| `47` | ActionAdd2 | 5 | なし | 足し算 (ECMA-262 の型変換) | 解釈する |
| `48` | ActionLess2 | 5 | なし | 小さいか (ECMA-262) | 解釈する |
| `49` | ActionEquals2 | 5 | なし | 等しいか (ECMA-262) | 解釈する |
| `4A` | ActionToNumber | 5 | なし | 数にする | 解釈する |
| `4B` | ActionToString | 5 | なし | 文字列にする | 解釈する |
| `4C` | ActionPushDuplicate | 5 | なし | スタックの先頭を複製 | 解釈する |
| `4D` | ActionStackSwap | 5 | なし | 先頭 2 つを入れ替える | 解釈する |
| `4E` | ActionGetMember | 5 | なし | メンバを読む | 解釈する |
| `4F` | ActionSetMember | 5 | なし | メンバに書く | 解釈する |
| `50` | ActionIncrement | 5 | なし | 1 足す | 解釈する |
| `51` | ActionDecrement | 5 | なし | 1 引く | 解釈する |
| `52` | ActionCallMethod | 5 | なし | メソッドを呼ぶ | 解釈する |
| `53` | ActionNewMethod | 5 | なし | new でメソッドを呼ぶ | 解釈する |
| `54` | ActionInstanceOf | 6 | なし | instanceof | 解釈する |
| `55` | ActionEnumerate2 | 6 | なし | for..in の列挙 (オブジェクトで) | 解釈する |
| `60` | ActionBitAnd | 5 | なし | ビット積 | 解釈する |
| `61` | ActionBitOr | 5 | なし | ビット和 | 解釈する |
| `62` | ActionBitXor | 5 | なし | ビット排他的論理和 | 解釈する (表示名 BitXOr) |
| `63` | ActionBitLShift | 5 | なし | 左シフト | 解釈する (表示名 BitShift) |
| `64` | ActionBitRShift | 5 | なし | 符号付き右シフト | 解釈する (表示名 BitURShift) |
| `65` | ActionBitURShift | 5 | なし | 符号なし右シフト | Unknown と表示 |
| `66` | ActionStrictEquals | 6 | なし | 厳密に等しいか (===) | 解釈する |
| `67` | ActionGreater | 6 | なし | 大きいか | 解釈する |
| `68` | ActionStringGreater | 6 | なし | 文字列が大きいか | 解釈する |
| `69` | ActionExtends | 7 | なし | クラスの継承を設定 | Unknown と表示 |
| `81` | ActionGotoFrame | 3 | Length 付き | フレーム番号へ移動 | 解釈する |
| `83` | ActionGetURL | 3 | Length 付き | URL を開く (固定の文字列) | 解釈する |
| `87` | ActionStoreRegister | 5 | Length 付き | スタックの先頭をレジスタに入れる | 解釈する |
| `88` | ActionConstantPool | 5 | Length 付き | 定数プールを定義 | 解釈する |
| `8A` | ActionWaitForFrame | 3 | Length 付き | フレームが読み込まれるまで待つ | 解釈する |
| `8B` | ActionSetTarget | 3 | Length 付き | 対象 (ムービークリップ) を名前で切り替える | 解釈する |
| `8C` | ActionGoToLabel | 3 | Length 付き | ラベルのフレームへ移動 | 解釈する |
| `8D` | ActionWaitForFrame2 | 4 | Length 付き | フレームが読み込まれるまで待つ (スタックで指定) | 解釈する |
| `8E` | ActionDefineFunction2 | 7 | Length 付き | 関数の定義 (レジスタを使う形) | 解釈する |
| `8F` | ActionTry | 7 | Length 付き | try/catch/finally | Unknown と表示 |
| `94` | ActionWith | 5 | Length 付き | with | 解釈する |
| `96` | ActionPush | 4 | Length 付き | 値をスタックに積む | 解釈する |
| `99` | ActionJump | 4 | Length 付き | 無条件の分岐 | 解釈する |
| `9A` | ActionGetURL2 | 4 | Length 付き | URL を開く・変数を読み込む (スタックで指定) | 解釈する |
| `9B` | ActionDefineFunction | 5 | Length 付き | 関数の定義 | 解釈する |
| `9D` | ActionIf | 4 | Length 付き | 条件分岐 | 解釈する |
| `9E` | ActionCall | 4 | Length 付き | フレームのアクションを呼ぶ | 解釈する |
| `9F` | ActionGotoFrame2 | 4 | Length 付き | フレームへ移動 (スタックで指定) | 解釈する |
| `2D` | (仕様に無し) | | なし | IO_SWF のコメントでは Flash Lite の FSCommand2 | 解釈する (表示名 FSCommand2) |

IO_SWF の表には、仕様書と違うところがあります (下のレベル 4 の「IO_SWF のアクション表の違い」)。

## ActionPush の型

ActionPush (`96`) は、型の 1 バイトと値の組をいくつも並べます。

| 型 | 名前 | 値 |
|---|---|---|
| 0 | string | ヌル終端の文字列 |
| 1 | float | 4 バイトの単精度 (リトルエンディアン) |
| 2 | null | 値なし |
| 3 | undefined | 値なし |
| 4 | register | レジスタ番号 (UI8) |
| 5 | boolean | UI8 |
| 6 | double | 8 バイトの倍精度 (並びは下の図) |
| 7 | integer | UI32 |
| 8 | constant8 | 定数プールの番号 (UI8) |
| 9 | constant16 | 定数プールの番号 (UI16) |

`tests/data/action.swf` の 113 バイト目の ActionPush は、8 種類の値を 1 つのアクションに入れています。

```
96 1c 00                 ActionPush、Length 28
00 76 00                 string "v"
01 00 00 c0 3f           float 1.5
02                       null
03                       undefined
04 01                    register 1
05 01                    boolean 1
06 00 00 0a 40 00 00 00 00   double 3.25
07 07 00 00 00           integer 7
```

![ActionPush の double の並び](https://raw.githubusercontent.com/wiki/yoya/IO_SWF/images/swf-push-double.svg)

double は、8 バイト全体のリトルエンディアンではありません。上位の 32 ビットが先、下位の 32 ビットが後で、それぞれの 4 バイトがリトルエンディアンです。IO_SWF のダンプも `(Double)3.25` と表示します。

## 列挙値

| 値 | 意味 |
|---|---|
| FillStyleType | `00` 単色、`10` 線形グラデーション、`12` 放射グラデーション、`13` 焦点付き放射グラデーション (SWF 8 以降)、`40` 繰り返しのビットマップ、`41` 切り抜きのビットマップ、`42` 繰り返しのビットマップ (スムージングなし)、`43` 切り抜きのビットマップ (スムージングなし) |
| FilterID (PlaceObject3) | 0 DropShadow、1 Blur、2 Glow、3 Bevel、4 GradientGlow、5 Convolution、6 ColorMatrix、7 GradientBevel |
| BlendMode | 0、1 normal、2 layer、3 multiply、4 screen、5 lighten、6 darken、7 difference、8 add、9 subtract、10 invert、11 alpha、12 erase、13 overlay、14 hardlight。15〜255 は予約 |
| BitmapFormat | 3 8 ビットのカラーマップ、4 15 ビット RGB (DefineBitsLossless のみ)、5 24 ビット RGB (DefineBitsLossless) / 32 ビット ARGB (DefineBitsLossless2) |
| LanguageCode | 0 なし、1 ラテン、2 日本語、3 韓国語、4 簡体字中国語、5 繁体字中国語 |
| SoundFormat (版) | 0 非圧縮 (機械のエンディアン) (1)、1 ADPCM (1)、2 MP3 (4)、3 非圧縮のリトルエンディアン (4)、4 Nellymoser 16 kHz (10)、5 Nellymoser 8 kHz (10)、6 Nellymoser (6)、11 Speex (10) |
| 動画の CodecID (版) | 2 Sorenson H.263 (6)、3 Screen video (7)、4 VP6 (8)、5 アルファ付き VP6 (8) |

`tests/data/shapes.swf` には BitmapFormat 3、4、5 の DefineBitsLossless と、焦点付き放射グラデーション (DefineShape4) が入っています。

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

## ZWS の本当の形

![CWS と ZWS の先頭](https://raw.githubusercontent.com/wiki/yoya/IO_SWF/images/swf-zws-header.svg)

仕様書 v19 は、ZWS も CWS と同じく「最初の 8 バイトの後ろが圧縮されている」と書いているだけです。Ruffle の `read.rs` は Adobe のヘルプ記事を出典にして、8〜11 バイト目が圧縮後の長さ、12〜16 バイト目が LZMA の設定 (5 バイト) としています。普通の LZMA のヘッダは設定 5 バイトの後に展開後の長さ 8 バイトが続きますが、ZWS にはその 8 バイトがありません。Ruffle は圧縮後の長さを読み捨て、大きさの欄が無い形として LZMA のライブラリに渡しています。

IO_SWF は ZWS を読めないので、`tests/data` にも ZWS のファイルはありません。

## よくある落とし穴・互換性

- **タグヘッダのビット**: 2 バイトを UI16 として読んでからビットを分けます。
- **ビット単位のレコードの後は境界に揃える**: RECT や MATRIX の後は、次のバイト境界から読みます。IO_SWF では IO_Bit の `byteAlign()` で揃えます。
- **FileLength を信じすぎない**: 実際のファイルの長さや展開後の長さと合わないファイルもあります。
- **長い形式のタグ**: 短く書ける長さを長い形式で書いたファイルもあります。DefineBits 系と SoundStreamBlock は常に長い形式で書く決まりです。
- **文字コード**: SWF 5 以前の文字列は ANSI か Shift_JIS で、どちらかはファイルからは分かりません。IO_SWF は SWF 5 以前のダンプで Shift_JIS とみなして表示します。
- **作り直すとバイト列が変わる**: ビット数の決め方は自由なので、同じ内容でもバイト列は 1 通りではありません。IO_SWF は作り直したタグのビット数を最小に詰めます。

## 仕様書の誤り・食い違い

仕様書 v19 (2012 年) で確かめたものです。

- ActionPush の型 6 を「64 ビットの IEEE 倍精度のリトルエンディアン」と書いていますが、実際の並びは 32 ビットずつ上位が先です (上の「ActionPush の型」)。
- ZWS の 8〜16 バイト目の欄が載っていません (上の「ZWS の本当の形」)。
- PlaceObject3 のフラグには PlaceFlagOpaqueBackground がありますが、Background Color の欄の条件は「If PlaceFlagHasVisible」になっていて、PlaceFlagOpaqueBackground を使う欄がありません。
- 付録 B の最後の行は「93.」と、番号に句点が付いています。EnableTelemetry の説明には「a a Flash player feature」と冠詞の重複があります。
- 付録 B の 65 個のうち、DoAction、DoInitAction、DoABC、SymbolClass、DefineSceneAndFrameLabelData、DefineBinaryData、EnableTelemetry は、タグの説明に使える版が書かれていません。

## IO_SWF のアクション表の違い

`IO_SWF_Type_Action::$action_code_table` と仕様書を比べた結果です。

- `64` を BitURShift と呼んでいます。仕様書では `64` は ActionBitRShift (符号付き)、`65` が ActionBitURShift (符号なし) です。IO_SWF の表に `65` はありません。
- `63` を BitShift、`62` を BitXOr と呼んでいます (仕様書は BitLShift、BitXor)。
- SWF 7 の `2A` Throw、`2B` CastOp、`2C` ImplementsOp、`69` Extends、`8F` Try が無く、`Unknown` と表示します。`8F` は Length があるので、読み飛ばしはできます。
- 仕様書に無い `2D` FSCommand2 があります (Flash Lite の拡張)。

## 安全

SWF は、Flash Player の脆弱性を突く攻撃に長く使われました。SWF を読むプログラムでは、次の点に気を付けます。

- **展開後の大きさ**: `CWS` や `ZWS` は、小さなファイルが巨大なデータに展開されることがあります。FileLength を上限の目安にし、展開しながら大きさを確かめます。
- **長さとビット数**: タグの長さ、配列の個数、ビット数 (5 ビットで最大 31) を、残りのデータと照らしてから読みます。
- **中のデータ**: JPEG、ビットマップ、音、動画は、それぞれのデコーダに渡ります。デコーダの脆弱性を突くデータのことがあります。
- **スクリプト**: アクションや ABC は、読むだけなら安全ですが、実行するとネットワークやファイルに触れます。

実際に使われた脆弱性の例です (説明は NVD による)。

| CVE | 内容 |
|---|---|
| CVE-2007-0071 | Flash Player 9.0.115.0 までなど。負の Scene Count を持つ SWF で整数オーバーフロー。符号付きの比較を通り抜け、NULL ポインタからのオフセットに使われる |
| CVE-2010-1297 | Flash Player 10.1.53.64 より前など。細工した SWF でメモリ破壊。Adobe Reader の authplay も対象 |
| CVE-2010-3654 | Flash Player 10.1.102.64 より前など。同じく authplay.dll を含む |
| CVE-2011-0609 | Flash Player 10.2.154.13 までなど。Excel のファイルに埋め込んだ .swf で、2011 年 3 月に実際の攻撃に使われた |
| CVE-2015-5119 | AS3 の ByteArray の use-after-free。Flash Player 18.0.0.194 までなど |
| CVE-2018-4878 | Flash Player 28.0.0.161 より前の use-after-free。2018 年 1〜2 月に実際の攻撃に使われた |
| CVE-2016-6671 | FFmpeg 3.1.2 より前の `rawdec.c`。細工した SWF でメモリ破壊。SWF を読む側の脆弱性 |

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

## うんちく

- SWF の MIME タイプは `application/x-shockwave-flash` です。
- Protect と EnableDebugger のパスワードは、FreeBSD の `crypt-md5.c` (Poul-Henning Kamp 作) の形式の MD5 です。仕様書がこのファイルの場所まで書いています。EnableTelemetry のパスワードは SHA-256 です。
- タグコードは 10 ビットなので 1023 まで書けます。swftools はこの範囲に、作ったソフトを示す 777 (REFLEX) と、778 (GLYPHNAMES) を定義しています。IO_SWF のタグ表にも 777 が Reflex という名前で入っています。
- DefineSceneAndFrameLabelData は SWF 9 のタグですが、IO_SWF は SWF 4 で書き出したファイルにも入っていることがあるとして、タグ表の版を 4 にしています (`Tag.php` のコメント)。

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
- [Ruffle の tag_code.rs](https://github.com/ruffle-rs/ruffle/blob/master/swf/src/tag_code.rs) と [read.rs](https://github.com/ruffle-rs/ruffle/blob/master/swf/src/read.rs) (仕様書に無いタグコード、ZWS のヘッダ、ActionPush の double)
- [swftools の rfxswf.h](https://github.com/matthiaskramm/swftools/blob/master/lib/rfxswf.h) (仕様書に無いタグコード)
- NVD: [CVE-2007-0071](https://nvd.nist.gov/vuln/detail/CVE-2007-0071)、[CVE-2010-1297](https://nvd.nist.gov/vuln/detail/CVE-2010-1297)、[CVE-2010-3654](https://nvd.nist.gov/vuln/detail/CVE-2010-3654)、[CVE-2011-0609](https://nvd.nist.gov/vuln/detail/CVE-2011-0609)、[CVE-2015-5119](https://nvd.nist.gov/vuln/detail/CVE-2015-5119)、[CVE-2018-4878](https://nvd.nist.gov/vuln/detail/CVE-2018-4878)、[CVE-2016-6671](https://nvd.nist.gov/vuln/detail/CVE-2016-6671)
