[[Home]] > [[利用方|Usage]]

# 利用方

メソッドの一覧は [[機能|API]]、位置やバイト境界の決まりは [[設計|Design]] にあります。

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
