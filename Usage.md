[[Home]] > [[使い方|Usage]]

# 使い方と実践レシピ集

PHP 例は `IO/Bit.php` を `include_path` から読める手動配置を前提にしています。Composer を使う場合は、各例の読み込み行をプロジェクトの `vendor/autoload.php` の読み込みに置き換えてください。

メソッドの網羅的なリファレンスは [[機能|API]]、内部モデルやビット順・バイト境界のルールは [[設計|Design]] を参照してください。

---

## 1. 基本の読み込み（PNG シグネチャと IHDR チャンク）

先頭から順番にバイト列とビッグエンディアン整数を読み進める基本パターンです。データが途中で切れていた場合に備え、`IO_Bit_Exception` を捕捉できます。

```php
<?php
require_once 'IO/Bit.php';

$bit = new IO_Bit();
$data = file_get_contents('test.png');
if ($data === false) {
    throw new RuntimeException('Cannot read test.png');
}
$bit->input($data);

try {
    $signature = $bit->getData(8);   // "\x89PNG\r\n\x1a\n"
    $length    = $bit->getUI32BE();  // 13 (IHDR の長さ)
    $type      = $bit->getData(4);   // "IHDR"
    if ($signature !== "\x89PNG\r\n\x1a\n" || $length !== 13 || $type !== 'IHDR') {
        throw new IO_Bit_Exception('Invalid PNG signature or IHDR');
    }
    $width     = $bit->getUI32BE();  // 画像幅
    $height    = $bit->getUI32BE();  // 画像高さ
    $depth     = $bit->getUI8();     // ビット深度
    $colorType = $bit->getUI8();     // カラータイプ
} catch (IO_Bit_Exception $e) {
    // 読み込みに必要なバイト数が足りなかった場合
    error_log('Broken PNG header: ' . $e->getMessage());
}
```

---

## 2. 基本の書き込みと `output()`

`put*` 系で順に書き込み、最後に `output()` でバイナリ文字列を取り出します。`putUI*` はビッグエンディアン (`BE`) とリトルエンディアン (`LE`) を混在させることもできます。

```php
<?php
require_once 'IO/Bit.php';

$bit = new IO_Bit();
$bit->putUI8(0x47);
$bit->putUI16LE(0x1234);   // リトルエンディアン: \x34\x12
$bit->putData("abc");
$data = $bit->output();    // "\x47\x34\x12abc"
```

---

## 3. 長さを後から書き戻す（Backpatching パターン）

ISOBMFF (MP4) の Box や PNG/RIFF チャンクのように、**中身をすべて書き終わるまで先頭の長さフィールドが決まらない** ケースでは、仮の `0` を書いてから `set*` で書き戻します。

![長さの後書きパターンの模式図](images/backpatch-length-pattern.png)

模式図では 12 バイトの配置を使い、以下のコード例では互換ブランドなどを含む 28 バイトの box を書き出します。

```php
<?php
require_once 'IO/Bit.php';

$bit = new IO_Bit();
list($startOffset) = $bit->getOffset(); // 開始位置を控える (ここでは 0)
$bit->putUI32BE(0);                  // 長さの仮置き (4 バイト)
$bit->putData("ftyp");
$bit->putData("isom");
$bit->putUI32BE(0x00000200);
$bit->putData("isomiso2mp41");

list($endOffset) = $bit->getOffset();
$boxSize = $endOffset - $startOffset;
$bit->setUI32BE($boxSize, $startOffset); // カーソルを末尾に保ったまま先頭を上書き

$data = $bit->output(); // 先頭 4 バイトが "\x00\x00\x00\x1c" (28) になる
```

> [!TIP]
> ネストしたチャンク・Box を書くときは、各階層で `list($startOffset) = $bit->getOffset()` をローカル変数に保持しておけば、内側・外側の順に安全にサイズを書き戻せます。

---

## 4. 可変長ビットフィールドの読み書き（SWF `RECT` 型）

値が収まる最小ビット幅を `need_bits_signed()`（または `need_bits_unsigned()`）で求め、最初にビット幅を書いてから各値をパッキングする実例です。  
ビット列のあとにバイト単位のデータが続く場合は、読み書きの双方が `byteAlign()`（またはバイト系メソッドの自動アライン）でバイト境界に揃います。

