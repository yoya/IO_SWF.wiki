[[Home]] > [[swfdowngrade.php]] > [[AS3toAS1]]

# AS3 => AS1 conversion

AS3 のメソッド (ABC のバイトコード、AVM2) を、AS1 のアクション列 (DoAction) に変換する仕組みです。
[[swfdowngrade.php]] が、フレームスクリプトとボタンのハンドラに使います。
実装は `IO/SWF/ABC/Code/Converter.php` (`IO_SWF_ABC_Code_Converter`) です。

## 方式

AS3 と AS1 はどちらもスタックマシンですが、そのまま命令を置き換えることはできません。

- AS3 は代入を「受け手 → 値 → setproperty」の順に積みます。AS1 の SetVariable は「名前 → 値」の順に積む必要があります。
- SWF4 には PushDuplicate / StackSwap / レジスタがありません。AS3 は `dup`、`swap`、ローカル変数を多用します。
- 分岐の飛び先は、命令の長さが変わるので計算し直す必要があります。

そこで、AS3 のスタックを模擬し、値を「まだ出力していない式の木」として持ちます。
代入・呼び出し・分岐など副作用のある命令の時点で、評価順を保って AS1 を出力します。

1. **解析パス**: 命令列を一度模擬実行し、スタック上の各受け手 (`this.a` など) が何に使われるか (代入先か、goto の対象か) を調べます。
2. **生成パス**: もう一度模擬実行して AS1 を出力します。受け手を出力する位置で、解析パスの結果を使って代入先の名前を積みます。これで StackSwap が要らなくなります。
3. 分岐先を AS1 のアクション位置に直し、DoAction を作ります。

スタックの要素は 3 種類です。

| 種類 | 内容 |
|---|---|
| `obj` | ムービークリップなどの参照 (`this`、`this.a.b`、`root`、`MouseEvent` など)。AS1 では値として積まない |
| `val` | まだ出力していない式の木。副作用が無いか (`pure`) と型 (文字列 / 数値 / 不明) を持つ |
| `mat` | AS1 のスタックに出力済みの値。再評価できる式 (`src`) を覚えておく (副作用の後は無効) |

分岐の合流点と分岐命令の直前では、スタック上の値をすべて AS1 のスタックに出力 (実体化) します。
AS1 のスタックも分岐をまたいで値を保つので、合流後も AS3 と同じ状態になります。

## 出力する命令とバージョン

出力する SWF のバージョンで使える命令だけを使います (SWF4 なら SWF4 の命令だけ)。

| 内容 | SWF4 | SWF5 | SWF6 以降 |
|---|---|---|---|
| 数値の定数 | 文字列で Push | 同左 | 同左 |
| true / false | `"1"` / `"0"` | Boolean で Push | 同左 |
| null / undefined | `""` | null / undefined で Push | 同左 |
| `==` / `!=` | 文字列と分かれば StringEquals、それ以外は Equals | Equals2 | Equals2 |
| `===` / `!==` | (同上) | Equals2 | StrictEquals |
| `<` `>` `<=` `>=` | Less (と Not)。オペランドを入れ替えられないときは引き算で比べる | Less、必要なら StackSwap | 同左 |
| `+` | 文字列と分かれば StringAdd、それ以外は Add | 同左 | 同左 |
| `%` | `a - b * int(a / b)` | Modulo | Modulo |
| `++` / `--` | `+ 1` / `- 1` | Increment / Decrement | 同左 |
| `dup` | 式の再評価 | 再評価できなければ PushDuplicate | 同左 |
| `swap` | 式の再評価 | 再評価できなければ StackSwap | 同左 |

SWF4 で再評価もできない `dup` / `swap` は変換できません (strict なら例外)。

## 参照と変数名

| AS3 | AS1 の変数名 / ターゲット |
|---|---|
| `this.x` | `x` |
| `this.a.b.x` | `a/b:x` |
| `root.x` | `/:x` |
| `parent.x` | `..:x` |
| `this["t" + i]` (実行時に決まる名前) | 文字列連結で組み立てる |
| `this.a.b` (ムービークリップとして使う) | `a/b` |

`this.a` が子のムービークリップか変数かは、使われ方で決めます (メソッドを呼べばムービークリップ、値として読めば変数)。

## 対応している書き方

