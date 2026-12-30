# melotts-bridge

简体中文 | [English](#english)

StreamerPal 本机朗读功能（MeloTTS）用到的小程序的完整源码。它包含 MP3 编码库 LAME（LGPL），这里提供源码，方便你查看、修改，或换用其他版本的 LAME 重新编译。StreamerPal 的其他部分不在这里。

需要 [Rust](https://www.rust-lang.org/tools/install) 工具链和 C 编译器，编译时要联网：

```
cargo build --release --locked
```

编译好的程序在 `target/release` 里。LAME 的源码在 `mp3lame-sys` 这个依赖包里，由 Cargo 自动下载。想换成自己的版本，可以在 `Cargo.toml` 里用 `[patch.crates-io]` 指向修改过的 `mp3lame-sys`，再去掉 `--locked` 编译。

第三方组件和许可证见 [THIRD-PARTY.md](THIRD-PARTY.md)。

## English

The complete source of the small program behind StreamerPal's local voice (MeloTTS). It contains the MP3 encoder LAME (LGPL). The source is here so that you can read it, change it, or rebuild it with another version of LAME. The rest of StreamerPal is not included.

You need a [Rust](https://www.rust-lang.org/tools/install) toolchain, a C compiler and an internet connection while building:

```
cargo build --release --locked
```

The program ends up in `target/release`. The source of LAME is part of the `mp3lame-sys` package, which Cargo downloads. To use your own version, point `[patch.crates-io]` in `Cargo.toml` at a changed `mp3lame-sys` and build without `--locked`.

For an Intel Mac, also link the clang runtime:

```
RUSTFLAGS="-Clink-arg=$(clang --print-resource-dir)/lib/darwin/libclang_rt.osx.a" cargo build --release --locked --target x86_64-apple-darwin
```

See [THIRD-PARTY.md](THIRD-PARTY.md) for third-party components and licenses.
