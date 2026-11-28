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

## Analisis mendalam

### Kenapa ini terjadi

- **Persaingan collateral:** lending bersaing soal variasi collateral — makin banyak collateral yang diterima, makin besar TVL dan peminjam. Listing token governance sendiri bikin token itu kelihatan berguna dan harganya naik.
- **Spot oracle itu murah:** baca harga DEX sekali jalan itu paling gampang dan murah. TWAP / multi-source / Chainlink lebih mahal (gas, kompleksitas, latensi) — jadi protokol kecil milih yang gampang.
- **Token tipis itu bawaan lahir:** token baru/kecil memang nggak punya likuiditas dalam. Tim mengasumsikan "harga = nilai" dan nggak pasang liquidity floor atau cap.
- **Self-referential collateral:** keamanan protokol bergantung pada harga token yang harganya nggak dia kontrol. Sekali harga itu bisa digerakin, seluruh logika pinjaman ikut goyang.
- **Nggak ada circuit breaker:** tim takut false positive dan gesekan UX, jadi deviasi harga ekstrem dibiarkan lolos.

### Apakah kasus serupa akan terulang?

Sudah terulang — berkali-kali, di 2026 saja:

- **Moonwell (Base, 27 Agu 2026, $8,7 jt):** token MAMO dipompa $0,0106 → $0,43 (~40x), dipake sebagai collateral, pinjam $11,03 jt gross. Kontraknya jalan sesuai tulisan — yang jebol asumsinya.
- **Nostra (Starknet, 17 Sep 2026, $3,5 jt):** token governance NSTR — satu feed oracle masuk $99,02 padahal harga asli ~$0,006, terus di-blend jadi ~$49,52. NSTR senilai ~$421 beneran dipake buat pinjam ~$3,5 jt.
- **Venus THE market (BNB Chain, 15 Mar 2026, ~$14,9 jt):** thin market + supply-cap bypass.
- **Agregat 2026 (Guardian.security):** 14 insiden oracle dengan bukti teknis publik, ~$251,2 jt gross — 6 di antaranya dari harga tipis/spot ($159 jt): Tectonic, Venus, YieldBlox, Moonwell MAMO, Nostra, Papertrade.

Selama lending baru terus listing token tipis sebagai collateral, kelas ini akan terus muncul.

### Apakah proyek lain sudah menutup celah ini?

Campuran — dan itu kabar baik buat hunter:

- **Yang sudah menutup:** pola perbaikannya sudah standar dan terdokumentasi (TWAP + liquidity floor + supply/borrow cap + circuit breaker + multi-source dengan outlier rejection). Protokol yang diaudit ketat dan pakai pola ini nggak masuk daftar insiden 2026.
- **Yang masih terbuka:** protokol lending baru/kecil yang listing token tipis (apalagi token governance sendiri) sebagai collateral. Buktinya 6 insiden 2026 di atas — semuanya protokol live, bukan testnet. Celahnya tertutup di teori, masih terbuka di lapangan.

### Pelajaran buat bug bounty hunter

Ya — ini salah satu pola paling hunting-able di DeFi. Checklist saat audit lending:

1. **Daftar semua collateral yang diterima.** Tandai token governance sendiri dan token dengan likuiditas tipis.
2. **Lacak sumber harga tiap collateral.** Spot DEX? TWAP? Chainlink? Berapa source? Apa yang terjadi kalau satu source ngaco?
3. **Cek cap dan breaker.** Ada supply cap / borrow cap / debt ceiling per collateral? Ada circuit breaker kalau harga menyimpang >X% dari index?
4. **Hitung ekonominya.** Berapa modal yang dibutuhkan buat gerakin harga X%? Bandingkan dengan nilai pinjaman yang bisa diambil — kalau untungnya jauh lebih besar dari biayanya, itu temuan.
5. **Cek likuidasi.** Bisakah collateral beneran dijual di harga oracle saat likuidasi, atau harganya cuma ada di atas kertas?
