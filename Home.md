Welcome to the IO_SWF wiki!

IO_SWF は、Flash の SWF ファイルを PHP で解釈・編集するライブラリです。
タグ単位で SWF を分解して中身を表示し、一部を書き換えて SWF に戻せます。
主な対象は Flash Lite 1.x/2.x で、新しい SWF を古いバージョンに変換する機能 ([[swfdowngrade.php]]) もあります。

# 使い方

PHP 7.0.15 以降 (7.1 系は 7.1.1 以降) で動きます。composer でも、PHP の include_path に置いても動きます。ビット単位の読み書きに [IO_Bit](https://github.com/yoya/IO_Bit) を使います。

## composer

```
% composer require yoya/io_swf
% php vendor/yoya/io_swf/sample/swfdump.php -f test.swf
```

## include_path

```
% git clone https://github.com/yoya/IO_Bit.git
% cp -r IO_Bit/IO <PHP_INCLUDE_DIR>/.
% git clone https://github.com/yoya/IO_SWF.git
% cp -r IO_SWF/IO <PHP_INCLUDE_DIR>/.
% php IO_SWF/sample/swfdump.php -f test.swf
```

# ページ一覧

| ページ | 内容 |
|---|---|
| [設計](https://github.com/yoya/IO_SWF/wiki/Design) | クラス構成、遅延解釈、parse / build の規則、オプション |
| [対応タグ](https://github.com/yoya/IO_SWF/wiki/Tags) | タグ表 (解釈するタグ、SWF バージョン、downgrade での扱い) |
| [ライブラリとして使う](https://github.com/yoya/IO_SWF/wiki/API) | PHP から使うときのコード例と、`IO_SWF_Editor` の関数一覧 |
| [サンプル一覧](https://github.com/yoya/IO_SWF/wiki/Samples) | `sample/` の全スクリプトの使い方 |
| [[swfdowngrade.php]] | SWF のバージョンを下げる (AS3 → AS1 変換を含む) |
| [[AS3toAS1]] | AS3 (DoABC) → AS1 (DoAction) 変換器の仕組みと対応範囲 |
| [[ActionScript]] | AS1 のアクション表と AVM2 命令の対応状況 |
| [既知の制限](https://github.com/yoya/IO_SWF/wiki/Known-Issues) | 未対応の機能と、分かっている問題 |
| [変更履歴](https://github.com/yoya/IO_SWF/wiki/Releases) | 各版の主な変更 (最新は v5.1.3) |
| [SWF 形式](https://github.com/yoya/IO_SWF/wiki/Format) | SWF の構造の解説 (入門から実務まで、図付き) |

# 関連ライブラリ

| ライブラリ | 関係 |
|---|---|
| [IO_Bit](https://github.com/yoya/IO_Bit/wiki) | バイト・ビット単位で読み書きする土台のライブラリ |
| [IO_FLV](https://github.com/yoya/IO_FLV/wiki) | 同じ Flash の動画形式 |
| [IO_VP6](https://github.com/yoya/IO_VP6/wiki) | SWF の動画に使われるコーデックの 1 つ |
| [IO_Zlib](https://github.com/yoya/IO_Zlib/wiki) | CWS 形式の SWF は本体が zlib で圧縮されている |
| [IO_JPEG](https://github.com/yoya/IO_JPEG/wiki) | DefineBitsJPEG 系のタグに JPEG が入る |

IO_* の全体は [IO_Bit の Wiki](https://github.com/yoya/IO_Bit/wiki) の一覧にあります。

# よく使うもの

- `sample/swfdump.php` タグ構造をすべて表示する
- `sample/swfextract.php` 画像・音声を取り出す
- `sample/swfdowngrade.php` SWF のバージョンを下げる
- `sample/swfrebuild.php` 全タグを作り直す (parse / build の確認用)

# 資料

- https://www.slideshare.net/yoyayoya1/how-to-read-swf
- http://pwiki.awm.jp/~yoya/?Flash/SWF
- SWF File Format Specification v19: https://yoya.github.io/Flash/Adobe%2Fswf-file-format-spec-v19.pdf
