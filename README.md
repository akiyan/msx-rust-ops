# msx-rust-ops

`takahirox/msx-rust` を直接フォークした `akiyan/msx-rust` の変更情報、導入手順、検証記録を管理する。
実装と試験、機能や不具合の Issue は本体に置く。 [msx-rust 本体](https://github.com/akiyan/msx-rust/tree/akiyan) · [Issue](https://github.com/akiyan/msx-rust/issues)

既定ブランチの `akiyan` は、固定した上流コミットに独自差分を 1 コミット載せる。
初回は上流 `main` の a570110 を基準に、ASCII16-X マッパー（12 ビットのバンク番号、64 Mbit まで）と、音源ごとの出力の大きさを加え、同梱の C-BIOS の `ENASLT` の不具合（拡張スロットを選べない）を埋め込むときに直した。 [変更情報](msx_rust_akiyan_fork.md) · [上流](https://github.com/takahirox/msx-rust)

AI の自動操作や高速な反復、ブラウザでの再生に役立つ機能を、特定のタイトルに依存しない汎用の機能として加える。

- [導入と試験](docs/setup.md)
- [上流への追従](docs/upstream-sync.md)
- [初回の検証記録](releases/2026-12-15.md)

ここに置く文書は MIT ライセンス。本体のライセンスは上流（MIT。同梱の C-BIOS は BSD 2-Clause）に従う。
試験は C-BIOS と自作の合成 ROM で行い、市販機の ROM やソフトを使わない。 [文書のライセンス](LICENSE) · [本体のライセンス](https://github.com/akiyan/msx-rust/blob/akiyan/LICENSE)