```php
<?php
require_once 'IO/Bit.php';

$xmin = -100;
$xmax = 5000;
$ymin = 0;
$ymax = 3200;

$nb = new IO_Bit();
$nbits = max(
    $nb->need_bits_signed($xmin),
    $nb->need_bits_signed($xmax),
    $nb->need_bits_signed($ymin),
    $nb->need_bits_signed($ymax)
); // 14

$w = new IO_Bit();
$w->putUIBits($nbits, 5);      // 幅を 5 ビットで書く
$w->putSIBits($xmin, $nbits);
$w->putSIBits($xmax, $nbits);
$w->putSIBits($ymin, $nbits);
$w->putSIBits($ymax, $nbits);
$data = $w->output();          // 5 + 14*4 = 61 ビット → 8 バイト (残り 3 ビットは 0)

$r = new IO_Bit();
$r->input($data);
$n = $r->getUIBits(5);         // 14
$vals = array(
    $r->getSIBits($n),         // -100
    $r->getSIBits($n),         // 5000
    $r->getSIBits($n),         // 0
    $r->getSIBits($n),         // 3200
);
$r->byteAlign();               // 次のバイト境界へ揃える
```

---

## 5. LSB-first ビットオーダーの読み書き（GIF / Deflate / WebP VP8L）

GIF の LZW コード列や Deflate、WebP VP8L のように **1 バイト内の下位ビットから順に詰める** フォーマットでは、`*LSB` メソッドを使います。

![LSB-first の書き込み順。3ビットの値3は最初のバイトの b0〜b2、7ビットの値22は最初のバイトの b3〜b7 と次のバイトの b0〜b1 に入る](images/lsb-fields-across-bytes.png)

図の各バイトは書き込み順（b0 から b7）で並べています。2つ目の値を書き終えたときのカーソルは `(1, 2)` です。`output()` は次のバイトの未使用6ビットも含めて2バイトを返します。

```php
<?php
require_once 'IO/Bit.php';

// LSB-first で 3bit + 7bit を書き込む
$w = new IO_Bit();
$w->putUIBitsLSB(3, 3);    // b0, b1, b2 の順に 1, 1, 0
$w->putUIBitsLSB(22, 7);   // Byte 0 の b3 から 0, 1, 1, 0, 1、Byte 1 に 0, 0
$data = $w->output();      // "\xb3\x00" (0xB3 = 10110_011)

$r = new IO_Bit();
$r->input($data);
$v1 = $r->getUIBitsLSB(3); // 3
$v2 = $r->getUIBitsLSB(7); // 22
```

> [!NOTE]
> 同じ `3` (3bit) と `22` (7bit) を MSB-first (`putUIBits`) で書くと出力は `"\x65\x80"` になります。ビット順を間違えるとまったく異なるバイト列になるため、仕様書が **MSB-first / LSB-first のどちらを採用しているか** 最初に確認してください（図解は [[設計|Design]] を参照）。

---

## 6. 位置の移動・先読み・巻き戻し

JPEG マーカーの走査や、先頭バイトを覗いてから別パーサに処理を委ねるときに、`incrementOffset()` / `setOffset()` / `hasNextData()` を使います。

```php
<?php
require_once 'IO/Bit.php';

$r = new IO_Bit();
$r->input("\xff\xd8\xff\xe0\x00\x10");

// 1. 先読みしてから 2 バイト戻る
$tag = $r->getUI16BE();        // 0xffd8 (SOI)
$marker = $r->getUI16BE();     // 0xffe0 (APP0)
$r->incrementOffset(-2, 0);    // APP0 マーカーの先頭へ 2 バイト巻き戻す
$reRead = $r->getUI16BE();     // 0xffe0

// 2. 残りデータを確認しながらループする
while ($r->hasNextData(2)) {
    $val = $r->getUI16BE();    // 0x0010
}

// 3. 任意の (バイト, ビット) 位置へ直接ジャンプする
$r->setOffset(0, 0);           // 先頭に戻る
```

---

## 7. 区切り文字列までの読み込みと固定長文字列の書き込み

### NUL 終端文字列 (C string) の読み込み (`getDataUntil`)

