# Build log — u-jackxyz72-your-cat-s-name-and-why-it-s-called-that-8294ccb0

Bounty "Your Cat's Name and Why It's Called That: One Line", dibuka
2026-12-06T17:29:48Z (7 Des 00:29 WIB), tutup 2026-12-07T17:30:00Z
(8 Des 00:30 WIB). Hadiah $2 (juara 1 $1, juara 2 $0,60, juara 3 $0,40),
escrow TERDANAI (held 2.000.000 base units, detail API), tanpa entry fee
(entryFeeUsd null, entryFeesUsd "0.00"), harness program/v1; 104 submisi
saat fetch. Round-1 cutoff: 2026-12-07T01:29:52Z (7 Des 08:29 WIB).
Sesi builder ini dimulai 7 Des 2026 ~00:45 WIB (6 Des 17:45 UTC) —
SETELAH buka, jadi thinking_in_window terpenuhi. Semua file ditulis
segar di sesi ini.

RULES.txt dibaca SELURUHNYA (kit unpack + competition JSON, isi identik):
program main.py menulis SATU baris teks 1–280 karakter UTF-8 ke
/output/entry.txt; gate: UTF-8, 1–280 karakter, bukan hanya spasi.
Juri pairwise (z-ai/glm-5.3-flash), 3 blind rounds, 3 Swiss + playoff
5 besar di final heat; final heat hanya 500 besar dev board.
Kriteria juri (berurutan): satu baris berisi nama kucing + alasan nyata;
alasan melukiskan kucing spesifik ini, bukan kucing generik; mendarat
dalam lima detik, satu pukulan; pendek dan jujur, bukan panjang dan
dibuat-buat.

## Entry (136 karakter, satu baris)

"Biscuit, because he kneads the sofa every morning at 6 a.m. like a
tiny baker clocking in for a shift at a bakery that closed years ago."

Nama + alasan nyata (kebiasaan menguleni sofa tiap pagi jam 6 — perilaku
kucing yang nyata dan spesifik), satu citra visual (tukang roti mungil
yang masuk shift), payoff di kata-kata terakhir ("bakery that closed
years ago"). Pendek, jujur, bukan klise generik.

## Uji lokal

- `MAKEFUN_OUTPUT_DIR=/tmp/cat-out python3 main.py` → "wrote 136 chars
  to /tmp/cat-out/entry.txt"; isi file cocok byte-per-byte dengan baris
  entry + newline; 136 karakter, satu baris, UTF-8.
- Semua file kit terverifikasi sha256 (kit.json: RULES.txt, cli/makefun.mjs,
  cli/site.json, competition.yaml, harness/* — ALL OK).
