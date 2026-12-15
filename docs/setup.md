# 導入

Rust（`rust-toolchain.toml` は 1.99.0 を指定。確認は 1.100.1 の stable）と rustfmt、Clippy、`wasm32-unknown-unknown` ターゲット、Python 3 を用意する。
ブラウザの試験には Node.js 22 以降と Playwright の Chromium が要る（上流の README）。

```sh
git clone --branch akiyan https://github.com/akiyan/msx-rust.git msx-rust
cd msx-rust
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace --locked
cargo test -p msx-core --test ascii16x
cargo build -p msx-wasm --target wasm32-unknown-unknown --release
```

指定の版の代わりに手元の stable を使うときは `RUSTUP_TOOLCHAIN=stable` を付ける。
ブラウザ版の配布物は上流と同じく `./scripts/build.sh` で `dist/` に作る。

## ASCII16-X のカートリッジを読む

`Machine::load_cartridge`（`Mapper::Auto`）は、ROM の `4010h` に `ASCII16X` の印があれば ASCII16-X を選ぶ。
印のない ROM は `Machine::load_cartridge_with_mapper(rom, Mapper::Ascii16X)` で明示する（Wasm の `msx_load` ではマッパー番号 11）。

```rust
let mut m = msx_core::Machine::default();
m.set_model(msx_core::Model::Msx2);
m.load_cartridge_with_mapper(&rom, msx_core::Mapper::Ascii16X)?;
```

## 音源ごとの出力の大きさ

`Machine::set_mix` で音源ごとの係数を決める。既定はすべて 1.0。1 つの音源だけを録るときは他を 0 にする。

```rust
m.set_mix(msx_core::Mix { psg: 1.0, scc: 1.0, msx_music: 1.0, fm_pac: 8.9 });
```

## 利用側

- [kamaitachi-no-yoru-converter](https://github.com/akiyan/kamaitachi-no-yoru-converter) のブラウザ版の MSX2 プレイヤー（`web/msx-emulator/`）が、`prepare.py` の `REV` に独自コミットを固定して使う。
