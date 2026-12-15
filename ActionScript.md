[[Home]] > [[swfdowngrade.php]] > [[ActionScript]]

# ActionScript

SWF の中のスクリプトは 2 種類あります。

| | AS1 / AS2 | AS3 |
|---|---|---|
| タグ | DoAction (12)、DoInitAction (59)、ボタンと ClipActions の中 | DoABC (82) と SymbolClass (76) |
| 形式 | アクション (スタックマシンの命令列) | ABC (AVM2 のバイトコード、クラスとメソッド) |
| 解釈するクラス | `IO_SWF_Type_Action`、`IO_SWF_Tag_Action` | `IO_SWF_ABC`、`IO_SWF_ABC_Code` |
| 表示 | `swfdump.php`、`swfactiondump.php` | `swfdump.php` (`-A` で非表示)、`swfactiondump.php` |

AS3 を AS1 に変換する仕組みは [[AS3toAS1]] にあります。

以下の表は実装の命令表から書き出したものです。

## AS1 のアクション (`IO_SWF_Type_Action`)

解釈・作り直しできるアクションと、使える SWF バージョンです (101 種類)。表に無いコードは名前が分からないまま、バイト列で保持します。

| バージョン | アクション |
|---:|---|
| 4 | End (0x00), NextFrame (0x04), PreviousFrame (0x05), Play (0x06), Stop (0x07), ToggleQuality (0x08), StopSounds (0x09), Add (0x0A), Subtract (0x0B), Multiply (0x0C), Divide (0x0D), Equals (0x0E), Less (0x0F), And (0x10), Or (0x11), Not (0x12), StringEquals (0x13), StringLength (0x14), StringExtract (0x15), Pop (0x17), ToInteger (0x18), GetVariable (0x1C), SetVariable (0x1D), SetTarget2 (0x20), StringAdd (0x21), GetProperty (0x22), SetProperty (0x23), CloneSprite (0x24), RemoveSprite (0x25), Trace (0x26), StartDrag (0x27), EndDrag (0x28), StringLess (0x29), FSCommand2 (0x2D), RandomNumber (0x30), MBStringLength (0x31), CharToAscii (0x32), AsciiToChar (0x33), GetTime (0x34), MBStringExtract (0x35), MBCharToAscii (0x36), MBAsciiToChar (0x37), GotoFrame (0x81), GetURL (0x83), SetTarget (0x8B), GoToLabel (0x8C), WaitForFrame2 (0x8D), Push (0x96), Jump (0x99), GetURL2 (0x9A), If (0x9D), Call (0x9E), GotoFrame2 (0x9F) |
| 5 | Delete (0x3A), Delete2 (0x3B), DefineLocal (0x3C), CallFunction (0x3D), Return (0x3E), Modulo (0x3F), NewObject (0x40), DefineLocal2 (0x41), InitArray (0x42), InitObject (0x43), TypeOf (0x44), TargetPath (0x45), Enumerate (0x46), Add2 (0x47), Less2 (0x48), Equals2 (0x49), ToNumber (0x4A), ToString (0x4B), PushDuplicate (0x4C), StackSwap (0x4D), GetMember (0x4E), SetMember (0x4F), Increment (0x50), Decrement (0x51), CallMethod (0x52), NewMethod (0x53), BitAnd (0x60), BitOr (0x61), BitXOr (0x62), BitLShift (0x63), BitRShift (0x64), BitURShift (0x65), StoreRegister (0x87), ConstantPool (0x88), WaitForFrame (0x8A), With (0x94), DefineFunction (0x9B) |
| 6 | InstanceOf (0x54), Enumerate2 (0x55), StrictEquals (0x66), Greater (0x67), StringGreater (0x68), DefineFunction2 (0x8E) |
| 7 | Throw (0x2A), CastOp (0x2B), ImplementsOp (0x2C), Extends (0x69), Try (0x8F) |

## AVM2 の命令 (`IO_SWF_ABC_Code`)

命令表にある 167 命令のうち、AS1 に変換できるのは 72 命令です。
命令表は avm2overview.pdf と avmplus の opcodes.tbl にある命令です (float 型の命令と、Flash Player の内部でだけ使う命令を除く)。表に無いコードは、命令列の解析の時点で例外 (`unknown instruction:<番号>`) になります。

