# Pelajaran 04 — Fogo Foundation: Wallet Compromise (2026)

- **Protokol:** Fogo Foundation (chain Fogo)
- **Kerugian:** ~$3 juta (400 juta FOGO, ~4% dari pasokan genesis 10 miliar, >10% dari ~3,88 miliar yang beredar), diungkap 29 Agu 2026
- **Sumber:** https://hackviz.shredsecurity.io/hack/fogo-foundation-2026

## Apa yang terjadi

Aktor tak dikenal mengompromikan wallet yang dikendalikan Foundation dan mentransfer 400 juta FOGO senilai ~$3 juta. Ini insiden infrastruktur treasury — BUKAN exploit smart contract, BUKAN exploit konsensus. Tim memberi peringatan ke exchange, penegak hukum, dan firma forensik; validator menghentikan mainnet buat membatasi alamat-alamat terkait attacker sebelum upgrade jaringan. Dana staking user dan wallet pribadi dilaporkan tidak terdampak.

## Rantai serangan

1. Attacker — vektor tidak diketahui.
2. Compromise — Foundation wallet dikompromikan.
3. Foundation wallet (vault) — transfer tidak sah.
4. Attacker EOA — megang ~$3 juta FOGO curian.

## Kenapa berhasil

Kegagalan manajemen kunci operasional di lapisan Foundation. Vektor pastinya TIDAK diungkap di pernyataan publik — kandidatnya: private key bocor atau kompromi infrastruktur cloud. Wallet treasury-nya single-key (tanpa multi-sig), tanpa cold storage, tanpa alert real-time buat pergerakan besar. Chain-nya sendiri baik-baik saja — uangnya ada di wallet, bukan di kontrak.

## Mitigasi

- Multi-sig + cold storage buat wallet Foundation.
- Alert real-time buat pergerakan treasury yang besar.
- Simulasi What-If di halaman: cuma Ops = sebagian kecegah (multi-sig bakal ngeblok kompromi single-key); cuma Monitoring = sebagian kecegah (alert lebih cepat, tapi transfer tetap terjadi); keduanya aktif = sepenuhnya kecegah.

## Pola buat hunting

Kelas ini sebagian besar DI LUAR scope bug bounty — nggak ada program yang ngasih scope buat nyolong kunci atau social engineering karyawan. Tapi terjemahan hunting-nya ada di kode:

- **Cari single point of failure di kontrol admin.** Fungsi drain/upgrade/withdraw yang cuma butuh satu owner? Tanpa timelock? Proxy upgradeable dengan admin single-key? Itu versi on-chain dari wallet single-key Fogo.
- **Cek siapa yang bisa apa.** Daftar semua peran admin dan apa yang bisa mereka lakukan sendiri tanpa persetujuan kedua.
- **Opsec pribadi:** jangan pernah simpan seed/private key di cloud; buat apa pun yang serius, pake hardware wallet + multi-sig.

## Analisis mendalam

### Kenapa ini terjadi

- **Satu kunci = kendali penuh.** Treasury wallet tanpa multi-sig berarti satu kebocoran kunci = seluruh dana.
- **Key management dianggap urusan ops, bukan keamanan.** Padahal kunci treasury itu aset paling berharga di proyek.
- **Nggak ada monitoring.** Transfer 400 juta FOGO (10%+ dari yang beredar) terjadi tanpa alert yang menghentikannya.
- **Chain-nya tidak salah apa-apa.** Ini yang bikin kelas ini licin: audit smart contract secanggih apa pun nggak akan nemu apa-apa, karena bug-nya bukan di kode.

### Apakah kasus serupa akan terulang?

Ya — ini kelas tertua dan paling sering terulang. Binance Oktober 2026 ($6,3 miliar) itu keluarga yang sama di skala lebih besar: laptop engineer dikompromikan → wallet signing service. Contoh lama: Ronin 2022 ($625 juta) — validator keys dikompromikan lewat social engineering. Vektor Fogo sendiri tidak diungkap — dan itu juga pola: foundation sering tidak mengumumkan bagaimana kunci mereka bocor.

### Apakah proyek lain sudah menutup celah ini?

- **Yang sudah menutup:** multi-sig + cold storage + monitoring sudah standar buat treasury yang serius. Respons Fogo sendiri (halt mainnet + upgrade) itu respons tata kelola, bukan perbaikan kode.
- **Yang masih terbuka:** foundation/proyek kecil yang masih jalanin treasury single-key hot wallet. Perbaikannya sudah diketahui; adopsinya tidak merata.

### Pelajaran buat bug bounty hunter

Kelas ini ngajarin dua hal:

1. **Batas scope itu nyata.** Kerugian terbesar (Fogo $3 jt, Binance $6,3 miliar, Ronin $625 jt) datang dari kunci/orang — persis permukaan yang TIDAK ADA di scope program bounty mana pun. Hunter yang cuma nyari bug kode nggak akan nemu kelas ini, dan program bounty memang sengaja tidak mengizinkan ngetesnya.
2. **Yang bisa dicari di kode adalah bayangannya:** kontrol admin single-key, fungsi drain tanpa timelock, proxy dengan admin tunggal. Itu jejak on-chain dari masalah yang sama.

## Catatan

Vektor serangan pasti tidak diungkap; tidak ada alamat attacker, hash transaksi, atau jumlah yang berhasil dipulihkan di halaman HackViz. Tautan "View on Explorer" di halaman mengarah ke fogo.io, bukan ke explorer.
