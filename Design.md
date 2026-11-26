[[Home]] > [[設計|Design]]

# 設計

## クラス構成

| クラス | ファイル | 役割 |
|---|---|---|
| `IO_SWF` | `IO/SWF.php` | SWF 全体。ヘッダとタグ列の parse / build / dump |
| `IO_SWF_Editor` | `IO/SWF/Editor.php` | `IO_SWF` を継承。差し替え・抽出・downgrade などの編集機能 ([ライブラリとして使う](https://github.com/yoya/IO_SWF/wiki/API)) |
| `IO_SWF_Tag` | `IO/SWF/Tag.php` | タグ 1 個。タグコードと中身のバイト列を持つ。タグ表 `$tagMap` もここにある |
| `IO_SWF_Tag_*` | `IO/SWF/Tag/*.php` | タグの中身の解釈。`parseContent` / `buildContent` / `dumpContent` を実装する (`IO_SWF_Tag_Base`) |
| `IO_SWF_Type_*` | `IO/SWF/Type/*.php` | タグの中のレコード (RECT, MATRIX, SHAPE, FILLSTYLE, BUTTONRECORD, アクション列など)。static の `parse` / `build` / `string` |
| `IO_SWF_ABC` | `IO/SWF/ABC.php` | DoABC の中の ABC (AS3 のバイトコード) の解析とダンプ |
| `IO_SWF_ABC_Code` | `IO/SWF/ABC/Code.php` | メソッド本体の命令列 |
| `IO_SWF_ABC_Code_Converter` | `IO/SWF/ABC/Code/Converter.php` | AS3 → AS1 変換 ([[AS3toAS1]]) |
| `IO_Bit` | 別パッケージ | ビット単位の読み書き |

## データの持ち方

```
IO_SWF
├─ _headers   Signature, Version, FileLength, FrameSize(RECT), FrameRate, FrameCount
└─ _tags[]    IO_SWF_Tag
               ├─ code      タグコード
               ├─ content   中身のバイト列 (null なら tag から作り直す)
               ├─ tag       中身を解釈したオブジェクト IO_SWF_Tag_* (未解釈なら null)
               └─ swfInfo   ['Version' => SWF のバージョン]
```

DefineSprite の中のタグ列は `tag->_controlTags` に、同じ形の `IO_SWF_Tag` の配列として入ります。

## 遅延解釈

- parse では、ヘッダを読み、タグをタグコードと中身のバイト列 (`content`) に分けるだけです。中身は解釈しません。
- `parseTagContent()` を呼ぶと、タグ表の `klass` に対応する `IO_SWF_Tag_<klass>` で中身を解釈し、`tag` に入れます。`content` はそのまま残ります。
- `klass` の無いタグは解釈しません (`parseTagContent()` は false を返します)。中身はバイト列のまま書き戻します。

## build の規則

- `content` が残っているタグは、そのバイト列をそのまま書きます。
- `content` が `null` のタグだけ、`tag->buildContent()` で中身を作り直します。
  **中身を編集したら `content = null` にする**のが、このライブラリの約束です。
- ヘッダの FileLength は build のたびに計算し直します。Signature が `CWS` なら zlib で圧縮し直します。
- タグの長さは、63 バイト未満なら短い形式で書きます。ビットマップ系 (6, 20, 21, 35, 36, 90) と SoundStreamBlock (19) は常に長い形式で書きます。
- 作り直したタグは、ビット幅などを必要最小限に詰め直します。元と同じバイト列になるとは限りません。

## parse → build の性質

- 何も編集しなければ、すべてのタグは元のバイト列のまま書き戻されます。
  ただし、タグヘッダが必要以上に長い形式で書かれていた場合は短い形式に詰めるので、ファイルは短くなることがあります (中身は同じです)。
- `parseAllTagContent()` で全タグを解釈してから作り直しても、`swfdump.php` で見える情報は変わりません。
- 確認には `sample/swfrebuild.php` (全タグを作り直す) と `sample/swfdiff.php` を使います。
- 回帰テストは `php tests/run.php` です (合成した小さな SWF で parse / build / 編集の結果を確かめます。失敗すると終了コード 1)。

## 対応フォーマット

- Signature は `FWS` (無圧縮) と `CWS` (zlib)。`ZWS` (LZMA) は未対応で、例外になります。
- SWF File Format Specification v19 のタグはおおむね解釈できます。一覧は [[対応タグ|Tags]]。
- SWF 5 以下のファイルを dump するときは、文字列を Shift_JIS とみなして UTF-8 に変換して表示します。

## オプション (`$opts`)

parse / build / dump / downgrade に配列で渡します。未指定のキーは偽として扱います。

| キー | 使う所 | 意味 |
|---|---|---|
| `abcparse` | parse | DoABC の中の ABC を解析する。AS3 を扱う処理 (downgrade など) で必要 |
| `abcdump` | parse / dump | ABC を解析してダンプにも出す (`swfdump.php` は既定で有効、`-A` で無効) |
| `strict` | parse / downgrade | 解釈できないデータや変換できない命令を例外にする。偽なら警告を出して続ける |
| `debug` | 全般 | 詳しい情報を STDERR に出す |
| `hexdump` | dump | 各タグのバイト列を 16 進で併記する |
| `addlabel` | dump | アクションの分岐先にラベルを付けて表示する |
| `preserveStyleState` | build | Shape を作り直すとき、元の state ビットをそのまま書く。偽 (既定) なら必要なビットだけ立てる |
| `eliminate` | downgrade | 対象バージョンで使えないタグを削除する ([[swfdowngrade.php]]) |

`Version`、`tagCode`、`indent` などは、ライブラリが内部で付けるキーです。

## メッセージの出力先

警告とデバッグ情報は STDERR に出します。標準出力は SWF やダンプの本体だけになるので、`swfdowngrade.php -d > out.swf` のようにリダイレクトしても出力の SWF は壊れません。
