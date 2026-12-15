[[Home]] > [[変更履歴|Releases]]

# 変更履歴

各版の詳しい内容は [GitHub のリリース](https://github.com/yoya/IO_SWF/releases) にあります。composer では `composer require yoya/io_swf:^5.0` で入ります。

## [v5.1.3](https://github.com/yoya/IO_SWF/releases/tag/v5.1.3) (2026-12-15)

アクションの名前を仕様に合わせました。`63` は BitLShift、`64` は BitRShift、`65` は BitURShift です。SWF 7 のアクション Throw、CastOp、ImplementsOp、Extends、Try と、EnableTelemetry (タグ 93) にも名前を付けました。Try と EnableTelemetry の中身は解釈せず、そのまま書き戻します。

## [v5.1.2](https://github.com/yoya/IO_SWF/releases/tag/v5.1.2) (2026-12-13)

同じオブジェクトで別の SWF を読んだとき、前のタグと `IO_SWF_Editor` の状態 (`setCharacterId()`, `setReferenceId()` を済ませたかどうか) が残っていたのを直しました。

## [v5.1.1](https://github.com/yoya/IO_SWF/releases/tag/v5.1.1) (2026-11-27)

ABC の double の定数 (d64) を、仕様どおり little-endian で読むようにしました。定数表の double と、AS3 → AS1 変換の `pushdouble` の値が正しくなります。

## [v5.1.0](https://github.com/yoya/IO_SWF/releases/tag/v5.1.0) (2026-11-27)

v5.0.0 で残っていた不具合の修正。

- グリフが 0 個の DefineFont2/3 で CodeTableOffset とレイアウトが落ちていたのを直しました。
- `selectByCIDs`: 元の Editor を書き換えず、スプライトの中の選ばれなかったキャラクタの配置を落とします。
- 参照の追跡で、DefineEditText のフォントと DefineButton のレコードをたどり、DefineButton をキャラクタとして扱います。
- サンプル: `swfdowngrade.php` の `-f` 必須の検査、`swfdiff.php` の xdiff 無しの扱いなど。
- PHP 8.5 の警告を直し、composer.json の PHP の要件を 7.0.15 以降にしました。

## [v5.0.0](https://github.com/yoya/IO_SWF/releases/tag/v5.0.0) (2026-11-27)

図形・アクションの作り直しと Editor の編集機能の不具合修正。IO_Bit 4.x に対応。

- Shape の作り直しで、省いた StyleChangeRecord の 1 ビットが残って以降がずれていたのを直しました。
- DoAction の分岐の飛び先を、作り直した後の命令の長さから計算します (`replaceActionStrings` などで文字列の長さが変わっても壊れません)。
- Editor: `replaceMovieClip`、`getMovieClip` / `purgeUselessContents` / `selectByCIDs` (PlaceObject3 と morph のビットマップ塗りの参照)、`getSoundData`、`grepMovieClip`、`setActionVariables`、`swfactioneditor.php` を直しました。
- 回帰テスト `php tests/run.php` を追加しました。
- 互換性: ActionPush の Double の値が正しい値に変わります。`replaceMovieClip` は付け替え表に無い ID をそのまま残します。

## [v4.3.2](https://github.com/yoya/IO_SWF/releases/tag/v4.3.2) (2026-11-23)

ABC (AS3) の解析と swfdowngrade の修正。

- AVM2 の命令表を全命令に揃え、Vector の型名 (TypeName) を読むようにしました。解析が途中で止まっていた AS3 の SWF の多くを変換できます ([[ActionScript]])。
- Animate が出力する PlaceObject3 (ClassName の条件、省かれた BitmapCache) を読めるようにしました。
- swfdowngrade:
  - SWF6 以降の ClipActions を SWF5 以下の形に作り直します。
  - クラスをすべての DoABC から探し、変換した DoAction をフレームの終わりに入れます。
  - 分岐やループをまたぐローカル変数を一時変数に保存します。
- 互換性: strict のとき、変換できない addEventListener とコードの外へ飛ぶ分岐は例外になります ([[swfdowngrade.php]])。

## [v4.3.1](https://github.com/yoya/IO_SWF/releases/tag/v4.3.1) (2026-11-21)

swfdowngrade の AS3 → SWF4 変換の作り直し。

- 変換器を作り直し、`addEventListener(MouseEvent.CLICK, …)` のボタン化と表示プロパティの変換に対応しました ([[AS3toAS1]])。
- 形式が壊れる parse / build の不具合を直し、未実装だった 27 タグに対応しました ([対応タグ](https://github.com/yoya/IO_SWF/wiki/Tags))。
- 互換性: `swfdowngrade` の既定が Shape の state ビットを最適化する設定になりました (元を保つには `-p`)。変換できない AS3 は strict (既定) で例外になります。

## [v4.3.0](https://github.com/yoya/IO_SWF/releases/tag/v4.3.0) (2026-11-16)

swfdowngrade の改善と parse / build の対称性の修正。AS3 変換に問題が残っているので、v4.3.1 以降を使ってください。

## [v4.1.6](https://github.com/yoya/IO_SWF/releases/tag/v4.1.6) (2025-07-03)

swfdowngrade がおおむね動くようになった版。MovieClip の処理は不完全です。
