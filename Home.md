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

# ページ一覧

| ページ | 内容 |
|---|---|
| [設計](https://github.com/yoya/IO_Bit/wiki/Design) | データと位置、メソッドの名前の付け方、get / put / set の違い、ビットの順番、実装の詳細、既知の制限 |
| [利用方](https://github.com/yoya/IO_Bit/wiki/Usage) | 読み込み・書き込み・書き戻し・ビットフィールド・位置の移動のコード例、サンプル |
| [機能](https://github.com/yoya/IO_Bit/wiki/API) | 公開メソッドの一覧 |

# テスト

```
% php tests/run.php
```

依存の無い回帰テストです。失敗すると終了コード 1 を返します。
