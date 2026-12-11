# IO_Bit Wiki

**IO_Bit** は、バイナリデータを **バイト単位・ビット単位** で読み書きするための PHP ライブラリです。  
画像・動画・音声などのバイナリフォーマットを PHP で解釈・生成・編集するための共通基盤として開発されました（現在 v4.0.0 / MIT ライセンス / 外部ライブラリ依存なし）。

![IO_Bit 全体像](images/iobit-overview.png)

---

## なぜ IO_Bit を使うのか

PHP 標準の `unpack()` / `pack()` / `substr()` だけでもバイナリ処理は書けますが、実フォーマットを扱うと次のような手間が発生します。

- **カーソル位置の管理が煩雑**: 読み進めるたびにオフセット変数を加算し、残りバイト数の境界チェックを毎回書く必要がある
- **ビット単位の入出力が標準にない**: 1〜数十ビットのビットフィールド（MSB-first / LSB-first、バイト跨ぎ、符号付き 2 の補数）を自前でビット演算するとバグりやすい
- **エンディアンや 24bit・BCD がバラバラ**: フォーマットごとに BE / LE・符号あり/なし・24bit 整数などが混在する
- **サイズやチェックサムの後書き**: チャンクや Box の先頭に「後続データの長さ」を書く際、一旦仮置きしてから先頭を書き戻す処理が必要になる

`IO_Bit` はこれらを **1 つのクラスとシンプルなカーソルモデル** にまとめ、バイナリパーサ・ビルダーを素直に書けるようにしています。

---

## 採用ライブラリ（IO_* エコシステム）

yoya アカウントの公開リポジトリのうち、PHP 版の `IO_Bit` を使う27件です。読み書きを直接呼ぶライブラリと、親クラスを通じて使うライブラリがあります。

