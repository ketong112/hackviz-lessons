# Pelajaran 01 — Tectonic: Spot Oracle Manipulation (2026)

- **Protokol:** Tectonic (lending, Cronos)
- **Kerugian:** $74 juta (sebagian besar balik lewat rollback, ~$6 juta lolos ke Ethereum)
- **Sumber:** https://hackviz.shredsecurity.io/hack/tectonic-2026

## Apa yang terjadi

Attacker pompa harga TONIC (token governance Tectonic sendiri) ~100x di sepasang DEX yang tipis, terus dijadiin collateral buat pinjam aset keras dari lending pool Tectonic. Oracle protokol baca harga spot mentah, jadi attacker pinjam ~$74 juta dengan collateral yang nilai aslinya cuma sebagian kecil dari itu.

## Rantai serangan

1. Kumpulin TONIC, seed pool DEX yang tipis.
2. Pompa harga spot TONIC ~100x.
3. Deposit TONIC yang udah dipompa sebagai collateral (di harga manipulasi).
4. Pinjam stablecoin + aset besar lawan nilai collateral palsu itu.
5. Bridge hasil ke Ethereum sebelum chain di-halt.

## Kenapa berhasil

- **Self-referential collateral:** protokol nerima token governance-nya sendiri sebagai collateral, padahal harganya nggak dia kontrol.
- **Spot oracle:** price feed baca harga DEX saat itu juga, tanpa time-weighting atau sanity bounds.
- **Thin liquidity:** modal kecil bisa gerakin harga ~100x, jadi serangannya murah dibanding hasil $74 juta.

## Akhirnya

- Cronos di-halt, validator rollback state → ~$68 juta balik.
- ~$6 juta udah keburu di-bridge ke Ethereum sebelum halt, nggak balik.
- Kasus ini jadi contoh kanonik kenapa lending nggak boleh nerima token sendiri yang illiquid sebagai collateral di harga spot.

## Mitigasi

- Oracle: TWAP + liquidity floor; jangan list token sendiri yang illiquid sebagai collateral pinjaman.
- Risk: circuit breaker kalau spot menyimpang >X% dari lagged index; auto-delist aset yang tipis.
- Mode What-If di HackViz: kedua mitigasi aktif → serangan kemungkinan besar kecegah.

## Pola buat hunting

Cari lending yang:
- Nerima collateral token proyeknya sendiri (self-referential collateral).
- Oracle-nya baca spot price dari pool DEX yang tipis (tanpa TWAP / tanpa floor).

## Catatan

Halaman HackViz ini rekonstruksi edukatif, bukan laporan forensik on-chain — tanpa tanggal spesifik, alamat attacker, atau hash transaksi.
