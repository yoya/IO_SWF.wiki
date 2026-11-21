[[Home]] > [[設計|Design]] > [[対応タグ|Tags]]

# 対応タグ

タグ表 (`IO_SWF_Tag::$tagMap`、`IO/SWF/Tag.php`) の内容です。この表は実装から機械的に書き出しています。

- クラス: 中身を解釈する `IO/SWF/Tag/<クラス>.php` (`IO_SWF_Tag_<クラス>`)。同じクラスを複数のタグが使います。
- 種類: 同じクラスの中での区別です。downgrade では「クラスと種類が同じタグ」を同じ系統として扱います。
- バージョン: 表に登録してある、そのタグが使える SWF バージョンです。downgrade の判定に使います。
- SWF4 へ: `swfdowngrade.php -v 4` での扱いです ([[swfdowngrade.php]])。
- 表にないタグコードは、名前が unknown になり、中身はバイト列のまま保持して書き戻します。

| コード | 名前 | クラス | 種類 | バージョン | SWF4 へ |
|---:|---|---|---|---:|---|
| 0 | End | (解釈しない) |  | 1 | そのまま |
| 1 | ShowFrame | (解釈しない) |  | 1 | そのまま |
| 2 | DefineShape | Shape | Shape | 1 | そのまま |
| 4 | PlaceObject | Place |  | 1 | そのまま |
| 5 | RemoveObject | Remove |  | 1 | そのまま |
| 6 | DefineBits | Jpeg |  | 1 | そのまま |
| 7 | DefineButton | Button |  | 1 | そのまま |
| 8 | JPEGTables | Jpeg |  | 1 | そのまま |
| 9 | SetBackgroundColor | BGColor |  | 1 | そのまま |
| 10 | DefineFont | Font1 |  | 1 | そのまま |
| 11 | DefineText | Text |  | 1 | そのまま |
| 12 | DoAction | Action |  | 3 | そのまま |
| 13 | DefineFontInfo | FontInfo | FontInfo | 1 | そのまま |
| 14 | DefineSound | Sound |  | 1 | そのまま |
| 15 | StartSound | StartSound | StartSound | 1 | そのまま |
| 17 | DefineButtonSound | ButtonSound |  | 2 | そのまま |
| 18 | SoundStreamHead | SoundStream | Head | 1 | そのまま |
| 19 | SoundStreamBlock | SoundStream | Block | 1 | そのまま |
| 20 | DefineBitsLossless | Lossless |  | 2 | そのまま |
| 21 | DefineBitsJPEG2 | Jpeg |  | 2 | そのまま |
| 22 | DefineShape2 | Shape | Shape | 2 | そのまま |
| 23 | DefineButtonCxform | ButtonCxform |  | 2 | そのまま |
| 24 | Protect | Control | Protect | 2 | そのまま |
| 26 | PlaceObject2 | Place |  | 3 | そのまま |
| 28 | RemoveObject2 | Remove |  | 3 | そのまま |
| 32 | DefineShape3 | Shape | Shape | 3 | そのまま |
| 33 | DefineText2 | Text |  | 3 | そのまま |
| 34 | DefineButton2 | Button |  | 3 | そのまま |
| 35 | DefineBitsJPEG3 | Jpeg |  | 3 | そのまま |
| 36 | DefineBitsLossless2 | Lossless |  | 3 | そのまま |
| 37 | DefineEditText | EditText |  | 4 | そのまま |
| 39 | DefineSprite | Sprite |  | 3 | そのまま |
| 43 | FrameLabel | FrameLabel |  | 3 | そのまま |
| 45 | SoundStreamHead2 | SoundStream | Head2 | 3 | そのまま |
| 46 | DefineMorphShape | Shape | MorphShape | 3 | そのまま |
| 48 | DefineFont2 | Font |  | 3 | そのまま |
| 56 | ExportAssets | Assets | Export | 5 | 削除 |
| 57 | ImportAssets | Assets | Import | 5 | 削除 |
| 58 | EnableDebugger | Control | EnableDebugger | 5 | 削除 |
| 59 | DoInitAction | Action |  | 6 | DoAction (12) |
| 60 | DefineVideoStream | VideoStream |  | 6 | 削除 |
| 61 | VideoFrame | VideoFrame |  | 6 | 削除 |
| 62 | DefineFontInfo2 | FontInfo | FontInfo2 | 6 | 削除 |
| 64 | EnableDebugger2 | Control | EnableDebugger2 | 6 | 削除 |
| 65 | ScriptLimits | Control | ScriptLimits | 7 | 削除 |
| 66 | SetTabIndex | Control | SetTabIndex | 7 | 削除 |
| 69 | FileAttributes | FileAttributes |  | 8 | 削除 |
| 70 | PlaceObject3 | Place |  | 8 | PlaceObject2 (26) |
| 71 | ImportAssets2 | Assets | Import2 | 8 | 削除 |
| 73 | DefineFontAlignZones | FontAlignZones |  | 8 | 削除 |
| 74 | CSMTextSettings | CSMTextSettings |  | 8 | 削除 |
| 75 | DefineFont3 | Font |  | 8 | DefineFont2 (48) |
| 76 | SymbolClass | SymbolClass |  | 9 | 削除 |
| 77 | MetaData | Control | Metadata | 1 | そのまま |
| 78 | DefineScalingGrid | Control | ScalingGrid | 8 | 削除 |
| 82 | DoABC | ABC |  | 9 | 削除 |
| 83 | DefineShape4 | Shape | Shape | 8 | DefineShape3 (32) |
| 84 | DefineMorphShape2 | Shape | MorphShape | 8 | DefineMorphShape (46) |
| 86 | DefineSceneAndFrameLabelData | SceneAndFrameLabel |  | 4 | そのまま |
| 87 | DefineBinaryData | BinaryData |  | 9 | 削除 |
| 88 | DefineFontName | FontName |  | 9 | 削除 |
| 89 | StartSound2 | StartSound | StartSound2 | 9 | 削除 |
| 90 | DefineBitsJPEG4 | Jpeg | JPEG4 | 10 | 削除 |
| 91 | DefineFont4 | Font4 |  | 10 | 削除 |
| 777 | Reflex | (解釈しない) |  | - | そのまま |
