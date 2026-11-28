# Pelajaran 02 — Aquifer: Fake Balance Account (2026)

- **Protokol:** Aquifer (prop AMM Solana, di-route Jupiter)
- **Kerugian:** ~$2,47 juta (212 transaksi, ~40 menit, 31 Agu 2026 ~04:00 UTC)
- **Sumber:** https://hackviz.shredsecurity.io/hack/aquifer-2026

## Apa yang terjadi

Attacker bikin token account USDC palsu sendiri dengan saldo palsu 5.000.000. Aquifer nerima akun itu sebagai pembayaran beneran dan ngirim aset asli dari 18 vault (USDC $1,28 jt, USDT $0,46 jt, cbBTC, WETH, SOL $0,45 jt, dan lain-lain). Hasil curian dijual jadi SOL, terus di-bridge ke Ethereum jadi ~1.000,8 ETH di alamat 0x2Dfe…922746 (per 1 Sep belum ada transaksi keluar). Aquifer nawarin pengembalian 80% / bounty 20% sampai 3 Sep 14:00 UTC.

## Rantai serangan

1. Bikin fake USDC account dengan saldo palsu 5.000.000 — tanpa pemeriksaan authority.
2. Swap palsu 212x — Aquifer anggap fake USDC sebagai pembayaran nyata, kirim aset asli.
3. Exit — hasil dijual jadi SOL, di-bridge ke Ethereum (~1.001 ETH).

## Kenapa berhasil

AMM percaya data token account yang dipasok user tanpa verifikasi mint, token program, dan kepemilikan pool authority atas inventory. Saldo yang diklaim sebuah token account diterima begitu saja sebagai pembayaran, padahal akun itu dibuat sendiri oleh attacker dan bukan akun USDC asli. Ini kegagalan validasi akun klasik di Solana.

## Mitigasi

- Fix Aquifer: validasi mint token dari akun yang dipasok user, pastikan mint-nya cocok dengan mint yang diharapkan.
- Aturan umum: selalu validasi mint, owner, dan token program dari setiap token account yang dipakai dalam swap.

## Pola buat hunting

Di program Solana, cek apakah token account yang dipasok user divalidasi:
- `mint` akun == mint yang diharapkan?
- `owner` akun == token program?
- Authority / kepemilikan pool dicek?

Swap/deposit apa pun yang percaya data akun tanpa validasi mint = kelas bug yang sama.

## Catatan

Halaman HackViz cuma nunjukin tiga baris komentar pseudo-code, bukan kode program Solana aslinya. Ada beda pembulatan di halaman: ~1.000,8 ETH (Overview) vs ~1.001 ETH (Timeline/Attack Flow).

## Analisis mendalam

### Kenapa ini terjadi

- **Model akun Solana:** program nerima akun sebagai input, dan validasi itu tugas programmer. Beda dengan EVM — di sana token contract sendiri yang negakin saldo. Di Solana, kalau program nggak ngecek mint/owner/authority, akun palsu lolos begitu saja.
- **Asumsi happy path:** developer mengasumsikan "akun yang dikirim pasti akun USDC asli" — karena di alur normal memang begitu. Nggak ada yang ngetes "gimana kalau akunnya bikinan sendiri?"
- **Anchor membantu, tapi nggak otomatis:** constraint Anchor bisa nutup celah ini, tapi program native / constraint yang kelewat satu tetap bolong.
- **Kecepatan shipping:** banyak AMM/protokol Solana baru, kode dicontek, audit tipis atau nggak ada — validasi akun jadi hal pertama yang kelewat.

### Apakah kasus serupa akan terulang?

Sudah terulang — kelas ini terus muncul di audit 2025–2026, artinya kode baru terus nulis bug yang sama:

- **Hastra vault-mint / vault-stake (audit Informal Systems, Sep–Nov 2025):** temuan Critical — program cuma ngecek tipe mint vault token account, tapi nggak ngecek akun itu dimiliki vault authority PDA. Attacker bisa nyodorin vault account sendiri dan ngalihin deposit user. Ketangkep sebelum exploit, diperbaiki di follow-up review.
- **1inch Fusion+ Solana (audit Hexens, Jun 2025):** "missing validation of the mint account" di `PublicCancelEscrow` — mint yang dipasok nggak dicocokin sama token yang tersimpan di escrow. Resolver jahat bisa batalin escrow pakai token yang salah. Status: Fixed.
- **Securitize Solana On/Off Ramp (audit Cyfrin, Feb 2026):** "inadequate validations on collector token account" dan `update_fee_manager` nggak ngevalidasi `liquidity_mint` — kelas yang sama, masih ketemu di 2026.
- **Aquifer sendiri statusnya "Audited" di HackViz dan tetap kena.** Audit bukan jaminan kelas ini hilang — yang ada, auditor terus nemuin varian barunya.

### Apakah proyek lain sudah menutup celah ini?

Campuran:

- **Yang sudah menutup:** pola validasinya sudah standar (cek mint == expected, owner == Token program, authority == PDA yang diharapkan) dan temuan-temuan di atas diperbaiki setelah audit (Hastra, 1inch). Program yang pake constraint Anchor dengan benar dan diaudit ketat umumnya aman dari kelas ini.
- **Yang masih terbuka:** program Solana baru — apalagi yang nggak diaudit atau auditnya tipis — yang skip validasi akun. Kelas ini hidup di kode segar, bukan di protokol lama yang udah diaudit berkali-kali. Buat hunter, targetnya jelas: program Solana baru di Immunefi/HackenProof yang belum diaudit dalam.

### Pelajaran buat bug bounty hunter

Ya — ini salah satu kelas paling subur di Solana, dan cara ngeceknya sistematis:

1. **Untuk tiap instruction, daftar semua akun input.** Buat tiap token account, tanya: mint-nya == mint yang diharapkan? Owner-nya == Token program? Authority-nya == PDA/user yang seharusnya?
2. **Cari yang cuma dicek tipe mint-nya doang** (atau nggak dicek sama sekali) tapi nggak dicek kepemilikannya — itu varian Hastra/Aquifer.
3. **Cek instruction initialize.** Bisakah siapa pun front-run initialize dengan akunnya sendiri? (Hastra punya varian ini juga.)
4. **Cek CPI context.** Apakah mint yang dipake di CPI sama dengan yang tersimpan di state? (Varian 1inch.)
5. **Uji dengan akun palsu.** Bikin token account dengan saldo gede dari mint bikinan sendiri, terus panggil swap/deposit — kalau program nerima, itu temuan.
