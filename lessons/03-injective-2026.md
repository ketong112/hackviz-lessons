# Pelajaran 03 — Injective: Binary Options Settlement (2026)

- **Protokol:** Injective (binary options native)
- **Kerugian:** ~$4,9 juta (~1.980 ETH), 31 Agu 2026; chain stall ~3 jam 42 menit; tanpa rollback; binary options dimatikan lewat v1.20.3-safeharbor.1
- **Sumber:** https://hackviz.shredsecurity.io/hack/injective-binary-2026

## Apa yang terjadi

Attacker bikin ratusan pasar instan (instant markets) yang merujuk ke oracle yang dia kontrol sendiri (symbol `NO_PRICE_FOR_REFUND_P44_USDC`), maksa jalur refund tanpa harga (no-price refund). Terus dia self-trading kedua sisi di harga tetap buat micu payout insurance fund ~2x collateral — contoh di halaman: deposit ~105 ribu USDC jadi penarikan ~205 ribu USDC. Sekitar 1.980 ETH (~$4,9 jt) di-bridge ke Ethereum. Injective sendiri belum mempublikasikan angka kerugian resmi (angka $4,9 jt dari analis on-chain).

## Rantai serangan

1. Buka posisi binary sebelum expiry, di pasar instan yang oracle-nya dikontrol sendiri.
2. Oracle mati saat expiry → settlement memperlakukan harga basi sebagai final → jalur refund aktif.
3. Settlement bandingin harga oracle (18 desimal) dengan strike (6 desimal) tanpa normalisasi → kontrak ngira opsi deeply ITM → insurance fund bayar seolah posisi menang.
4. Ulangi di ratusan pasar → drain ~$4,9 jt → bridge ke Ethereum.

## Kenapa berhasil

- **No-price refund path:** saat oracle nggak kasih harga waktu expiry, settlement tetap jalan lewat jalur refund — bukan diblokir.
- **Unit mismatch:** harga oracle 18 desimal dibandingin strike 6 desimal tanpa normalisasi; perbandingan mentah lintas denominasi.
- **Pemetaan insurance fund salah:** concatenation market-ID tanpa separator memetakan denominasi insurance fund secara salah, jadi payout dihitung dari denominasi yang salah.
- **Harga basi dianggap final:** settlement nggak ngevalidasi kesegaran harga oracle saat expiry.
- Bukan reentrancy, bukan kebocoran kunci MPC, bukan manipulasi governance.

## Mitigasi

- Normalisasi harga oracle ke 18 desimal sebelum dibandingin ke strike.
- Jangan pernah bandingin jumlah unit mentah lintas denominasi aset yang berbeda.
- Blokir settlement saat oracle basi; wajibkan harga oracle yang segar saat expiry.
- Batasi payout asuransi sampai collateral.
- Patch Injective: nambahin insurance-fund denomination check + matiin binary options di mainnet.

## Pola buat hunting

Cari di settlement/options/derivatives:

- **Cek desimal di kedua sisi perbandingan.** Harga oracle berapa desimal? Strike / harga patokan berapa desimal? Kalau beda dan nggak ada normalisasi, itu temuan.
- **Cari jalur "tidak ada harga".** Apa yang terjadi kalau oracle return kosong / basi / stale — revert, atau jatuh ke jalur refund/payout?
- **Cek konstruksi ID / pemetaan dana.** Market-ID atau denom fund dibikin dari concatenation tanpa separator? Bisa tabrakan?
- **Cek cap payout.** Bisakah payout melebihi collateral/deposit? Kalau iya, berapa kali lipat?
- **Self-trading.** Bisakah satu aktor ambil kedua sisi buat maksa hasil yang deterministik?

## Analisis mendalam

### Kenapa ini terjadi

- **Asumsi happy path:** kode settlement mengasumsikan oracle selalu ngasih harga. Edge case "tidak ada harga" jatuh ke jalur refund yang nggak pernah dirancang sebagai batas keamanan.
- **Desimal itu footgun klasik:** 6 vs 18 desimal — satu baris normalisasi yang kelewat bikin perbandingan jadi nggak bermakna, tapi kode tetap jalan tanpa error.
- **String concatenation tanpa separator:** market-ID yang ditempel mentah-mentah bisa tabrakan dan salah petain denominasi — bug handling string yang berakibat finansial.
- **Insurance fund itu pot bersama:** logika overpay apa pun langsung nguras dana semua orang, bukan cuma satu pasar.

### Apakah kasus serupa akan terulang?

Jalur binary-options Injective sendiri sudah dimatikan di mainnet — kasus spesifik ini tertutup. Tapi pola dasarnya generik dan keluarga oracle-nya masih hidup: 14 insiden oracle di 2026 dengan bukti teknis publik, ~$251,2 jt gross (Guardian.security) — dari harga tipis/spot, signer yang dikompromikan, feed yang salah konfigurasi, sampai accounting yang bisa dimanipulasi. Selama ada protokol settlement/derivatif yang bandingin angka lintas denominasi tanpa normalisasi, atau yang punya jalur fallback saat oracle mati, varian baru akan terus muncul.

### Apakah proyek lain sudah menutup celah ini?

- **Yang sudah menutup:** Injective sendiri (patch + binary options dimatikan). Pola perbaikannya standar: normalisasi desimal, denomination check, blokir settlement saat oracle basi, cap payout.
- **Yang masih terbuka:** protokol settlement/derivatif/options baru yang belum ngecek dua hal ini — normalisasi satuan dan jalur "oracle mati". Nggak bisa diklaim ekosistem sudah bersih; pengecekannya per protokol, dan di situlah kerjaan hunter.

### Pelajaran buat bug bounty hunter

Ya — ini checklist yang sistematis dan bisa diulang di tiap protokol derivatif:

1. Cari semua tempat harga oracle dibandingin dengan nilai tersimpan — cek desimal kedua sisi.
2. Cari jalur "no price / stale price" — revert atau jatuh ke payout?
3. Cek konstruksi ID dan pemetaan denom fund — concatenation tanpa separator?
4. Cek cap: bisakah payout melebihi collateral?
5. Cek self-trading: bisakah satu aktor ambil kedua sisi?

## Catatan

Halaman HackViz nggak nunjukin kode rentan lengkap — panel Code cuma berisi `// safeharbor.1`. Angka $4,9 jt / ~1.980 ETH dari analis on-chain; Injective belum merilis angka resmi. Ada selisih pembulatan: header halaman $4,9 jt, narasi lama "$5M".
