# csix-chfi

![banner csix-chfi](assets/banner.svg)

**Panduan belajar CHFI lengkap bilingual (EN/ID) — otoritas hukum, rantai bukti, konsep akuisisi, artefak, linimasa, pelaporan, lab, dan karier. Hanya bukti yang sah. Tanpa prosedur pemalsuan atau pelacakan.**

[![CI](https://github.com/siedysoes/csix-chfi/actions/workflows/ci.yml/badge.svg)](https://github.com/siedysoes/csix-chfi/actions/workflows/ci.yml)
[![Lisensi MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Pages](https://img.shields.io/badge/GitHub%20Pages-live-22d3ee)](https://siedysoes.github.io/csix-chfi/)
[![EC-Council](https://img.shields.io/badge/EC--Council-CHFI-22d3ee)](https://www.eccouncil.org/certification/computer-hacking-forensic-investigator/)

`csix-chfi` adalah basis pengetahuan terstruktur tentang jalur **EC-Council
Certified Hacking Forensic Investigator (CHFI)**. Halaman resmi diperiksa
**27 Nov 2026**. Kata-kata program, logistik ujian, harga, masa berlaku,
pembaruan, angka CPE atau CPD, dan bobot domain dapat berubah, jadi verifikasi
semuanya di [halaman resmi](https://www.eccouncil.org/certification/computer-hacking-forensic-investigator/)
sebelum mengambil keputusan.

Situs ini menjelaskan makna kredensial tersebut, perbandingannya dengan GCFA,
EnCE, dan CFCE, mengapa otoritas hukum serta penyerahan bukti mendahului kontak
dengan bukti, bagaimana penyelidikan berjalan dari penerimaan hingga tinjauan,
apa yang benar-benar diminta oleh domain inti seperti akuisisi, artefak,
linimasa, memori, jaringan, web, seluler, dan cloud, bagaimana menulis temuan
yang tahan pemeriksaan, serta bagaimana membangun portofolio yang aman.

Setiap artikel adalah **panduan belajar lengkap** (sekitar 4.200–5.500 kata)
dengan tujuan belajar, blok kedalaman teknis wajib (kolom artefak konkret,
nilai contoh sintetis, rekaman kerja, pemeriksaan penentang, dan jebakan
interpretasi), diagram keputusan ASCII, studi kasus fiktif, latihan skenario
beserta kunci jawaban, templat yang bisa disalin, glosarium, dan catatan
verifikasi bertanggal. Materi ini dibuat untuk dipelajari, bukan dibaca sekilas.
[Standar penulisan](WRITING-STANDARD.md) menolak isi umum yang datar: minimal
60% setiap artikel harus spesifik untuk topiknya.

> ⚠️ **Sumber belajar independen.** CHFI, EC-Council, dan nama kredensial atau
> produk lainnya adalah merek dagang milik pemiliknya. Proyek ini **tidak resmi**
> serta **tidak berafiliasi atau didukung oleh EC-Council**. Tidak ada materi
> kursus resmi, reproduksi lab, *exam dumps*, atau konten berhak cipta. Durasi
> ujian, jumlah soal, nilai lulus, harga, aturan ulang, masa berlaku, angka CPE
> atau CPD, dan bobot domain sengaja tidak dinyatakan sebagai fakta permanen —
> verifikasi semuanya di halaman resmi.
>
> 🛡️ **Hanya bukti yang sah.** Panduan ini mengajarkan otoritas hukum,
> penyerahan, penalaran, dokumentasi, dan pertahanan. **Tidak ada perintah,
> prosedur akuisisi, langkah mengubah bukti, petunjuk anti-forensik, metode
> pemulihan kata sandi atau kunci, pelacakan tersembunyi, atau panduan
> pengawasan.** Topik teknis dijelaskan secara konseptual: apa idenya, bukti apa
> yang akan membuktikannya, bagaimana mendokumentasikannya, dan bagaimana
> mempertahankannya. Berlatihlah hanya dengan data sintetis atau bukti yang
> memang menjadi tanggung jawab Anda sesuai mandat.
>
> 📄 **Bukan nasihat.** Ini edukasi, bukan nasihat hukum, keuangan, pajak, atau
> regulasi. Statistik vendor dan kisah pembelajar adalah klaim pemasaran, bukan
> jaminan.

> 🌐 **Baca di web:** **https://siedysoes.github.io/csix-chfi/**

## Isi situs

### Fundamental (4 artikel)

| Artikel | Yang dipelajari |
|---------|-----------------|
| [Apa Itu CHFI](id/fundamentals/what-is-chfi.md) | Makna kredensial dan siapa yang cocok |
| [CHFI vs GCFA, EnCE & CFCE](id/fundamentals/chfi-vs-others.md) | Membandingkan lingkup dan audiens, bukan gengsi |
| [Otoritas Hukum, Rantai Bukti & Etika](id/fundamentals/legal-and-ethics.md) | Mandat, persetujuan, yurisdiksi, privasi, dan gerbang STOP |
| [Siklus Investigasi: Dari Penerimaan ke Pengadilan](id/fundamentals/investigation-lifecycle.md) | Alur kerja menyeluruh sebagai gerbang yang bisa ditinjau |

### Ujian & Latihan (6 artikel)

| Artikel | Yang dipelajari |
|---------|-----------------|
| [Sertifikasi CHFI & Verifikasi](id/exam/certification-and-verification.md) | Tangga sumber, pengamatan bertanggal, dan keyakinan klaim |
| [Lab, Toolkit & Latihan Aman](id/exam/labs-and-toolkits.md) | Isolasi, kebenaran dasar sintetis, jurnal, dan pembongkaran |
| [Domain Inti: Bukti, Artefak & Analisis](id/exam/core-domains.md) | Akuisisi, metadata, linimasa, volatilitas, dan corroborasi |
| [Penulisan Laporan & Kesaksian Ahli](id/exam/report-and-testimony.md) | Peta klaim, keterbatasan, tinjauan rekan, dan batas lisan |
| [Rencana Belajar Praktis](id/exam/study-plan.md) | Loop mingguan, mengingat, umpan balik, dan plateau |
| [Biaya, Masa Berlaku & CPD](id/exam/cost-validity.md) | Kategori biaya dan catatan kebijakan bertanggal |

### Jalur Karier (3 artikel)

| Artikel | Yang dipelajari |
|---------|-----------------|
| [Karier Setelah CHFI](id/career/chfi-careers.md) | Peran DFIR dipetakan dari tugas, otoritas, dan keterampilan bukti |
| [Membangun Portofolio yang Aman](id/career/safe-portfolio.md) | Artefak sintetis yang menunjukkan penalaran tanpa kebocoran |
| [Sertifikasi & Skill Berikutnya](id/career/next-steps.md) | Analisis celah sebelum memilih kedalaman, keluasan, atau lencana baru |

Setiap artikel tersedia dalam **Bahasa Inggris** (`en/`) dan **Bahasa Indonesia** (`id/`).

## Baca di web

Situs ini adalah aplikasi satu halaman statis (tanpa server, tanpa pelacakan)
yang dilayani GitHub Pages — ia merender file Markdown dari repo ini langsung:

- 🌐 **https://siedysoes.github.io/csix-chfi/**
- Tombol bahasa **EN ↔ ID** di bilah atas
- Kotak pencarian menyaring topik saat diketik
- Tautan dalam artikel berpindah tanpa memuat ulang halaman

## Struktur repo

```
csix-chfi/
├── index.html        # kerangka aplikasi web
├── app.js            # router + pencarian + pergantian bahasa
├── style.css         # tema gelap, branding cyan
├── topics.json       # manifest topik (judul + path, EN/ID)
├── assets/           # banner dan renderer vendor
├── en/               # artikel Bahasa Inggris
│   ├── fundamentals/
│   ├── exam/
│   └── career/
├── id/               # artikel Bahasa Indonesia
│   ├── fundamentals/
│   ├── exam/
│   └── career/
├── scripts/          # validator manifest dan tautan
└── .github/workflows # CI: validasi manifest + kebersihan Markdown
```

## Berkontribusi

1. Fork, lalu tambah/edit Markdown di `en/` (dan terjemahkan di `id/`).
2. Daftarkan topik baru di `topics.json` (kedua bahasa).
3. Jaga setiap artikel tetap 4.200–5.500 kata dan ikuti
   [WRITING-STANDARD.md](WRITING-STANDARD.md).
4. Jalankan `python3 scripts/validate.py` sebelum membuka pull request.

## Lisensi

MIT — lihat [LICENSE](LICENSE).
