[[Home]] > [[機能|API]]

# 機能

公開メソッドの一覧です。名前の付け方と get / put / set の違いは [[設計|Design]]、コード例は [[利用方|Usage]] にあります。

## データと位置

| メソッド | 内容 |
|---|---|
| `input($data)` | データを入れ、位置を先頭に戻す |
| `output($offset = 0)` | 先頭から現在の位置まで (途中のビットを含むバイトまで) を返す |
| `getOffset()` | 位置を `array(バイト, ビット)` で返す |
| `setOffset($byte, $bit)` | 位置を設定する |
| `incrementOffset($byte, $bit)` | 位置を進める (負の値で戻る) |
| `byteAlign()` | 途中のビットがあれば、次のバイトの先頭に進める |
| `hasNextData($byte = 1, $bit = 0)` | その分のデータが残っているか |

## 読み込み

| メソッド | 内容 |
|---|---|
| `getUI8()` `getSI8()` | 8 ビット |
| `getUI16BE()` `getSI16BE()` `getUI16LE()` `getSI16LE()` | 16 ビット |
| `getUI24BE()` `getSI24BE()` `getUI24LE()` `getSI24LE()` | 24 ビット |
| `getUI32BE()` `getSI32BE()` `getUI32LE()` `getSI32LE()` | 32 ビット |
| `getUI64BE()` `getSI64BE()` `getUI64LE()` `getSI64LE()` | 64 ビット |
| `getUIBCD8()` | 1 バイトの BCD (二進化十進数) |
| `getData($length)` | バイト列 |
| `getDataUntil($delimiter)` | 区切り文字の手前までのバイト列。区切り文字は読み飛ばす。見つからなければ最後まで |
| `getUIBit()` `getUIBits($width)` `getSIBits($width)` | ビット (MSB から) |
| `getUIBitLSB()` `getUIBitsLSB($width)` `getSIBitsLSB($width)` | ビット (LSB から) |

## 書き込み (追記)

| メソッド | 内容 |
|---|---|
| `putUI8($v)` `putSI8($v)` | 8 ビット |
| `putUI16BE($v)` `putSI16BE($v)` `putUI16LE($v)` `putSI16LE($v)` | 16 ビット |
| `putUI32BE($v)` `putSI32BE($v)` `putUI32LE($v)` `putSI32LE($v)` | 32 ビット |
| `putUIBCD8($v)` | 1 バイトの BCD |
| `putData($data, $length = null, $pad = "\0")` | バイト列。`$length` を指定すると、足りない分を `$pad` で埋め、長い分は切る |
| `putUIBit($bit)` `putUIBits($v, $width)` `putSIBits($v, $width)` | ビット (MSB から) |
| `putUIBitLSB($bit)` `putUIBitsLSB($v, $width)` `putSIBitsLSB($v, $width)` | ビット (LSB から) |

24 ビットと 64 ビットの `put` はありません。

## 上書き (位置を指定)

| メソッド | 内容 |
|---|---|
| `setUI8($v, $byte)` | 8 ビット |
| `setUI16BE($v, $byte)` `setUI16LE($v, $byte)` | 16 ビット |
| `setUI32BE($v, $byte)` `setUI32LE($v, $byte)` | 32 ビット |
| `setData($data, $byte, $length = null, $pad = "\0")` | バイト列 |
| `setUIBit($bit, $byte, $bit_offset)` `setUIBits($v, $width, $byte, $bit_offset)` | ビット (MSB から) |

## その他

| メソッド | 内容 |
|---|---|
| `need_bits_unsigned($n)` | 符号無しで `$n` を表すのに必要なビット数 (0 なら 0)。負の値は例外 |
| `need_bits_signed($n)` | 符号付き (2 の補数) で `$n` を表すのに必要なビット数 |
| `hexdump($offset, $length, $limit = null)` | 16 進ダンプを表示する。`$limit` を超えた分は省略する |
