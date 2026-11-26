# 紹介

IO_Bit は、バイナリをバイト単位・ビット単位で読み書きする PHP ライブラリです。
画像・動画・音声などのファイル形式を PHP で解釈・編集するための土台として作りました。

次の IO_* ライブラリが IO_Bit を使っています。

- 画像: [IO_PNG](https://github.com/yoya/IO_PNG), [IO_JPEG](https://github.com/yoya/IO_JPEG), [IO_GIF](https://github.com/yoya/IO_GIF), [IO_TIFF](https://github.com/yoya/IO_TIFF), [IO_WebP](https://github.com/yoya/IO_WebP), [IO_HEIF](https://github.com/yoya/IO_HEIF), [IO_AVIF](https://github.com/yoya/IO_AVIF), [IO_Exif](https://github.com/yoya/IO_Exif), [IO_ICC](https://github.com/yoya/IO_ICC)
- 動画: [IO_ISOBMFF](https://github.com/yoya/IO_ISOBMFF), [IO_FLV](https://github.com/yoya/IO_FLV), [IO_HEVC](https://github.com/yoya/IO_HEVC), [IO_AV1](https://github.com/yoya/IO_AV1)
- 音声: [IO_MIDI](https://github.com/yoya/IO_MIDI), [IO_SoundFont](https://github.com/yoya/IO_SoundFont)
- Flash: [IO_SWF](https://github.com/yoya/IO_SWF)

ライセンスは MIT です。

# 概要

## インストール

composer でも、PHP の include_path に置いても動きます。必要なのは PHP 本体だけです。

```
% composer require yoya/io_bit
```

```
% git clone https://github.com/yoya/IO_Bit.git
% cp -r IO_Bit/IO <PHP_INCLUDE_DIR>/.
```

## できること

- 整数の読み書き: 8 / 16 / 24 / 32 / 64 ビット、符号無し・符号付き、ビッグエンディアン・リトルエンディアン
- ビット単位の読み書き: 任意のビット幅、符号無し・符号付き、MSB から・LSB から
- バイト列の読み書き、区切り文字までの読み込み
- 読み書きの位置の移動 (戻る・進む・バイト境界への切り上げ)
- 位置を指定した上書き (長さなどを後から書き戻す)
- 16 進ダンプの表示

# 設計

## データと位置

`IO_Bit` は 1 つのクラスで、次の 3 つを持ちます。

| プロパティ | 内容 |
|---|---|
| `_data` | バイナリデータ (PHP の文字列) |
| `_byte_offset` | 読み書きする位置 (バイト) |
| `_bit_offset` | 読み書きする位置 (バイト内のビット、0〜7) |

読み込みと書き込みで同じ位置を使います。1 つのオブジェクトを、読み込み用か書き込み用のどちらかとして使うのが基本です。

## メソッドの名前

| 部分 | 意味 |
|---|---|
| `get` / `put` / `set` | 読み込み / 書き込み (追記) / 位置を指定した上書き |
| `UI` / `SI` | 符号無し / 符号付き (2 の補数) |
| `8` `16` `24` `32` `64` | ビット数 |
| `BE` / `LE` | ビッグエンディアン / リトルエンディアン |
| `Bit` / `Bits` | 1 ビット / 指定した幅のビット列。末尾に `LSB` が付くと LSB から、無いと MSB から |
| `Data` | バイト列 |

## 3 種類の操作

- **get**: 現在の位置から読み、位置を進めます。データが足りないときは `IO_Bit_Exception` を投げます。
- **put**: 書いて位置を進めます。バイト単位の `put*` はデータの末尾に追記し、ビット単位の `put*Bit*` は現在の位置に書きます。どちらも成功すると `true` を返します。
- **set**: 引数で指定した位置に上書きします。現在の位置は動きません。データより先を指定すると、間を NUL で埋めて伸ばします。

## バイト境界

バイト単位の操作 (`getUI8`, `getData`, `putUI16BE` など) は、始める前に `byteAlign()` で位置をバイト境界に切り上げます。
ビット単位の読み書きの途中でバイト単位の操作をすると、残りのビットは読み飛ばされます (書き込みでは 0 になります)。

## ビットの順番

- MSB から (`getUIBits` など): 1 バイトの最上位ビットから順に読み書きします。SWF や HEVC などの形式で使います。
- LSB から (`getUIBitsLSB` など): 1 バイトの最下位ビットから順に読み書きします。GIF の LZW、WebP (VP8L)、Deflate などで使います。

# 利用方

## 読み込み

PNG のシグネチャと最初のチャンク (IHDR) を読む例です。

```php
require_once 'IO/Bit.php';

$bit = new IO_Bit();
$bit->input(file_get_contents('test.png'));
$signature = $bit->getData(8);   // "\x89PNG\r\n\x1a\n"
$length = $bit->getUI32BE();     // 13
$type   = $bit->getData(4);      // "IHDR"
$width  = $bit->getUI32BE();
$height = $bit->getUI32BE();
```

## 書き込み

```php
$bit = new IO_Bit();
$bit->putUI8(0x47);
$bit->putUI16LE(0x1234);
$bit->putData("abc");
$data = $bit->output();          // "\x47\x34\x12abc"
```

## 長さを後から書き戻す

中身を書き終えるまで長さが分からないときは、仮の値を書いておき、`set*` で書き戻します (IO_ISOBMFF の box など)。

```php
$bit = new IO_Bit();
$bit->putUI32BE(0);                       // 長さの仮置き
$bit->putData("ftyp");
$bit->putData("isom");
list($length, $dummy) = $bit->getOffset();
$bit->setUI32BE($length, 0);              // 先頭に長さを書く
$bit->output();                           // "\x00\x00\x00\x0cftypisom"
```

## ビットフィールド

値の幅を `need_bits_signed()` で求め、その幅で書く例です (SWF の RECT と同じ形)。

```php
$nbits = max($bit->need_bits_signed(-100), $bit->need_bits_signed(5000));  // 14

$w = new IO_Bit();
$w->putUIBits($nbits, 5);        // 幅を 5 ビットで
$w->putSIBits(-100, $nbits);
$w->putSIBits(5000, $nbits);
$data = $w->output();            // 5 + 14 + 14 = 33 ビット → 5 バイト

$r = new IO_Bit();
$r->input($data);
$n = $r->getUIBits(5);           // 14
$r->getSIBits($n);               // -100
$r->getSIBits($n);               // 5000
```

## 位置の移動

```php
$r = new IO_Bit();
$r->input("\x01\x02\x03\x04");
$r->getUI16BE();                 // 0x0102
$r->incrementOffset(-1, 0);      // 1 バイト戻る
$r->getUI8();                    // 0x02
$r->hasNextData(2);              // true  (あと 2 バイト読める)
$r->hasNextData(3);              // false
```

マーカーを探すときなど、読みすぎた分を戻すのによく使います。

## サンプル

`sample/` に、ビット幅を指定して書く・読むスクリプトがあります。

```
% php sample/iobit_put.php 1:0 2:1 3:7 4:0 5:31 6:46 7:6 8:135 > out.bin
% php sample/iobit_get.php out.bin 1 2 3 4 5 6 7 8
1:0 2:1 3:7 4:0 5:31 6:46 7:6 8:135
```

# 機能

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

# 実装詳細

## 位置の計算

`incrementOffset()` は、位置をビット数に直して足し、バイトとビットに分け直します。
ビットに負の値や 8 以上の値を渡しても正しく繰り上がり・繰り下がりします。

## 書き込み位置

- バイト単位の `put*` は `_data` の末尾に追記し、位置を書いたバイト数だけ進めます。
- ビット単位の `put*Bit*` は、現在の位置のバイトが無ければ NUL で伸ばしてから、そのビットを立てます。
- 書き込み用のオブジェクトでは、バイト単位で書く時点で末尾と現在の位置が一致するので、どちらの書き方を混ぜても問題ありません。
  `input()` したデータや `setOffset()` で戻した位置では一致しないので、途中を書き換えるには `set*` を使ってください。

## 64 ビット整数

- 32 ビットずつ読んで組み立てます。符号付きは上位 32 ビットを符号付きで読むので、64 ビット PHP では `PHP_INT_MIN`〜`PHP_INT_MAX` を正確に返します。
- 符号無しで 2^63 以上の値は PHP の整数に収まらないので float になり、精度が落ちます。
- 32 ビット PHP では、32 ビットの符号無しで 2^31 以上の値も float で返します。

## エラー

- 読み込みでデータが足りないときだけ `IO_Bit_Exception` を投げます。メッセージには、メソッド名、データの長さ、位置、必要な長さが入ります。
- 書き込みでは値の範囲を確かめません。範囲を超えた値は正しく書かれません (多くは、その幅に収まる下位のビットだけが書かれます)。

## テスト

```
% php tests/run.php
```

依存の無い回帰テストです。失敗すると終了コード 1 を返します。

## 既知の制限

- 読み込みと書き込みで位置を共有するので、1 つのオブジェクトで読み書きを混ぜると分かりにくくなります。
- `output()` は現在の位置までしか返しません。位置を戻したあとに呼ぶと、データの一部しか返りません。
- 書き込む値や位置の範囲を確かめません。