| | 命令 |
|---|---|
| 変換できる | bkpt (0x01), nop (0x02), kill (0x08), label (0x09), ifnlt (0x0c), ifnle (0x0d), ifngt (0x0e), ifnge (0x0f), jump (0x10), iftrue (0x11), iffalse (0x12), ifeq (0x13), ifne (0x14), iflt (0x15), ifle (0x16), ifgt (0x17), ifge (0x18), ifstricteq (0x19), ifstrictne (0x1a), popscope (0x1d), pushnull (0x20), pushundefined (0x21), pushbyte (0x24), pushshort (0x25), pushtrue (0x26), pushfalse (0x27), pop (0x29), dup (0x2a), swap (0x2b), pushstring (0x2c), pushdouble (0x2f), pushscope (0x30), callproperty (0x46), returnvoid (0x47), returnvalue (0x48), constructprop (0x4a), callpropvoid (0x4f), findpropstrict (0x5d), findproperty (0x5e), getlex (0x60), setproperty (0x61), getlocal (0x62), setlocal (0x63), getproperty (0x66), initproperty (0x68), convert_d (0x75), convert_b (0x76), coerce (0x80), coerce_a (0x82), negate (0x90), increment (0x91), decrement (0x93), not (0x96), add (0xa0), subtract (0xa1), multiply (0xa2), divide (0xa3), modulo (0xa4), increment_i (0xc0), decrement_i (0xc1), getlocal_0 (0xd0), getlocal_1 (0xd1), getlocal_2 (0xd2), getlocal_3 (0xd3), setlocal_1 (0xd5), setlocal_2 (0xd6), setlocal_3 (0xd7), debug (0xef), debugline (0xf0), debugfile (0xf1), bkptline (0xf2), timestamp (0xf3) |
| 解析だけできる (変換すると unsupported) | throw (0x03), getsuper (0x04), setsuper (0x05), dxns (0x06), dxnslate (0x07), lookupswitch (0x1b), pushwith (0x1c), nextname (0x1e), hasnext (0x1f), nextvalue (0x23), pushnan (0x28), pushint (0x2d), pushuint (0x2e), pushnamespace (0x31), hasnext2 (0x32), li8 (0x35), li16 (0x36), li32 (0x37), lf32 (0x38), lf64 (0x39), si8 (0x3a), si16 (0x3b), si32 (0x3c), sf32 (0x3d), sf64 (0x3e), newfunction (0x40), call (0x41), construct (0x42), callmethod (0x43), callstatic (0x44), callsuper (0x45), constructsuper (0x49), callproplex (0x4c), callsupervoid (0x4e), sxi1 (0x50), sxi8 (0x51), sxi16 (0x52), applytype (0x53), newobject (0x55), newarray (0x56), newactivation (0x57), newclass (0x58), getdescendants (0x59), newcatch (0x5a), finddef (0x5f), getglobalscope (0x64), getscopeobject (0x65), getouterscope (0x67), deleteproperty (0x6a), getslot (0x6c), setslot (0x6d), getglobalslot (0x6e), setglobalslot (0x6f), convert_s (0x70), esc_xelem (0x71), esc_xattr (0x72), convert_i (0x73), convert_u (0x74), convert_o (0x77), checkfilter (0x78), coerce_b (0x81), coerce_i (0x83), coerce_d (0x84), coerce_s (0x85), astype (0x86), astypelate (0x87), coerce_u (0x88), coerce_o (0x89), inclocal (0x92), declocal (0x94), typeof (0x95), bitnot (0x97), lshift (0xa5), rshift (0xa6), urshift (0xa7), bitand (0xa8), bitor (0xa9), bitxor (0xaa), equals (0xab), strictequals (0xac), lessthan (0xad), lessequals (0xae), greaterthan (0xaf), greaterequals (0xb0), instanceof (0xb1), istype (0xb2), istypelate (0xb3), in (0xb4), inclocal_i (0xc2), declocal_i (0xc3), negate_i (0xc4), add_i (0xc5), subtract_i (0xc6), multiply_i (0xc7), setlocal_0 (0xd4) |
