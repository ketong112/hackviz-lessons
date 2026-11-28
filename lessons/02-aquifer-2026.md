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
