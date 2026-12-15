# msx-rust akiyan fork の変更情報

直上流は `takahirox/msx-rust`（MIT）。
初回の基準は `main` の `a5701101c0e96df0bd0c6dbb752ba2351fc28d04`（2026-11-26、PR #88 のマージ）。
独自コミットのメッセージはこのページの URL とする。 [本体](https://github.com/akiyan/msx-rust/tree/akiyan) · [基準コミット](https://github.com/takahirox/msx-rust/commit/a5701101c0e96df0bd0c6dbb752ba2351fc28d04)

## 公式本家との比較

**✗ 非対応　◯ 対応**

| 機能 | 公式本家 a570110 | akiyan |
|---|:---:|:---:|
| ASCII16（8 ビットのバンク番号、4 MiB まで） | ◯ | ◯ |
| ASCII16-X（12 ビットのバンク番号、64 Mbit のフラッシュ） | ✗（4 MiB を超える ASCII16 は読み込めない） | **◯** |
| ヘッダーの `ASCII16X` の印によるマッパーの自動選択 | ✗ | **◯** |
| 音源ごとの出力の大きさ（PSG・SCC・MSX-MUSIC・FM-PAC） | ✗（固定の釣り合い） | **◯** `Machine::set_mix` |
| C-BIOS の `ENASLT` でスロット 1・2 の拡張スロット 1〜3 を選ぶ（FM-PAC は 2-1） | ✗（C-BIOS 0.29a の不具合でスロット 3 の拡張レジスタを書く） | **◯**（埋め込む C-BIOS を 1 バイト修正） |

ブラウザの画面、ディスク、カセット、FM-PAC、C-BIOS などの上流の機能はそのまま引き継ぐ。 [上流の README](https://github.com/takahirox/msx-rust/blob/a5701101c0e96df0bd0c6dbb752ba2351fc28d04/README.md)

## ASCII16-X マッパー

上流のマッパーは、通常の ASCII16 が 4 MiB（バンク番号 8 ビット）までで、それを超える ROM は読み込めなかった。
ASCII16-X は、バンクを切り替える書き込みのアドレスのビット 8〜11 をバンク番号の上位 4 ビットに使い、12 ビットのバンク番号で 64 Mbit（8 MiB）のフラッシュを読む。
動作は openMSX の `RomAscii16X`（22.0）に合わせた。 [openMSX の実装](https://github.com/openMSX/openMSX/blob/RELEASE_22_0/src/memory/RomAscii16X.cc)

- 窓は 2 つ。1 つ目は `4000h-7FFFh` と `C000h-FFFFh`、2 つ目は `8000h-BFFFh` と `0000h-3FFFh` に出る。
- バンクの切り替えは、各ページの後半 8 KiB（`2000h-3FFFh`、`6000h-7FFFh`、`A000h-BFFFh`、`E000h-FFFFh`）への書き込み。アドレスのビット 12 で窓を選び、ビット 8〜11 とデータでバンク番号を作る（例：`7100h` に `2Ch` で 2 つ目の窓がバンク 300）。
- 電源投入とリセットでは、1 つ目の窓がバンク 0、2 つ目がバンク 1。
- ROM の大きさは 16 KiB の倍数で 8 MiB まで（2 のべき乗でなくてよい）。バンク番号はフラッシュの 8 MiB で折り返し、ROM の後ろの消去済みの領域は `FFh` を読む。
- フラッシュの書き込み・消去のコマンドは扱わない。書き込みで ROM は変わらない（openMSX はコマンドを受け付ける）。
- 自動選択（`Mapper::Auto`）は、ROM の `4010h` に `ASCII16X` の印があり、大きさが合えば ASCII16-X を選ぶ。openMSX の `RomFactory` と同じ印。印がなければ上流の推定のまま。
- マッパーの番号は 11（`Mapper::Ascii16X`）。上流のブラウザの選択肢にも加えた。

C-BIOS の拡張スロットの判定は、スロット 1 のページ 3 の `FFFFh` に書き込む。ASCII16-X ではこれが 2 つ目の窓のバンクを変える（openMSX でも同じ）。カートリッジは、読む前に自分でバンクを選ぶ必要がある。

## 音源ごとの出力の大きさ（`Machine::set_mix`）

上流は PSG・SCC・MSX-MUSIC・FM-PAC を固定の釣り合いで足し合わせる。
別のエミュレーターの釣り合いに合わせたり、1 つの音源だけを録って測ったりできるよう、音源ごとの係数（`Mix`、既定はすべて 1.0）を加えた。

- `Machine::set_mix(Mix { psg, scc, msx_music, fm_pac })` と `Machine::mix()`。リセット、機種やメディアの入れ替えでも保つ。
- 既定の 1.0 では、上流と同じサンプルを出す（上流の音の試験はそのまま通る）。
- FM 音源があるときに全体を `[-1, 1]` に収める処理は上流のまま。

## C-BIOS の `ENASLT` の修正

同梱の C-BIOS 0.29a の `ENASLT`（`src/slot.asm`。メイン ROM とサブ ROM が取り込む）は、拡張スロットを選ぶとき、
`FFFFh` に書く間だけページ 3 を目的の基本スロットにする。その値を `in a,(A8h); ld l,a; and C0h; or h` で作っていて、
今のページ 3 のスロットを残したまま目的のスロットを OR していた。
RAM が基本スロット 3 にあると、どのスロットを指定してもスロット 3 の拡張レジスタを書くので、スロット 1・2 の拡張スロット 1〜3 を選べなかった（ページには拡張スロット 0 が出る）。
msx-rust の FM-PAC は 2-1 にあり、`ENASLT` でページ 1 を FM-PAC にして SRAM を読み書きするソフトが、SRAM に届かなかった。
openMSX の C-BIOS の機種は FM-PAC を 2-0 に置くので、拡張レジスタが既定の 0 のままでも偶然選べていた。
C-BIOS の master（0.29a の後の b5ad9cb）も同じ命令のまま。 [C-BIOS のソース](https://sourceforge.net/p/cbios/cbios/ci/b5ad9cb3be8839e0b2369f39e4a3f74078d09f67/tree/src/slot.asm)

- `and C0h`（`E6 C0`）の 1 バイトを `and 3Fh`（`E6 3F`）にする。メイン MSX1 の `24B5h`、メイン MSX2 の `24C8h`、サブ ROM の `0346h`。
- `firmware/cbios/` のファイルは公式のまま残し、コアに埋め込むときに直す（`firmware.rs` の `fix_enaslt`。命令の並びが各 ROM に 1 回だけあることをコンパイル時に確かめる）。上流のブラウザ版が配る ROM のファイルも公式のまま。
- 出所の記録（`CBIOS-PROVENANCE.txt`、`ROM-LICENSE.txt`、`docs/msx2.md`）に修正を書いた。C-BIOS の BSD 2-Clause は改変した再配布を認めている。

## 試験

`crates/msx-core/tests/ascii16x.rs` に、合成した ROM（バンクごとに番号を書いたもの）での試験を加えた。市販のソフトや BIOS は使わない。

- 電源投入の窓、両方の窓の切り替え、255 → 256、511、ビット 8〜11 と 8 MiB での折り返し
- 4 つのページでの切り替えとミラー、切り替えにならない書き込み
- ROM の後ろの `FFh`、書き込みで ROM が変わらないこと、大きさの検査
- `ASCII16X` の印による自動選択と、印がないときに 8 MiB を ASCII16 として受け付けないこと
- 通常の ASCII16 が 8 ビットのバンクと 4 MiB の上限を保つこと
- 同梱の C-BIOS MSX2 から起動したカートリッジがバンク 300 と 511 を読むこと
- `Mix` の係数、0 での消音、リセットをまたいで保つこと

`crates/msx-core/tests/cbios_enaslt.rs` に、C-BIOS の修正の試験を加えた。

- 埋め込んだ 3 つの ROM が公式のファイルと 1 バイトだけ違い、それが `ENASLT` の命令であること
- C-BIOS MSX2 から起動した自作のカートリッジが `ENASLT` でページ 1 を FM-PAC（2-1）にし、その識別子を読めること。スロット 3 の拡張レジスタは変わらないこと（修正を外すと `FFh` を読み、試験は落ちる）

[導入と試験](docs/setup.md) · [検証記録](releases/2026-12-15.md)
