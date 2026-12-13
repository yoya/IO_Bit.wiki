[[Home]] > [[機能|API]]

# API リファレンス

`IO_Bit` クラス（[IO/Bit.php](https://github.com/yoya/IO_Bit/blob/master/IO/Bit.php)）の全公開メソッド一覧です。  
命名規則やカーソル・ビット順の仕様は [[設計|Design]]、実践的なコード例は [[使い方|Usage]] を参照してください。

---

## 目的別逆引き早見表

| やりたいこと | 使うメソッド |
|---|---|
| データをセット / 取り出す | `input($data)` / `output()` |
| 今の位置を知る / 戻す / 揃える | `getOffset()` / `incrementOffset()` / `setOffset()` / `byteAlign()` |
| まだ読めるデータがあるか確認 | `hasNextData()` |
| 1/2/3/4/8 バイト整数を読む | `getUI8` `getUI16BE` `getUI24BE` `getUI32BE` `getUI64BE`（`SI`/`LE` 版あり） |
| バイト列 / NUL 終端文字列を読む | `getData($len)` / `getDataUntil("\0")` |
| MSB / LSB でビット列を読む | `getUIBits($w)` `getSIBits($w)` / `getUIBitsLSB($w)` `getSIBitsLSB($w)` |
| 末尾にバイト・整数・ビットを書く | `putData()` `putUI*()` `putUIBits()` `putUIBitsLSB()` 等 |
| 指定位置の値を上書きする（長さの後書きなど） | `setUI8()` `setUI16BE()` `setUI32BE()` `setData()` `setUIBits()` 等 |
| 必要なビット数を計算する | `need_bits_unsigned($n)` / `need_bits_signed($n)` |
| 16 進ダンプで中身を確認する | `hexdump($offset, $length, $limit)` |

---

## データ入出力・カーソル操作

| メソッド | 引数 / デフォルト値 | 戻り値 | `byteAlign` | 説明 |
|---|---|---|---|---|
| `input($data)` | `$data`: `string` | `void` | — | `$_data` にバイナリ文字列を設定し、位置を `(0, 0)` に初期化する |
| `output($offset = 0)` | `$offset`: `int` (既定 `0`) | `string` | しない | 先頭から現在位置まで（`_bit_offset > 0` ならそのバイトを含む）を返す（※1） |
| `getOffset()` | なし | `array(int, int)` | しない | 現在位置を `array($byte_offset, $bit_offset)` で返す |
| `setOffset($byte_offset, $bit_offset)` | `int, int` | `bool` (`true`) | しない | 現在位置を指定のバイト・ビット位置に設定する。引数の範囲検査やビット位置の正規化は行わない |
| `incrementOffset($byte_offset, $bit_offset)` | `int, int` | `bool` (`true`) | しない | 現在位置を指定量だけ進める。負数や 8 以上のビット指定も繰り上がり・繰り下がりする |
| `byteAlign()` | なし | `void` | — | `_bit_offset > 0` の場合、`_byte_offset` を `+1` し `_bit_offset` を `0` に切り上げる |
| `hasNextData($byte_len = 1, $bit_len = 0)` | `int` (`1`), `int` (`0`) | `bool` | しない | 現在位置からさらに `$byte_len` バイト + `$bit_len` ビット以上のデータが残っているか判定する |

> [!NOTE]
> ※1 `output($offset)`: 出力範囲は先頭から現在位置まで (途中のビットを含むバイトまで) で、そのうち `$offset` バイト目からを返します。カーソルが末尾にあるときも `$offset` は適用されます。負の `$offset` は範囲の末尾から数えます (例: `input("ABCD")` で末尾まで進めたとき、`output(1)` は `"BCD"`、`output(-1)` は `"D"`)。

---

## 読み込み（`get*`）

指定された幅を読み取るためのデータが不足すると `IO_Bit_Exception` をスローします。幅 0 のビット読み込みは `0` を返します。`getDataUntil()` は区切りが見つからない場合も末尾まで読み、読み取った文字列を返します。

### 整数・バイト列・BCD

| メソッド | 引数 / 戻り値 | `byteAlign` | 説明 |
|---|---|---|---|
| `getUI8()` / `getSI8()` | `() -> int` | する | 8bit 符号無し (`0..255`) / 符号付き (`-128..127`) |
| `getUI16BE()` / `getSI16BE()` | `() -> int` | する | 16bit ビッグエンディアン符号無し / 符号付き |
| `getUI16LE()` / `getSI16LE()` | `() -> int` | する | 16bit リトルエンディアン符号無し / 符号付き |
| `getUI24BE()` / `getSI24BE()` | `() -> int` | する | 24bit ビッグエンディアン符号無し / 符号付き |
| `getUI24LE()` / `getSI24LE()` | `() -> int` | する | 24bit リトルエンディアン符号無し / 符号付き |
| `getUI32BE()` / `getSI32BE()` | `() -> int\|float` | する | 32bit ビッグエンディアン（32bit PHP では `2^31` 以上の `UI` は `float`） |
| `getUI32LE()` / `getSI32LE()` | `() -> int\|float` | する | 32bit リトルエンディアン（32bit PHP では `2^31` 以上の `UI` は `float`） |
| `getUI64BE()` / `getSI64BE()` | `() -> int\|float` | する | 64bit ビッグエンディアン（`UI` の `2^63` 以上は `float` になり精度低下） |
| `getUI64LE()` / `getSI64LE()` | `() -> int\|float` | する | 64bit リトルエンディアン（`UI` の `2^63` 以上は `float` になり精度低下） |
| `getUIBCD8()` | `() -> int` | する | 1 バイトのパックド BCD（例: `0x42` → `42`） |
| `getData($length)` | `int -> string` | する | `$length` バイトのバイト列を読み込む |
| `getDataUntil($delimiter)` | `string\|false\|null -> string` | する | `$delimiter` の手前までを読み、区切り文字列自体は読み飛ばす。見つからない場合、または `$delimiter` が `false`/`null` の場合は末尾まで読む |

### ビット単位

| メソッド | 引数 / 戻り値 | `byteAlign` | 説明 |
|---|---|---|---|
| `getUIBit()` | `() -> int` (`0\|1`) | しない | MSB-first で 1 ビット読む |
| `getUIBits($width)` | `int -> int` | しない | MSB-first で `$width` ビットの符号無し整数を読む |
| `getSIBits($width)` | `int -> int` | しない | MSB-first で `$width` ビットの符号付き整数（2 の補数）を読む（`$width <= 0` なら `0`） |
| `getUIBitLSB()` | `() -> int` (`0\|1`) | しない | LSB-first で 1 ビット読む |
| `getUIBitsLSB($width)` | `int -> int` | しない | LSB-first で `$width` ビットの符号無し整数を読む |
| `getSIBitsLSB($width)` | `int -> int` | しない | LSB-first で `$width` ビットの符号付き整数（2 の補数）を読む（`$width <= 0` なら `0`） |

---

## 書き込み（追記: `put*`）

バイト単位・BCD の `put*` は開始前に `byteAlign()` を呼び、`$_data` の **末尾に追記** します。  
ビット単位の `put*Bit*` は `byteAlign()` を呼ばず、現在位置に NUL 拡張しながら書き込みます。  
いずれのメソッドも成功時は `true` を返します（値の範囲検査は行いません）。

### 整数・バイト列・BCD

| メソッド | 引数 / デフォルト値 | 戻り値 | `byteAlign` | 説明 |
|---|---|---|---|---|
| `putUI8($value)` / `putSI8($value)` | `int` | `bool` | する | 8bit 整数を末尾に追記 |
| `putUI16BE($value)` / `putSI16BE($value)` | `int` | `bool` | する | 16bit ビッグエンディアン整数を末尾に追記 |
| `putUI16LE($value)` / `putSI16LE($value)` | `int` | `bool` | する | 16bit リトルエンディアン整数を末尾に追記 |
| `putUI32BE($value)` / `putSI32BE($value)` | `int` | `bool` | する | 32bit ビッグエンディアン整数を末尾に追記 |
| `putUI32LE($value)` / `putSI32LE($value)` | `int` | `bool` | する | 32bit リトルエンディアン整数を末尾に追記 |
| `putUIBCD8($value)` | `int` | `bool` | する | 0〜99 の値を 1 バイト BCD として末尾に追記 |
| `putData($data, $data_len = null, $pad_string = "\0")` | `string, ?int, string` | `bool` | する | バイト列を末尾に追記。`$data_len` 指定時は短い分を `$pad_string` で右埋め、長い分は切り詰め |

24 ビットと 64 ビットの `put*` メソッドはありません（代替方法は [[使い方|Usage]] の「24 ビット / 64 ビット整数の書き込みイディオム」を参照）。

### ビット単位

| メソッド | 引数 | 戻り値 | `byteAlign` | 説明 |
|---|---|---|---|---|
| `putUIBit($bit)` | `int` | `bool` | しない | MSB-first で 1 ビット書き込む（`$bit > 0` で 1 を立てる） |
| `putUIBits($value, $width)` | `int, int` | `bool` | しない | MSB-first で `$value` の下位 `$width` ビットを書き込む |
| `putSIBits($value, $width)` | `int, int` | `bool` | しない | MSB-first で符号付き `$value` を `$width` ビット（2 の補数）で書き込む |
| `putUIBitLSB($bit)` | `int` | `bool` | しない | LSB-first で 1 ビット書き込む（`$bit > 0` で 1 を立てる） |
| `putUIBitsLSB($value, $width)` | `int, int` | `bool` | しない | LSB-first で `$value` の下位 `$width` ビットを書き込む |
| `putSIBitsLSB($value, $width)` | `int, int` | `bool` | しない | LSB-first で符号付き `$value` を `$width` ビット（2 の補数）で書き込む |

---

## 上書き（位置を指定: `set*`）

`set*` 系はいずれも **`byteAlign()` を行わず、現在のカーソル位置を動かしません**。  
指定した位置が `$_data` の長さを超えている場合、間を NUL (`\x00`) で埋めてから書き込みます。

| メソッド | 引数 / デフォルト値 | 戻り値 | 説明 |
|---|---|---|---|
| `setUI8($value, $byte_offset)` | `int, int` | `bool` | `$byte_offset` の 1 バイトを上書き |
| `setUI16BE($value, $byte_offset)` | `int, int` | `bool` | `$byte_offset` から 2 バイト（BE）を上書き |
| `setUI16LE($value, $byte_offset)` | `int, int` | `bool` | `$byte_offset` から 2 バイト（LE）を上書き |
| `setUI32BE($value, $byte_offset)` | `int, int` | `bool` | `$byte_offset` から 4 バイト（BE）を上書き |
| `setUI32LE($value, $byte_offset)` | `int, int` | `bool` | `$byte_offset` から 4 バイト（LE）を上書き |
| `setData($data, $byte_offset, $data_len = null, $pad_string = "\0")` | `string, int, ?int, string` | `bool` | `$byte_offset` からバイト列を上書き。`$data_len` 指定時は `putData` と同様にパディング・切り詰め |
| `setUIBit($bit, $byte_offset, $bit_offset)` | `int, int, int` | `bool` | 指定位置の 1 ビット（MSB-first）を `1` (`$bit > 0`) または `0` (`$bit <= 0`) で上書き |
| `setUIBits($value, $width, $byte_offset, $bit_offset)` | `int, int, int, int` | `bool` | 指定位置から `$width` ビット（MSB-first）を上書き（バイト境界跨ぎ可、LSB 版はなし） |

---

## ユーティリティ・例外クラス

| メソッド / クラス | 引数 / デフォルト値 | 戻り値 | 説明 |
|---|---|---|---|
| `need_bits_unsigned($n)` | `int` | `int` | 符号無し整数 `$n` を表すのに必要な最小ビット数（`0` → `0`）。`$n < 0` で `IO_Bit_Exception` をスロー |
| `need_bits_signed($n)` | `int` | `int` | 符号付き整数 `$n`（2 の補数）を表すのに必要な最小ビット数（`-1`, `0` → `1`） |
| `hexdump($offset, $length, $limit = null)` | `int, int, ?int` | `void` | `$offset` から `$length` バイトの 16 進 + ASCII ダンプを標準出力へ表示。`$limit` 超過時は `...(truncated)...` で省略 |
| `IO_Bit_Exception` | `extends Exception` | — | データ不足・`need_bits_unsigned` の負数入力時にスローされる例外クラス（[IO/Bit/Exception.php](https://github.com/yoya/IO_Bit/blob/master/IO/Bit/Exception.php)） |
