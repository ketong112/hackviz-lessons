# hackviz-lessons

Catatan studi dari replay exploit beneran di [HackViz](https://hackviz.shredsecurity.io) (Shred Security) — platform gratis yang nge-visualisasiin serangan nyata langkah demi langkah.

Tujuan: ngumpulin pola serangan yang bisa dipake buat hunting bug bounty (smart contract / DeFi).

Tiap pelajaran berisi: ringkasan serangan, rantai serangan, kenapa berhasil, mitigasi, **analisis mendalam** (kenapa ini terjadi, apakah akan terulang, apakah proyek lain sudah menutup celah ini, dan checklist buat bug bounty hunter).

## Pelajaran

| # | Kasus | Tahun | Chain | Kerugian | Pola |
|---|-------|-------|-------|----------|------|
| 01 | [Tectonic — Spot Oracle Manipulation](lessons/01-tectonic-2026.md) | 2026 | Cronos | $74 jt | Oracle spot dari pool tipis + collateral token sendiri |
| 02 | [Aquifer — Fake Balance Account](lessons/02-aquifer-2026.md) | 2026 | Solana | $2,47 jt | Token account user nggak divalidasi mint-nya |

## Sumber

- HackViz: https://hackviz.shredsecurity.io (102 exploit, 2016–2026, total $6,52 miliar)
- Repo HackViz (open source): https://github.com/Shred-Security/hackviz