| AS3 | AS1 |
|---|---|
| `x = 式` (`setproperty` / `initproperty`) | SetVariable |
| 表示プロパティ (下表) の読み書き | GetProperty / SetProperty |
| `gotoAndPlay(N)` / `gotoAndStop(N)` (自分、定数) | GotoFrame(N - 1) + Play / Stop |
| `gotoAndPlay("label")` (自分、定数) | GoToLabel + Play / Stop |
| `a.b.gotoAndPlay(式)` など | GotoFrame2 (`"a/b:" + 式`) |
| `play()` / `stop()` | Play / Stop |
| `a.b.play()` / `a.b.stop()` | SetTarget `"a/b"` + Play / Stop + SetTarget `""` (名前が実行時に決まるなら SetTarget2) |
| `navigateToURL(new URLRequest(url))` | GetURL2 (target は空文字) |
| `trace(x)` | Trace |
| `Math.random()` | `random(10000) / 10000` |
| `Math.floor(Math.random() * N)` | `random(N)` |
| `s.substr(start, len)` | StringExtract (開始位置は 1 始まりに直す。負の開始位置は末尾から) |
| `s.length` | StringLength |
| `MovieClip(x)` | `x` (キャストは何もしない) |
| `addEventListener(MouseEvent.CLICK, handler)` | ボタンに変換 ([[swfdowngrade.php]]) |
| `if` / `while` / `for` (14 種類の比較分岐、`iftrue` / `iffalse`、`jump`) | If / Jump |
| `return` | End (ボタンのハンドラでは末尾への Jump) |

何もしない命令: `label`、`popscope`、`pushscope`、`coerce`、`coerce_a`、`convert_d`、`convert_b`、`kill`、`nop`、デバッグ情報 (`debug`、`debugline`、`debugfile`、`bkpt`、`bkptline`、`timestamp`)。

### 表示プロパティ

| AS3 | AS1 のプロパティ番号 | 倍率 | 書き込み |
|---|---:|---:|---|
| `x` / `y` | 0 / 1 | 1 | 可 |
| `scaleX` / `scaleY` | 2 / 3 | 100 | 可 |
| `currentFrame` / `totalFrames` | 4 / 5 | 1 | 不可 |
| `alpha` | 6 | 100 | 可 |
| `visible` | 7 | 1 | 可 |
| `width` / `height` | 8 / 9 | 1 | 可 |
| `rotation` | 10 | 1 | 可 |
| `framesLoaded` | 12 | 1 | 不可 |
| `mouseX` / `mouseY` | 20 / 21 | 1 | 不可 |

AS3 の `scaleX`、`scaleY`、`alpha` は 1.0 が等倍、AS1 の `_xscale`、`_yscale`、`_alpha` は 100 が等倍なので、100 倍・100 分の 1 にします。

## ローカル変数

SWF4 にはレジスタが無いので、ローカル変数は次のどちらかで表します。

- **式の別名**: 変数を使う位置で、代入した式をもう一度評価します。次のどちらかの場合だけ使います。
  - どの代入も、代入から最後の使用までが一直線 (途中に分岐の合流点が無い) で、その間に式が読む変数への代入が無い。
  - 代入が 1 回だけで、メソッドの先頭から一直線の位置にあり、それ以降のどこにも式が読む変数への代入が無い。
- **一時変数**: それ以外 (分岐ごとに代入する、ループの中で使うなど) は、すべての代入を同じ変数 `__abc_local<番号>` に保存します。

## strict

既定 (strict) では、変換できない命令や書き方があると例外 (`IO_SWF_Exception`) で止まります。
strict を無効にすると (`swfdowngrade.php -S`)、STDERR に警告を出して、その命令を読み飛ばします。動作は元と変わる可能性があります。

AVM2 の命令ごとの対応状況は [[ActionScript]] にあります。

## ボタンのハンドラ

`addEventListener` のハンドラは、同じ変換器でボタンのアクションにします。違いは 2 点です。

- `this` をメインタイムラインとし、絶対パスで表す (`this.x` → `/:x`、`this.a.b.gotoAndPlay(2)` → `/a/b:2`)。
  ボタンのアクションは、ボタンを置いたタイムラインの文脈で動くためです。
- 途中の `return` は末尾への Jump にする。ボタンのアクション列の途中に End を置くと、そこで終わりと解釈されるためです。