| 分野 | ライブラリ | 主に使われる IO_Bit の機能 |
|---|---|---|
| **画像** | [IO_PNG](https://github.com/yoya/IO_PNG), [IO_JPEG](https://github.com/yoya/IO_JPEG), [IO_JPEGXR](https://github.com/yoya/IO_JPEGXR), [IO_JPEG2000](https://github.com/yoya/IO_JPEG2000), [IO_GIF](https://github.com/yoya/IO_GIF), [IO_TIFF](https://github.com/yoya/IO_TIFF), [IO_WebP](https://github.com/yoya/IO_WebP), [IO_HEIF](https://github.com/yoya/IO_HEIF), [IO_AVIF](https://github.com/yoya/IO_AVIF), [IO_Exif](https://github.com/yoya/IO_Exif), [IO_ICC](https://github.com/yoya/IO_ICC) | BE/LE 整数、マーカー探索での `incrementOffset` 戻り、GIF/WebP の LSB ビット列、`set*` によるチャンク長書き戻し、JPEG 2000 の XLBox (64bit 長) の `getUI64BE` |
| **動画** | [IO_ISOBMFF](https://github.com/yoya/IO_ISOBMFF), [IO_FLV](https://github.com/yoya/IO_FLV), [IO_F4V](https://github.com/yoya/IO_F4V), [IO_HEVC](https://github.com/yoya/IO_HEVC), [IO_AV1](https://github.com/yoya/IO_AV1), [IO_VP6](https://github.com/yoya/IO_VP6), [IO_Matroska](https://github.com/yoya/IO_Matroska) | 24/32/64bit 整数、ISOBMFF Box の `setUI32BE` 書き戻し、HEVC・AV1・VP6 のビットフィールド、Matroska (EBML) の可変長整数の `getUI8` による読み込み |
| **音声** | [IO_MIDI](https://github.com/yoya/IO_MIDI), [IO_MFi](https://github.com/yoya/IO_MFi), [IO_SMAF](https://github.com/yoya/IO_SMAF), [IO_SoundFont](https://github.com/yoya/IO_SoundFont), [IO_WAV](https://github.com/yoya/IO_WAV) | BE/LE 整数、チャンクサイズ、バイト列の読み込み |
| **Flash** | [IO_SWF](https://github.com/yoya/IO_SWF) | LE 整数、MSB ビットフィールド（`RECT` 等での `need_bits_signed` / `putSIBits`）、`byteAlign` |
| **フォント** | [IO_TTF](https://github.com/yoya/IO_TTF) | テーブルディレクトリのオフセットや長さを `getUI32BE()` で読み込み |
| **アーカイブ・圧縮** | [IO_Zip](https://github.com/yoya/IO_Zip), [IO_Zlib](https://github.com/yoya/IO_Zlib) | ZIP ヘッダの LE 整数、Deflate ブロックの LSB ビット列 |

`IO_HEIF` は親クラスの box 処理に加え、独自の HEVC 変換処理でも `IO_Bit` を使います。`IO_AVIF` は Composer で `yoya/io_bit` を直接要求し、`IO_F4V` と同様に box 処理を `IO_ISOBMFF` から継承します。`IO_JPEGXR` は `IO_TIFF` を継承します。

```mermaid
flowchart LR
    AVIF["IO_AVIF"] --> BMFF["IO_ISOBMFF"]
    F4V["IO_F4V"] --> BMFF
    HEIF["IO_HEIF"] --> BMFF
    JPEGXR["IO_JPEGXR"] --> TIFF["IO_TIFF"]
    HEIF --> BIT["IO_Bit"]
    BMFF --> BIT
    TIFF --> BIT
```

矢印は継承または実装からの利用を表します。Composer の依存宣言は各リポジトリの `composer.json` を参照してください。

---

## 動作環境とインストール

- **動作環境**: PHP 5.1.0 以上（PHP 8.x 対応、外部拡張・依存ライブラリ不要）
- **ライセンス**: MIT License

### Composer でインストール

```sh
composer require yoya/io_bit
```

### 手動配置（git clone / include_path）

```sh
git clone https://github.com/yoya/IO_Bit.git
cp -r IO_Bit/IO <PHP_INCLUDE_DIR>/.
```

Composer を使わない場合は `require_once 'IO/Bit.php';` で読み込めます（`IO/Bit/Exception.php` は内部で自動読み込みされます）。

---

## クイックスタート

Composer でインストールしたプロジェクトのルートに次のスクリプトを置きます。手動配置の場合は読み込み行を `require_once 'IO/Bit.php';` に置き換えます。

```php
<?php
require_once dirname(__FILE__) . '/vendor/autoload.php';

// 1. バイナリを書き込む
$writer = new IO_Bit();
$writer->putUI8(0x47);          // 8bit 符号なし整数
$writer->putUI16BE(0x1234);     // 16bit ビッグエンディアン
$writer->putUIBits(5, 3);       // MSB から 3bit (101)
$writer->putSIBits(-2, 5);      // MSB から 5bit 符号付き (11110) → 合わせて 10111110 = 0xbe
$data = $writer->output();      // "\x47\x12\x34\xbe"

// 2. バイナリを読み込む
$reader = new IO_Bit();
$reader->input($data);
var_dump($reader->getUI8());      // int(71)   = 0x47
var_dump($reader->getUI16BE());   // int(4660) = 0x1234
var_dump($reader->getUIBits(3));  // int(5)
var_dump($reader->getSIBits(5));  // int(-2)
```

---

## できること一覧

- **整数の入出力**: 読み込みは 8 / 16 / 24 / 32 / 64 ビット、書き込みは 8 / 16 / 32 ビット。符号無し (`UI`)・符号付き (`SI`)、ビッグエンディアン (`BE`)・リトルエンディアン (`LE`)、1 バイト BCD (`UIBCD8`)
- **ビット単位の読み書き**: PHP の整数幅と表現範囲に収まるビットフィールド、符号無し・符号付き（2 の補数）、MSB-first と LSB-first 両対応
- **バイト列の読み書き**: 固定長読み込み・パディング付き書き込み・区切り文字列までの読み込み (`getDataUntil`)
- **柔軟なカーソル移動**: 現在位置の取得/設定、バイト・ビット単位の前後移動 (`incrementOffset`)、バイト境界切り上げ (`byteAlign`)、残量判定 (`hasNextData`)
- **ランダム位置の上書き**: `set*` 系で現在カーソルを動かさず任意の位置を書き換え（長さフィールドの後書きなど）
- **デバッグ支援**: 16 進 + ASCII ダンプ表示 (`hexdump`)、必要ビット幅計算 (`need_bits_unsigned` / `need_bits_signed`)

---

## ページ一覧

| ページ | 内容 |
|---|---|
| [[設計\|Design]] | 内部構造（`_data` とカーソル）、`get`/`put`/`set` の違い、`byteAlign()`、MSB/LSB ビット順、エンディアン・2 の補数、64bit 整数と既知の制限 |
| [[使い方\|Usage]] | PNG・ISOBMFF・SWF・GIF/WebP・JPEG 風の実践コード例、長さの後書き、区切り読み込み、24/64bit 書き込みイディオム、CLI サンプル |
| [[機能\|API]] | 全公開メソッドのリファレンス（引数・戻り値・`byteAlign` の有無・例外条件）と目的別の逆引き早見表 |

---

## テストの実行

リポジトリには依存なしの回帰テストが含まれています。失敗すると終了コード `1` を返します。

```sh
php tests/run.php
```

## 同じ 96 を上位ビットから読むか、下位ビットから読むか

1 バイト `0x96` を紙の上で `10010110` と書く。上位ビットから 3 個なら読む順は `1,0,0`、先頭を値の上位とすれば結果は 4。下位ビットからなら `0,1,1`、先頭を値の下位とすれば `0×1 + 1×2 + 1×4 = 6`。単にビット列を左右反転して 2 進整数にするのとは結果が違う。

`tests/data` の `bits_msb.bin` と `bits_lsb.bin` は同じフィールド列から生成され、どちらも最後に `A5` を付ける。面白いことに `A5` のビット列 `10100101` は左右対称なので、この 1 バイトだけを眺めてもビット反転を見分けられない。両ファイルを比較するときは直前のフィールドも見る。

[テストデータ生成コード](https://github.com/yoya/IO_Bit/blob/master/tests/data/make.php) · [テストの期待値](https://github.com/yoya/IO_Bit/blob/master/tests/run.php)

