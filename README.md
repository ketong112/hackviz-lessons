# hackviz-lessons

Catatan studi dari replay exploit beneran di [HackViz](https://hackviz.shredsecurity.io) (Shred Security) — platform gratis yang nge-visualisasiin serangan nyata langkah demi langkah.

Tujuan: ngumpulin pola serangan yang bisa dipake buat hunting bug bounty (smart contract / DeFi).

## Tema besar: masalah data mentah

Semua pelajaran di repo ini punya satu akar yang sama: **protokol percaya data mentah tanpa validasi**.

- Tectonic: harga spot mentah dari pool tipis dipercaya sebagai nilai collateral.
- Aquifer: akun token mentah yang dipasok user dipercaya sebagai pembayaran.

Bukan bug di kriptografi atau di logika yang rumit — tapi di asumsi "data yang masuk pasti benar". Dan ini bukan sejarah lama: semua kasus di sini terjadi di **2026**. Kelasnya masih hidup sekarang.

Satu pola tambahan: yang paling sering kena justru yang terlalu percaya diri sama keamanannya — Aquifer statusnya "Audited" dan tetap kehilangan $2,47 juta; kontrak Injective jalan sesuai tulisan, yang jebol asumsinya. Audit itu snapshot, bukan jaminan.

Tiap pelajaran berisi: ringkasan serangan, rantai serangan, kenapa berhasil, mitigasi, **analisis mendalam** (kenapa ini terjadi, apakah akan terulang, apakah proyek lain sudah menutup celah ini, dan checklist buat bug bounty hunter).

## Pelajaran

| # | Kasus | Tahun | Chain | Kerugian | Pola |
|---|-------|-------|-------|----------|------|
| 01 | [Tectonic — Spot Oracle Manipulation](lessons/01-tectonic-2026.md) | 2026 | Cronos | $74 jt | Oracle spot dari pool tipis + collateral token sendiri |
| 02 | [Aquifer — Fake Balance Account](lessons/02-aquifer-2026.md) | 2026 | Solana | $2,47 jt | Token account user nggak divalidasi mint-nya |
| 03 | [Injective — Binary Options Settlement](lessons/03-injective-2026.md) | 2026 | Injective | $4,9 jt | Oracle mati → refund, desimal 18 vs 6 nggak dinormalisasi |
| 04 | [Fogo Foundation — Wallet Compromise](lessons/04-fogo-foundation-2026.md) | 2026 | Fogo | $3 jt | Single-key treasury, kunci bocor, bukan bug kode |

## Sumber

- HackViz: https://hackviz.shredsecurity.io (102 exploit, 2016–2026, total $6,52 miliar)
- Repo HackViz (open source): https://github.com/Shred-Security/hackviz
