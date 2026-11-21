[[Home]] > [[サンプル一覧|Samples]]

# サンプル一覧

`sample/` にあるスクリプトです。composer で入れた場合は `vendor/yoya/io_swf/sample/` にあります。
SWF を出力するものは、結果を標準出力に書くのでリダイレクトして使います。

## 表示・調査

| スクリプト | 使い方 | 内容 |
|---|---|---|
| `swfdump.php` | `-f <swf> [-h] [-l] [-A] [-S] [-d]` | ヘッダと全タグの中身を表示する。`-h` バイト列の 16 進表示、`-l` 分岐先にラベル、`-A` ABC (AS3) を表示しない、`-S` 解釈できないデータでも止まらない、`-d` デバッグ |
| `swfheader.php` | `<swf> [<key>=<value> ...]` | ヘッダを表示する。`key=value` を付けるとヘッダを書き換えた SWF を出力する (例: `FrameRate=512`、`FrameSize.Xmax=...`) |
| `swfversion.php` | `-f <swf> [-v <version>]` | 指定したバージョンより新しいタグとアクションを列挙する |
| `swfgreptags.php` | `<keyword> <swf> [<swf2> ...]` | タグ名 (部分一致、`,` 区切り) かタグコードで、該当するタグを複数のファイルから探す |
| `swfactiondump.php` | `-f <swf> [-h] [-l] [-a]` | フレームごとのアクション (AS1) と、そのフレームで動く ABC のメソッド (AS3) を表示する。`-a` でどのフレームにも対応しないメソッドも表示 |
| `swfdecompile.php` | `-f <swf> [-h]` | アクションの分岐先にラベルを付けてダンプする |
| `swflistaction.php` | `<swf>` | フレームごとのアクションの命令数と、ABC のメソッド数を一覧にする |
| `swfhistaction.php` | `<swf> [<swf2>]` | アクション (AS1) と AVM2 命令 (AS3) の使用回数を集計する |
| `swflistmovieclip.php` | `<swf>` | ムービークリップの一覧 (ID、フレーム数、インスタンス名のパス) |
| `swftreematrix.php` | `<swf>` | 表示物の木構造を、行列と図形の範囲つきで表示する |
| `swfcountshapeedges.php` | `<swf>` | 図形ごとの辺の数を表示する |
| `swfdiff.php` | `<swf1> <swf2>` | 2 つの SWF のダンプ (swfdump と同じ内容) の差分を表示する。PHP の xdiff 拡張が必要 |
| `jpeg_dump.php` | `<dump\|jpegtables\|imagedata> <jpeg>` | JPEG のチャンク構造を表示する、または JPEGTables 部分と画像部分に分ける |
| `get_bitmapsize.php` | `<bitmap>` | 画像ファイル (JPEG / PNG / GIF) の幅と高さ |

## 取り出し

| スクリプト | 使い方 | 内容 |
|---|---|---|
| `swfextract.php` | `[-m] -f <swf> -p <prefix>` | 画像 (`.jpg`、アルファは `.alpha` と `.png`、Lossless は `.png`) と音声 (`.mp3` など) を `<prefix><ID>.<拡張子>` に書き出す。`-m` でムービークリップも `.swf` で書き出す |
| `swfgetjpegdata.php` | `<swf> <ID>` | JPEG を取り出す |
| `swfgetpngdata.php` | `<swf> <ID>` | Lossless の画像を PNG で取り出す |
| `swfgetsounddata.php` | `<swf> <ID>` | DefineSound の音声を取り出す |
| `swfgetvideodata.php` | `-f <swf> -i <ID> [-o <offset>] [-n <frames>] [-c] [-a]` | 動画 (VP6 など) を取り出す。`-c` 色だけ、`-a` アルファだけ |
| `swfgettagdata.php` | `<swf> <ID>` | ID の定義タグをタグのバイト列のまま出力する |
| `swfgetmovieclip.php` | `<swf> <path>` | ムービークリップ (インスタンス名のパスか ID) だけを取り出した SWF を出力する |
| `swfselectbycids.php` | `<swf> <ID> [<ID2> ...]` | 指定した ID と、それが参照するものだけを残した SWF を出力する |
| `swfgeteditstring.php` | `<swf> <ID または変数名>` | テキストフィールドの初期文字列 |

## 書き換え

| スクリプト | 使い方 | 内容 |
|---|---|---|
| `swfreplacebitmapdata.php` | `<swf> <ID> <画像> [<alpha>]` | 画像を差し替える (JPEG / PNG / GIF) |
| `swfreplacemovieclip.php` | `<swf> <path> <mc.swf>` | ムービークリップを別の SWF の中身で置き換える |
| `swfreplaceeditstring.php` | `<swf> <ID または変数名> <文字列>` | テキストフィールドの初期文字列を変える |
| `swfreplaceactionstrings.php` | `<swf> <from> <to> [<from2> <to2> ...]` | アクションの中の文字列を置き換える |
| `swfsetactionvariables.php` | `<swf> <name> <value>` | 1 フレーム目の先頭で変数を設定する |
| `swfdeleteaction.php` | `-f <swf> [-a] [-s <spriteID>[:<frame>]] [-l <length>]` | アクションを削除する。`-a` で全部 (DoAction / DoInitAction / SymbolClass)、`-s` でスプライトとフレームを指定 (AS1 のみ)、`-l` で長さが一致するもの |
| `swfactioneditor.php` | `<swf>` | アクションに trace を挿入する例 (`IO_SWF_ActionEditor`) |
| `swfsetbgcolor.php` | `<swf> <red> <green> <blue>` | 背景色を変える |
| `swfframerate.php` | `<swf> [<rate>]` | フレームレートを表示する、または変える |

## 図形・画像の加工

| スクリプト | 使い方 | 内容 |
|---|---|---|
| `swfdeformeshape.php` | `<swf> <threshold>` | 短い辺をまとめて頂点を減らす |
| `swfsliceshaperecords.php` | `<swf> [<ID> <start> <end>]` | 図形のレコードの一部だけを残す |
| `swfwireframe.php` | `<swf>` | 塗りを消して、輪郭線だけの図形にする |
| `swfconvlossless2pngjpeg.php` | `<swf>` | Lossless の画像を、PNG を入れた DefineBitsJPEG2 に変える (SWF8 以降) |
| `bitmapalpha2png.php` | `-f <jpeg> -a <alpha>` | JPEG とアルファ値から PNG を作る |

## 作り直し・圧縮・変換

| スクリプト | 使い方 | 内容 |
|---|---|---|
| `swfcopy.php` | `<swf>` | parse して、そのまま build する |
| `swfrebuild.php` | `-f <swf> [-p] [-d]` | 全タグを解釈して作り直す。`-p` で Shape の state ビットを元のまま保つ |
| `swfcompress.php` | `-c\|-d -f <swf>` | `-c` で圧縮 (CWS)、`-d` で展開 (FWS) |
| `swfzopfli.php` | `<swf>` | タグの中の zlib データを zopfli で圧縮し直す ([php-ext-zopfli](https://github.com/kjdev/php-ext-zopfli) が必要) |
| `swfdowngrade.php` | `-f <swf> [-v <version>] ...` | SWF のバージョンを下げる。詳しくは [[swfdowngrade.php]] |

Web 版の downgrade は `www/swftov4.php` です (アップロードした SWF を SWF4 に変換して返します)。
