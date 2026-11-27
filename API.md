[[Home]] > [[ライブラリとして使う|API]]

# ライブラリとして使う

仕組みは [[設計|Design]] を参照してください。ここではコード例と関数の一覧をまとめます。

## 読み込みと表示

```php
<?php
require 'vendor/autoload.php';   // composer の場合。include_path なら require 'IO/SWF/Editor.php';

$swf = new IO_SWF_Editor();
$swf->parse(file_get_contents('test.swf'));

echo $swf->_headers['Version'], "\n";       // SWF バージョン
foreach ($swf->_tags as $tag) {
    echo $tag->code, ' ', $tag->getTagName(), ' ', strlen($tag->content), "\n";
}
$swf->dump(['hexdump' => false]);          // swfdump.php と同じ表示
```

AS3 の SWF で ABC (AS3 のバイトコード) まで解析するときは、`parse()` に `['abcparse' => true]` を渡します。

## タグを編集して書き戻す

`parseTagContent()` で中身を解釈し、プロパティを変えて、**`content` を `null` にします**。
build はそのタグだけを作り直し、ほかのタグは元のバイト列のまま書きます。

```php
foreach ($swf->_tags as $tag) {
    if ($tag->code === 9) {                  // SetBackgroundColor
        $tag->parseTagContent();
        $tag->tag->_color = ['Red' => 0, 'Green' => 0, 'Blue' => 255];
        $tag->content = null;               // 作り直す印
    }
}
file_put_contents('out.swf', $swf->build());
```

DefineSprite の中のタグを編集したときは、そのタグと親の DefineSprite の両方の `content` を `null` にします
(親は子のバイト列をまとめて持っているため)。

プロパティ名はタグごとに異なります。`IO/SWF/Tag/<クラス>.php` の `parseContent()` を見るか、
`print_r($tag->tag)` で確認してください。クラスとタグの対応は [[対応タグ|Tags]] にあります。

## 全タグを作り直す

```php
$swf->rebuild();          // 解釈できる全タグの content を null にする
echo $swf->build();
```

parse / build の対称性の確認に使います (`sample/swfrebuild.php`)。

## `IO_SWF_Editor` の関数

ID はキャラクタ ID です。`setCharacterId()` は parse の直後 (どのタグも作り直す前) に呼ぶ必要があります。
多くの関数は内部で呼びます。

### ID と参照

| 関数 | 内容 |
|---|---|
| `setCharacterId()` | 定義タグ (DefineButton / DefineButton2 と、それに付く DefineButtonSound / DefineButtonCxform を含む) に `characterId` を付ける |
| `setReferenceId()` | 配置・ボタンのレコード・DefineEditText のフォント・図形のビットマップ塗りなどが参照する ID を `referenceId` に付ける |
| `getTagByCharacterId($id)` | ID の定義タグを返す |
| `getTagsByReferenceId($id)` | ID を参照しているタグの一覧を返す |
| `selectByCIDs($cids)` | 指定した ID と、それを参照するタグだけを残した SWF を返す (元の Editor は変えない) |
| `purgeUselessContents()` | どこからも参照されていない定義タグを削除する |

### タグの中身

| 関数 | 内容 |
|---|---|
| `getTagContent($tagCode)` | そのコードの最初のタグの中身 |
| `replaceTagContent($tagCode, $content, $limit = 1)` | そのコードのタグの中身を差し替える |
| `getTagContentByCharacterId($tagCode, $id)` | ID の定義タグの中身 |
| `replaceTagContentByCharacterId($tagCode, $id, $content)` | ID の定義タグの中身 (ID より後ろ) を差し替える |
| `replaceTagByCharacterId($tagCode, $id, $tag)` | ID の定義タグを丸ごと差し替える |

### 画像・音声・動画

| 関数 | 内容 |
|---|---|
| `getJpegData($id)` | DefineBits / JPEG2 / JPEG3 の JPEG データ (JPEGTables を結合済み) |
| `getJpegAlpha($id)` | DefineBitsJPEG3 のアルファ値 (展開済み) |
| `getPNGData($id)` | DefineBitsLossless / Lossless2 を PNG にしたもの |
| `replaceBitmapData($id, $data, $alpha = null)` | 画像を差し替える。JPEG なら DefineBitsJPEG2 (アルファがあれば JPEG3)、PNG / GIF なら DefineBitsLossless / Lossless2 にする |
| `setShapeAdjustMode($mode)` | 差し替えで画像の大きさが変わったときの、参照している図形の直し方 (`SHAPE_BITMAP_*` 定数) |
| `getSoundData($id)` | DefineSound の音声データ |
| `getVideoStream($id)`, `getVideoFrames($id)` | DefineVideoStream と、その VideoFrame の列 |

### 図形

| 関数 | 内容 |
|---|---|
| `deformeShape($threshold)` | 短い辺をまとめて頂点を減らす (DefineShape / 2 / 3) |
| `countShapeEdges()`, `countShapeRecords()` | 図形ごとの辺・レコードの数 |
| `sliceShapeRecords($id, $start, $end)` | 図形のレコードの一部だけを残す |

### アクション・テキスト

| 関数 | 内容 |
|---|---|
| `setActionVariables($name, $value)` | 1 フレーム目の先頭で変数を設定する (配列で複数指定可) |
| `replaceActionStrings($from, $to)` | DoAction / DoInitAction / DefineButton2 の中の文字列を置き換える (配列で複数指定可) |
| `getEditString($id)`, `replaceEditString($id, $text)` | DefineEditText の初期文字列。`$id` は ID か変数名 |

### ムービークリップ

`$target_path` はインスタンス名を `/` でつないだパス (例: `miku/negi`) か、ID です。

| 関数 | 内容 |
|---|---|
| `listMovieClip()` | DefineSprite の一覧 (フレーム数、配置、インスタンス名のパス) |
| `getMovieClip($target_path)` | そのムービークリップだけを取り出した SWF を返す |
| `replaceMovieClip($target_path, $swfdata)` | ムービークリップを別の SWF の中身で置き換える (ID は付け直す) |

### バージョン変換

| 関数 | 内容 |
|---|---|
| `downgrade($swfVersion, $limitSwfVersion, $opts)` | SWF のバージョンを下げる。詳しくは [[swfdowngrade.php]] |
