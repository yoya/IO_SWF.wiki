[[Home]] > [[swfdowngrade.php]]

# はじめに

Flash SWF ファイルのバージョンを下げるツールです。
Adobe CS6 が使えなくなり、Adobe Animate が出力する SWF ファイルはバージョンが新しいので、

- ガラケーや昔のガジェットの Flash Player では表示できない
- swftools など昔のツールで変換できない

といった問題に対して、力づくで対処するものです。

![image](https://user-images.githubusercontent.com/26040/76885587-cbc74600-68c2-11ea-9fca-51525ad4f7a5.png)

# 使い方

```
% composer require yoya/io_swf
(略)
% php vendor/yoya/io_swf/sample/swfversion.php -f ver10.swf
SWF Version:12  Check Version:12
% php vendor/yoya/io_swf/sample/swfdowngrade.php -f ver10.swf -v 4 > ver4.swf
% php vendor/yoya/io_swf/sample/swfversion.php -f ver4.swf
SWF Version:4  Check Version:4
```

`swfversion.php -v <バージョン>` は、そのバージョンより新しいタグとアクションを列挙します。変換結果の確認に使えます。

## オプション

| オプション | 意味 |
|---|---|
| `-f <swf>` | 入力ファイル (`-` で標準入力) |
| `-v <version>` | 出力する SWF のバージョン (ヘッダに書く値)。既定は 4 |
| `-l <version>` | タグとアクションを何バージョンまでに収めるか。既定は `-v` と同じ |
| `-E` | 置き換えられないタグを削除しない (既定は削除する) |
| `-S` | strict を無効にする。変換できない AS3 の命令や書き方があっても、警告を出して読み飛ばす (既定は例外で止まる) |
| `-p` | Shape を作り直すとき、元の state ビットを保つ (既定は必要なビットだけ立てる) |
| `-P` | `-p` の逆 (既定と同じ。互換のため受け付ける) |
| `-d` | デバッグ情報を STDERR に出す |

警告やデバッグ情報は STDERR に出るので、出力の SWF には混ざりません。

ライブラリからは `IO_SWF_Editor::downgrade($swfVersion, $limitSwfVersion, $opts)` で使えます。
AS3 を変換するときは、parse に `['abcparse' => true]` を渡してください。

```php
$opts = ['abcparse' => true, 'strict' => true, 'eliminate' => true];
$swf = new IO_SWF_Editor();
$swf->parse(file_get_contents('in.swf'), $opts);
$swf->downgrade(4, 4, $opts);
file_put_contents('out.swf', $swf->build($opts));
```

Web 版は `www/swftov4.php` です (アップロードした SWF を SWF4 に変換して返します)。

# 処理の流れ

1. ヘッダのバージョンを `-v` の値にする。
2. 元が SWF9 以降で、`-l` が 8 以下なら、AS3 (DoABC) を AS1 (DoAction) に変換する (下記)。
3. タグをバージョンに合わせて置き換える、または削除する (下記)。DefineSprite の中も同じように処理する。
4. SWF5 以下にするときは、PlaceObject2/3 の ClipActions を SWF5 の形 (イベントフラグ 16 ビット) に作り直す。SWF6 で増えたイベントだけのハンドラは捨てる。SWF4 には ClipActions が無いので、すべて捨てる。
5. FileAttributes は、SWF9 未満なら ActionScript3 のフラグを、SWF10 未満なら UseDirectBlit / UseGPU / HasMetadata のフラグを落とす。

## タグの置き換え

タグ表 ([[対応タグ|Tags]]) で、クラスと種類が同じタグを同じ系統として扱います。
`-l` のバージョンで使えないタグは、同じ系統の中で使える一番新しいタグに置き換えます。

| 元のタグ | SWF4 では |
|---|---|
| DefineShape4 | DefineShape3 |
| DefineMorphShape2 | DefineMorphShape |
| PlaceObject3 | PlaceObject2 |
| DefineFont3 | DefineFont2 |
| DoInitAction | DoAction |
| DefineButton2、DefineText2、DefineBitsJPEG3 など SWF3 のタグ | そのまま |
| DoABC、SymbolClass、FileAttributes、DefineFontInfo2、DefineBitsJPEG4 など | 削除 (`-E` なら残す) |

置き換えたタグは、新しい形式にしかない情報 (フィルタ、ブレンドモードなど) が失われることがあります。
全タグの扱いは [[対応タグ|Tags]] の「SWF4 へ」の列にあります。

タグ表に無いタグ (unknown) は削除せずに残し、STDERR に `名前(コード) tagVersion:... limitSwfVersion:...` を出します。

![image](https://user-images.githubusercontent.com/26040/76791489-614fd080-6804-11ea-94ae-370f59972739.png)

## AS3 (DoABC) → AS1 (DoAction)

SymbolClass タグにある「キャラクタ ID → クラス名」の対応表から、各ムービークリップ (ID 0 はメインタイムライン) のクラスを、それまでのすべての DoABC からパッケージ名も合わせて探します。
クラスの `frameN` という名前のメソッドが、フレーム N のスクリプトです (Animate の出力の形)。
それを AS1 に変換し、対応するタイムラインのフレーム N の終わり (N 個目の ShowFrame の直前) に DoAction として挿入します。

![image](https://user-images.githubusercontent.com/26040/76855843-509b6b00-6895-11ea-8f53-6e621019681e.png)

- 式の組み立て方、対応している書き方、SWF4 での制約は [[AS3toAS1]] にまとめています。
- 変換できない命令や書き方があると、既定 (strict) では例外で止まります。`-S` では警告を出して、その命令を読み飛ばします (動作は変わる可能性があります)。

## addEventListener → ボタン

AS1 にはイベントリスナーが無いので、メインタイムラインのスクリプトにある
`this.a.b.addEventListener(MouseEvent.CLICK, this.ハンドラ)` を、SWF4 のボタン (DefineButton2) に置き換えます。

- 対象のムービークリップを、見た目と当たり判定の全状態に使う DefineButton2 を作り、対象の配置 (PlaceObject) をそのボタンに差し替えます。
- ハンドラのメソッドを AS1 に変換して、ボタンのアクションにします。ハンドラの `this` はメインタイムラインとして、絶対パス (`/:x`、`/a/b`) で表します。
- 条件は「押した瞬間 + Enter キー」と「5 キー」の 2 つです (携帯電話のキー操作のため)。
- `MouseEvent.CLICK` 以外のイベントと、シンボルのクラスの中での登録は変換できません。strict なら例外、`-S` なら警告を出して捨てます。
- SWF4 ではボタンをインスタンス名で操作できないので、対象をほかのスクリプトから参照していると動かなくなります。

設計の詳細はリポジトリの `doc/addEventListenerButton-plan.md` にあります。

# 制限

[[既知の制限|Known-Issues]] を参照してください。

# その他

- [[ActionScript]]
