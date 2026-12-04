# Sistem Dynamic Next-Step Decision untuk Pengujian Keamanan Aplikasi Web

Pengembangan Sistem Dynamic Next-Step Decision Berbasis Large Language Model dan Analisis HTTP History untuk Pengujian Keamanan Aplikasi Web.

Proyek Tugas Akhir, Program Studi Sarjana Terapan Teknik Informatika, Politeknik Negeri Malang. Pengembang: Stevan Zaky Setyanto.

> **Status: tahap perencanaan.** Belum ada kode yang diimplementasikan. Rancangan pada dokumen ini bersifat awal dan dapat berubah sesuai arahan dosen pembimbing.

## Tujuan

Mengembangkan sistem yang membantu pengujian keamanan aplikasi web dengan:

1. merekam HTTP History dari interaksi pengguna melalui browser (grey-box),
2. menyusun state terstruktur (endpoint, method, parameter, sesi, relasi request),
3. memakai Large Language Model untuk memilih langkah pengujian berikutnya secara iteratif dari kandidat aksi yang dibatasi kebijakan keamanan,
4. memverifikasi setiap temuan melalui evidence yang dapat diperiksa.

## Rencana komponen

| Komponen | Peran |
|---|---|
| Browser Interaction | Pengguna login dan menavigasi aplikasi target |
| HTTP Proxy / History | Merekam request dan response |
| Parser dan Context Manager | Membentuk dan memperbarui state |
| LLM Planner | Memilih aksi berikutnya dari kandidat |
| Policy Gate | Memblokir atau meminta persetujuan untuk aksi berisiko |
| Testing Engine | Menjalankan aksi yang diizinkan |
| Evidence dan Result Analysis | Menyimpan bukti dan status verifikasi |
| Reporting | Menyajikan temuan beserta evidence |

## Ruang lingkup

- Target pengujian: aplikasi web milik sendiri atau laboratorium yang diizinkan.
- Mode utama: grey-box (login manual oleh pengguna). Mode black-box (hanya URL) menjadi baseline pembanding.
- Fokus awal: broken access control lintas sesi.
- Evaluasi: membandingkan sistem dengan dan tanpa konteks HTTP History terstruktur.

## Pernyataan etika dan keselamatan

- Sistem hanya boleh dipakai pada aplikasi **milik sendiri atau lingkungan laboratorium yang secara eksplisit diizinkan**.
- Aksi berisiko memerlukan persetujuan pengguna, dan aksi `DELETE` diblokir secara default.
- Repo ini **tidak** berisi kredensial, token sesi, kunci API, atau rekaman HTTP History dari sistem nyata.

## Lisensi

Belum ditentukan.
