# ZenzInfer

A fast inference engine specialized for zenz-v3.2/3.5 (a neural language model for Japanese IMEs)

## 概要

ZenzInferは日本語IME向けモデル、zenzに特化した推論エンジンです。zenz-v3.2/3.5系のモデルと日本語IME向けのユースケースに最適化されており、llama.cppに比べて1.8〜6.6倍ほど高速に動作します。また、メモリ消費も少なくなるように設計されています。

推論エンジン本体はゼロ依存のZigで実装されているほか、C APIやSwift/C#/Rust向けのバインディングを提供しています。

## 対応モデル

ZenzInferはzenzの以下のGGUFモデルに対応しています。

- [Miwa-Keita/zenz-v3.5-xsmall-gguf](https://huggingface.co/Miwa-Keita/zenz-v3.5-xsmall-gguf) (`Q8_0`)
- [Miwa-Keita/zenz-v3.2-small-gguf](https://huggingface.co/Miwa-Keita/zenz-v3.2-small-gguf) (`Q5_K_M`)
- [Miwa-Keita/zenz-v3.2-xsmall-gguf](https://huggingface.co/Miwa-Keita/zenz-v3.2-xsmall-gguf) (`Q5_K_M`)
- [Miwa-Keita/zenz-v3.1-small-gguf](https://huggingface.co/Miwa-Keita/zenz-v3.1-small-gguf) (`Q5_K_M`)
- [Miwa-Keita/zenz-v3.1-xsmall-gguf](https://huggingface.co/Miwa-Keita/zenz-v3.1-xsmall-gguf) (`Q5_K_M`)

## Zig

### インストール

```sh
zig fetch --save git+https://github.com/nuskey8/ZenzInfer.git
```

`build.zig`に以下を追加します。

```zig
const zenzinfer = b.dependency("zenzinfer", .{
    .target = target,
    .optimize = optimize,
});

exe.root_module.addImport("zenzinfer", zenzinfer.module("zenzinfer"));
```

### サンプルコード

```zig
const std = @import("std");
const zenz = @import("zenzinfer");

pub fn main(init: std.process.Init) !void {
    const e = try zenz.Engine.create(init.gpa, init.io, "models/zenz.gguf", 4, 256);
    defer e.destroy();

    _ = try e.convert("きょうはいいてんきで", .{}, 96);
    const text = try e.convert("きょうはいいてんきです", .{}, 96);
    std.debug.print("{s}\n", .{text});
    e.reset();

    var scores: [3]zenz.Score = undefined;
    try e.score("はし", &.{ "端", "箸", "橋" }, .{ .before = "川に架かる" }, &scores);
    std.debug.print("橋 {d}\n", .{scores[2].log_probability});
}
```

## C API

### ビルド

```sh
zig build -Doptimize=ReleaseFast
```

### サンプルコード

```c
#include <stdio.h>
#include <zenzinfer.h>

int main(void) {
    zenz_engine *e = NULL;
    const char *text = NULL;
    const char *err = zenz_open("models/zenz.gguf", 4, 256, &e);
    if (!err) err = zenz_convert(e, "きょう", NULL, 96, &text);
    if (!err) {
        puts(text);
        zenz_reset(e);

        const char *words[] = {"端", "箸", "橋"};
        zenz_score_t scores[3];
        zenz_context_t score_ctx = { .before = "川に架かる" };
        err = zenz_score(e, "はし", &score_ctx, words, 3, scores);
        if (!err) printf("橋 %f\n", scores[2].log_probability);
    }
    if (err) fprintf(stderr, "%s\n", err);
    zenz_close(e);
    return err != NULL;
}
```

## Swift

### インストール

`Package.swift`に以下を追加します。

```swift
dependencies: [
    .package(url: "https://github.com/nuskey8/ZenzInfer.git", from: "0.2.0"),
],
targets: [
    .target(
        name: "MyApp",
        dependencies: [
            .product(name: "ZenzInfer", package: "ZenzInfer"),
        ]
    ),
]
```

### サンプルコード

```swift
import ZenzInfer

let engine = try ZenzEngine(modelPath: "models/zenz.gguf", threads: 4, context: 256)
let text = try engine.convert(reading: "きょうはいいてんきです")
print(text) // 今日はいい天気です

let ctx = ZenzContext(before: "川に", after: "を渡る")
let withContext = try engine.convert(reading: "はし", context: ctx)
print(withContext) // 橋
```

## C#

### インストール

```sh
dotnet package add ZenzInfer
```

### サンプルコード

```csharp
using ZenzInfer;

using var engine = new ZenzEngine("models/zenz.gguf", threads: 4, context: 256);

string text = engine.Convert("きょうはいいてんきです");
Console.WriteLine(text); // 今日はいい天気です

engine.Reset();

var ctx = new ZenzContext(Before: "川に架かる");
ZenzScore[] scores = engine.Score("はし", ["端", "箸", "橋"], context: ctx);
Console.WriteLine(scores[2].LogProbability);
```

## Rust

### インストール

ネイティブライブラリのビルドに Zig が必要です。

```sh
cargo add zenzinfer
```

### サンプルコード

```rust
use zenzinfer::{Context, Engine, Error};

fn main() -> Result<(), Error> {
    let mut engine = Engine::open("models/zenz.gguf", 4, 256)?;

    let text = engine.convert("きょうはいいてんきです", None, 96)?;
    println!("{text}"); // 今日はいい天気です

    engine.reset();

    let ctx = Context::before("川に架かる");
    let scores = engine.score("はし", &["端", "箸", "橋"], Some(&ctx))?;
    println!("橋 {}", scores[2].log_probability);
    Ok(())
}
```

## ベンチマーク

> ベンチマークはApple M2 (arm64, macOS 26.4.1, 4 threads) で実行した結果です。

以下のコマンドでベンチマークを実行できます。

```sh
just bench
```

| ケース          | 内容                                            |
| --------------- | ----------------------------------------------- |
| `ConvertCold`   | キャッシュなしでの短文変換                      |
| `Keystroke`     | 1文字ずつ入力・削除する逐次変換                 |
| `Mixed`         | 複数の短文を順番に逐次変換                      |
| `Verify9`       | 入力済みの読みに対する長文候補1件のスコアリング |
| `ConvertLong`   | 長い前文脈付きでのキャッシュなし長文変換        |
| `KeystrokeLong` | 長い前文脈付きでの逐次変換                      |
| `Rank4`         | 前文脈付きでの4候補スコアリング                 |

### zenz-v3.5-xsmall (`Q8_0`)

| ケース          | ZenzInfer | llama.cpp | 高速化倍率 |
| --------------- | --------: | --------: | ---------: |
| `ConvertCold`   |   1.15 ms |   3.45 ms |      3.00x |
| `Keystroke`     |   0.28 ms |   1.83 ms |      6.65x |
| `Mixed`         |   0.30 ms |   1.49 ms |      4.93x |
| `Verify9`       |   0.37 ms |   1.45 ms |      3.94x |
| `ConvertLong`   |   3.72 ms |  10.50 ms |      2.82x |
| `KeystrokeLong` |   0.48 ms |   2.97 ms |      6.17x |
| `Rank4`         |   0.29 ms |   1.58 ms |      5.43x |

### zenz-v3.2-xsmall (`Q5_K_M`)

| ケース          | ZenzInfer | llama.cpp | 高速化倍率 |
| --------------- | --------: | --------: | ---------: |
| `ConvertCold`   |   4.15 ms |   9.40 ms |      2.27x |
| `Keystroke`     |   0.97 ms |   3.68 ms |      3.79x |
| `Mixed`         |   1.00 ms |   3.24 ms |      3.24x |
| `Verify9`       |   1.50 ms |   4.46 ms |      2.97x |
| `ConvertLong`   |  14.30 ms |  44.00 ms |      3.08x |
| `KeystrokeLong` |   1.74 ms |   6.40 ms |      3.68x |
| `Rank4`         |   1.01 ms |   3.21 ms |      3.18x |

### zenz-v3.2-small (`Q5_K_M`)

| ケース          | ZenzInfer | llama.cpp | 高速化倍率 |
| --------------- | --------: | --------: | ---------: |
| `ConvertCold`   |  19.30 ms |  35.70 ms |      1.85x |
| `Keystroke`     |   4.03 ms |  15.20 ms |      3.77x |
| `Mixed`         |   4.08 ms |  17.50 ms |      4.29x |
| `Verify9`       |   4.58 ms |  16.00 ms |      3.49x |
| `ConvertLong`   |  57.20 ms | 125.00 ms |      2.19x |
| `KeystrokeLong` |   6.72 ms |  22.10 ms |      3.29x |
| `Rank4`         |   3.48 ms |  15.90 ms |      4.57x |

## ライセンス

このライブラリは[MIT License](LICENSE)の下で公開されています。