`getDataUntil($delimiter)` は、区切り文字列の手前までを返し、区切り文字列自体は読み飛ばします。PNG のテキストチャンク (`tEXt`) のキーワードや、パス名・C 文字列の読み込みに便利です。

```php
<?php
require_once 'IO/Bit.php';

$r = new IO_Bit();
$r->input("Title\x00Hello World");
$keyword = $r->getDataUntil("\x00"); // "Title" (NUL は消費される)
$rest    = $r->getDataUntil(false);  // "Hello World" (残り全部を読む)
```

### 固定長・パディング付きの書き込み (`putData` / `setData`)

`putData()` の第2引数または `setData()` の第3引数に `$data_len` を指定すると、短い場合は `$pad_string`（既定 `\0`）で右側を埋め、長い場合は切り詰めます。

```php
<?php
require_once 'IO/Bit.php';

$w = new IO_Bit();
$w->putData("ABC", 6);         // "ABC\x00\x00\x00" (6 バイトにパディング)
$w->putData("ABCDEFGH", 4);    // "ABCD" (4 バイトに切り詰め)
```

---

## 8. 24 ビット / 64 ビット整数の書き込みイディオム

`IO_Bit` には `getUI24*` / `getUI64*` はありますが、`putUI24*` / `putUI64*` は用意されていません。次のように 8bit / 16bit / 32bit を組み合わせて書き込みます。

```php
<?php
require_once 'IO/Bit.php';

$w = new IO_Bit();

// 24bit ビッグエンディアン (例: FLV タグのデータサイズ 0x010203)
$v24 = 0x010203;
$w->putUI8(($v24 >> 16) & 0xff);
$w->putUI16BE($v24 & 0xffff);

// 24bit リトルエンディアン (例: 0x010203 → \x03\x02\x01)
$w->putUI16LE($v24 & 0xffff);
$w->putUI8(($v24 >> 16) & 0xff);

// 64bit ビッグエンディアン (64bit PHP 上、例: 0x0000000100000002)
$v64 = 0x0000000100000002;
$w->putUI32BE(($v64 >> 32) & 0xffffffff);
$w->putUI32BE($v64 & 0xffffffff);
```

---

## 9. BCD（二進化十進数）と 16 進ダンプデバッグ

### BCD (`getUIBCD8` / `putUIBCD8`)

1 バイトの上位 4bit と下位 4bit でそれぞれ 10 進数 1 桁を表す形式です（例: `0x26` ↔ `26`）。読み込み時は各桁が 0〜9 か検証しないため、必要なら呼び出し側で確認します。

```php
<?php
require_once 'IO/Bit.php';

$w = new IO_Bit();
$w->putUIBCD8(59);             // "\x59"
$r = new IO_Bit();
$r->input($w->output());
echo $r->getUIBCD8();          // 59
```

### 16 進ダンプ (`hexdump`)

バイナリのデバッグ時に特定範囲を 16 進 + ASCII で標準出力へ表示できます。第 3 引数 `$limit` を渡すと長いデータのダンプを途中で打ち切れます。

```php
<?php
require_once 'IO/Bit.php';

$bit = new IO_Bit();
$bit->input("Hello, IO_Bit! Binary dump test.");
$bit->hexdump(0, 32, 16);
```

出力例:

```text
             0  1  2  3  4  5  6  7   8  9  a  b  c  d  e  f  0123456789abcdef
0x00000000  48 65 6c 6c 6f 2c 20 49  4f 5f 42 69 74 21 20 42  Hello, IO_Bit! B
...(truncated)...
```

---

## 10. コマンドラインサンプル (`sample/`)

リポジトリ内の `sample/` ディレクトリに、ビット幅を指定してビット列を書き出す・読み出す CLI スクリプトがあります（パイプ・標準入力 `-` にも対応）。

```sh
# "幅:値" の組を並べてバイナリを生成し、別のコマンドで読み戻す
php sample/iobit_put.php 1:0 2:1 3:7 4:0 5:31 6:46 7:6 8:135 | php sample/iobit_get.php - 1 2 3 4 5 6 7 8
# 出力: 1:0 2:1 3:7 4:0 5:31 6:46 7:6 8:135
```
