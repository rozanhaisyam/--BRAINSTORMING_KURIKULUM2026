# 071 — AUDIT KESELARASAN KURIKULUM SISTEKIN 2026 (VERIFIKASI LINTAS-DOKUMEN)
## Laporan Pemeriksaan Keselarasan Struktur, Kode, Nama, SKS, dan Pemetaan CPL Antar-Dokumen Kurikulum

**Program Studi Sistem dan Teknologi Informasi (S1) — Fakultas Sains dan Teknologi Informasi (FSTI) Universitas Widyagama Malang**

**Tanggal Audit:** 18 Desember 2026
**Status Dokumen:** Laporan Audit Keselarasan (Verification Report)
**Cakupan:** Dokumen utama `KURIKULUM2026_REVISI/` — `000`, `004`, `005`, `007`, `011`, `043 (FST)`, `055 (OBE Portofolio)`
**Standar Rujukan:** Permendikbudristek No. 53/2023, APTIKOM OBE IS2020/IT2017, LAM INFOKOM Kriteria 1/6/9

---

## RINGKASAN EKSEKUTIF

Audit ini membandingkan **6 dokumen kunci** yang merepresentasikan ekosistem kurikulum SISTEKIN 2026 secara silang: struktur (005), matriks keterlacakan (004), formulasi CPMK (007), implementasi OBE (011), matriks FST (043), dan portofolio OBE (055), dengan **005 sebagai ground truth struktur**.

**Kesimpulan utama:**
- **DOKUMEN 005 (Struktur)** tetap merupakan acuan makro yang **aritmetika-valid**: 67 MK portofolio / 55 MK paket / 146 SKS, dengan distribusi per semester yang benar (19/20/20/21/21/19/20/6).
- **TIDAK SELARAS secara substantif ditemukan pada 2 area kritis**:
  1. **Nama FST-204 & FST-205** — 005 menggunakan nama yang berbeda dari 007/004/043/055 (konflik P0).
  2. **Kode STI-624/STI-625 hilang dan kode STI-726/STI-727 duplikat** di 004 & 011 — dokumen turunan ini masih menyertakan **skema lama pra-pertukaran Sem 6/7** (konflik P0/P1).
- **Beberapa inkonsistensi SKS & penamaan** berskala kecil-menengah (P1/P2) tercatat, termasuk referensi usang di 000 CHANGELOG.

### Tabel Rekapitulasi Status Audit

| No | Aspek yang Diaudit | Status | Prioritas |
|:---:|---|:---:|:---:|
| 1 | Nama FST-204 & FST-205 (005 vs 007/004/043/055) | ❌ Konflik substantif | **P0** |
| 2 | Kehadiran STI-624 & STI-625 di 004 & 011 | ❌ Hilang (digantikan STI-726/727 lama) | **P0** |
| 3 | Duplikasi kode STI-726 & STI-727 di 004 & 011 | ❌ Kode muncul ganda (skema lama + baru) | **P1** |
| 4 | SKS STI-727 (2 vs 3 SKS) | ❌ Berbeda antar dokumen | **P1** |
| 5 | Referensi usang STI-625 di 000 CHANGELOG | ❌ Mengacu skema lama | **P1** |
| 6 | Keseragaman penamaan MK (dan vs &, Bahasa) | ⚠️ 42+ MK berbeda secara kosaka | **P2** |
| 7 | Kehilangan MKU-406 & MKU-508 di 007 | ⚠️ 0 SKS — sesuai kebutuhan CPMK | **P2** |
| 8 | Komposisi makro (67 MK / 146 SKS / 8 semester) | ✅ Selaras di 005 & 000 | — |
| 9 | Aritmetika distribusi SKS per semester (005) | ✅ Valid | — |
| 10 | Pemetaan 14 CPL & 4 PL & 3 PEO | ✅ Selaras makro | — |
| 11 | Kepadatan 13 MK FST / 36 SKS (043) | ✅ Selaras | — |
| 12 | Pemetaan FST di 043 vs 007 (nama, SKS, prasyarat, CPL) | ✅ Selaras (043 mengikuti 007) | — |

---

## 1. METODOLOGI

Audit dilakukan dengan **tiga teknik** agar temuan dapat direproduksi:

| Teknik | Penerapan |
|---|---|
| **Parsing otomatis** | Script Python memparsing kode MK (`FST/STI/MKU/STA/STB/STC-###`) dari 6 dokumen, lalu membandingkan set kode, nama, SKS, semester, dan prasyarat. |
| **Diff lintas-dokumen** | Membandingkan atribut yang sama (nama MK, SKS, semester, prasyarat, CPL) antar file, dengan 005 sebagai acuan. |
| **Verifikasi manual** | Pemeriksaan baris-per-baris pada temuan otomatis untuk menghindari false positive (terutama kolom SKS yang rentan salah-parse). |

---

## 2. BASIS ACUAN: DOKUMEN 005 (GROUND TRUTH)

Dokumen `005_STRUKTUR_KURIKULUM_8_SEMESTER_DAN_PEMINATAN.md` merupakan **acuan struktur final** dengan komposisi:

| Kelompok | MK | SKS |
|---|:---:|:---:|
| MKWU | 8 | 13 |
| FSTI | 13 | 36 |
| Core STI | 28 | 79 |
| Elektif (Peminatan) | 18 ditawarkan / 6 ditempuh | 18 |
| **Total Paket** | **55** | **146** |
| **Portofolio** | **67** | **182** |

**Distribusi SKS per semester (valid):** Sem 1=19, Sem 2=20, Sem 3=20, Sem 4=21, Sem 5=21, Sem 6=19, Sem 7=20, Sem 8=6 → **146 SKS**.

### 2.1 Data FST (13 MK / 36 SKS) — Acuan 005

| Kode | Nama (005) | SKS | Semester | Prasyarat |
|---|---|:---:|:---:|---|
| `FST-101` | Dasar Teknologi Digital | 2 | 1 | — |
| `FST-102` | Algoritma dan Pemrograman | 3 | 1 | — |
| `FST-203` | Struktur Data dan Algoritma | 3 | 2 | `FST-102` |
| **`FST-204`** | **Pengantar Kecerdasan Artifisial & Data** | 2 | 2 | `FST-101` |
| **`FST-205`** | **Bahasa Inggris Dasar untuk TI** | 2 | 2 | — |
| `FST-206` | Etika Profesi & Hukum Digital | 2 | 2 | — |
| `FST-207` | Sistem Basis Data | 3 | 2 | `FST-102` |
| `FST-408` | Probabilitas dan Statistika | 3 | 4 | `STI-102` |
| `FST-610` | Capstone Project FSTI | 3 | 6 | `STI-523`, ≥100 SKS |
| `FST-611` | Metodologi Penelitian | 2 | 6 | ≥76 SKS |
| `FST-612` | Praktik Kerja Lapangan (PKL) | 3 | 6 | ≥100 SKS |
| `FST-613` | Pra-Skripsi / Seminar Proposal | 2 | 6 | `FST-611` (bersamaan), ≥100 SKS |
| `FST-714` | Skripsi / Tugas Akhir | 6 | 8 | `FST-613`, ≥120 SKS |

### 2.2 Data Core STI (28 MK / 79 SKS) — Acuan 005 (Khusus Sem 6-7)

| Kode | Nama (005) | SKS | Semester | Prasyarat |
|---|---|:---:|:---:|---|
| `STI-624` | Pembelajaran Mendalam & Jaringan Saraf | 3 | 6 | `STI-413` |
| `STI-625` | Rekayasa Platform Digital | 3 | 6 | `STI-416` |
| `STI-726` | Integrasi Layanan Cerdas Berbasis AI | 3 | 7 | `STI-413`, `STI-416` |
| `STI-727` | Smart City & Pemerintahan Digital | **2** | 7 | `STI-521` |
| `STI-728` | Inovasi Teknologi dan Startup Digital | 3 | 7 | `STI-625`, `MKU-204` |

---

## 3. TEMUAN AUDIT

### 3.1 ❌ TEMUAN P0-1: Konflik Nama FST-204 & FST-205

**Dokumen yang bertentangan:**

| Kode MK | Nama di **005** (Struktur) | Nama di **007** (CPMK) | Nama di **004** (Matriks) | Nama di **043** (FST) | Nama di **055** (OBE) |
|---|---|---|---|---|---|
| **FST-204** | Pengantar Kecerdasan Artifisial & Data | Organisasi dan Arsitektur Komputer | Organisasi & Arsitektur Kom | Organisasi dan Arsitektur Komputer | Organisasi & Arsitektur Kom |
| **FST-205** | Bahasa Inggris Dasar untuk TI | Pemrograman Lanjut | Pemrograman Lanjut (OOP) | Pemrograman Lanjut | Pemrograman Lanjut (OOP) |

**Dampak:**
- 005 merepresentasikan FST-204 sebagai mata kuliah **AI & Data** dan FST-205 sebagai **Bahasa Inggris TI**.
- 007 (master CPMK), 004 (matriks keterlacakan), 043 (matriks FST), dan 055 (portofolio OBE) secara konsisten merepresentasikan FST-204 sebagai **Organisasi & Arsitektur Komputer** dan FST-205 sebagai **Pemrograman Lanjut (OOP)**.
- **Prasyarat juga berbeda:** 005 FST-205 prasyarat = — (tidak ada), sedangkan 007 FST-205 prasyarat = `FST-102` (logis untuk Pemrograman Lanjut/OOP).
- **Rumusan CPMK di 043** (yang mengacu 007) dibangun untuk *Computer Org & Arch* dan *Advanced OOP* — CPMK ini **tidak selaras** jika FST-204/205 sebenarnya adalah AI & Data / Bahasa Inggris.

**Akar masalah:** 005 belum diperbarui penamaan FST-204/FST-205 setelah penyelarasan CPMK di 007, atau sebaliknya — 007/004/043/055 mengadopsi penamaan yang berbeda dari 005. Karena 007 adalah **master CPMK yang authoritative** dan 4 dokumen turunan konsisten mengikutinya, kemungkinan 005 adalah dokumen yang **menggunakan penamaan usang** untuk FST-204/205.

**Rekomendasi:** Sepakati satu versi nama (disarankan mengikuti **007/004/043/055**: FST-204 = Organisasi & Arsitektur Komputer, FST-205 = Pemrograman Lanjut), lalu revisi **005** agar selaras.

---

### 3.2 ❌ TEMUAN P0-2: STI-624 & STI-625 Hilang di 004 & 011

| Kode MK | Ada di 005 | Ada di 007 | Ada di 004 | Ada di 011 |
|---|:---:|:---:|:---:|:---:|
| `STI-624` (Pembelajaran Mendalam & Jaringan Saraf) | ✅ | ✅ | ❌ | ❌ |
| `STI-625` (Rekayasa Platform Digital) | ✅ | ✅ | ❌ | ❌ |

**Dampak:**
- **004 (Matriks Keterlacakan CPL↔MK)** hanya memuat **65 MK** — kehilangan STI-624 dan STI-625. Akibatnya, pemetaan CPL untuk kedua MK ini tidak tercatat di matriks keterlacakan utama.
- **011 (Implementasi Modul OBE)** juga hanya memuat **65 MK** — kehilangan STI-624 dan STI-625 dari daftar pemetaan CPL-MK.
- Padahal **007 (Formulasi CPMK)** sudah memuat STI-624/625 secara lengkap.

**Akar masalah:** 004 & 011 belum di-update pasca **pertukaran Sem 6/7** (Dok. 050) dan restrukturisasi kode Core STI (Dok. 027/029). Dokumen ini masih memakai **skema lama** untuk Sem 6/7.

**Rekomendasi:** Tambahkan baris STI-624 & STI-625 di 004 (Tabel 3.x) dan 011 (Sheet 5 & Sheet 7) sesuai data 005/007.

---

### 3.3 ❌ TEMUAN P1-3: Duplikasi Kode STI-726 & STI-727 di 004 & 011

**004** memuat kode STI-726 dan STI-727 **dua kali** dengan nama & semester berbeda:

| Kode | Semester | Nama di 004 (Baris) | Sesuai 005? |
|---|---|---|:---:|
| `STI-726` | Sem 6 | Deep Learning & Neural Net | ❌ (005: STI-624) |
| `STI-727` | Sem 6 | Digital Platform Engineering (3 SKS) | ❌ (005: STI-625) |
| `STI-726` | Sem 7 | Integrasi Layanan Cerdas AI | ✅ |
| `STI-727` | Sem 7 | Smart City & Pem. Digital (2 SKS) | ✅ |

**011** juga memuat kode STI-726 dan STI-727 **dua kali**:

| Kode | Semester | Nama di 011 | Sesuai 005? |
|---|---|---|:---:|
| `STI-726` | Sem 6 | Deep Learning & Neural Networks (+P) | ❌ (005: STI-624) |
| `STI-727` | Sem 6 | Digital Platform Engineering (+P) | ❌ (005: STI-625) |
| `STI-726` | Sem 7 | Integrasi Layanan Cerdas Berbasis AI (+P) | ✅ |
| `STI-727` | Sem 7 | Smart City & Pemerintahan Digital | ✅ |

**Dampak:**
- Kode STI-726/STI-727 muncul **ganda** di 004 dan 011 — matriks keterlacakan tidak uniq.
- Komposisi Sem 6 di 011 (line 189) masih menulis "STI-726 Deep Learning (3) / STI-727 Digital Platform Eng (3)" — bukan STI-624/STI-625.
- Pemetaan CPL di baris duplikat akan rancu dan berpotensi salah hitung dalam sistem.

**Rekomendasi:** Hapus baris skema lama (Sem 6 dengan nama Deep Learning/Platform Eng di kode STI-726/727), tambahkan STI-624/625 sebagai kode yang benar untuk Sem 6.

---

### 3.4 ⚠️ TEMUAN P1-4: SKS STI-727 Berbeda (2 vs 3)

| Dokumen | SKS STI-727 | Konteks |
|---|:---:|---|
| **005** | **2** | Sem 7, Teori — skema final |
| **004** | 3 | Sem 6 (skema lama: "Digital Platform Engineering") |
| **001/007** | 2 | Sem 7 — sesuai 005 |

**Catatan:** Perbedaan 3 SKS vs 2 SKS muncul karena 004 baris lama menggunakan kode STI-727 untuk MK 3 SKS (Digital Platform Engineering). Setelah penyelarasan, STI-727 = Smart City (2 SKS) di Sem 7, dan MK 3 SKS Deep Learning/Platform Eng pindah ke STI-624/625. **Rekomendasi:** Pastikan semua dokumen menggunakan STI-727 = 2 SKS.

---

### 3.5 ⚠️ TEMUAN P1-5: Referensi Usang STI-625 di 000 CHANGELOG

Dokumen `000_CHANGELOG_ALIGNMENT_FINAL.md` (line 48-50) menyebut:
> **STI-625 Smart City & Pemerintahan Digital (Sem 6):** 3 SKS → 2 SKS

Ini **tidak sesuai skema final**:
- 005: `STI-625` = **Rekayasa Platform Digital** (Sem 6, 3 SKS).
- 005: `STI-727` = **Smart City & Pemerintahan Digital** (Sem 7, 2 SKS).

Referensi di 000 mengindikasikan bahwa pada saat perubahan SKS dilakukan, STI-625 masih diidentikkan dengan Smart City (skema lama). Referensi ini usang dan dapat menyesatkan pembaca. **Rekomendasi:** Revisi 000 agar merujuk `STI-727 Smart City & Pemerintahan Digital (Sem 7): 3 SKS → 2 SKS`.

---

### 3.6 ⚠️ TEMUAN P2-6: Keseragaman Penamaan MK (42+ MK Berbeda Kosakata)

Perbedaan penamaan bersifat **kosakatanya** (dan vs &, singkatan, Bahasa Indonesia vs Inggris), bukan substantif. Contoh:

| Kode | 005 (Struktur) | 004/011 (Turunan) |
|---|---|---|
| `FST-102` | Algoritma dan Pemrograman | Algoritma & Pemrograman |
| `FST-203` | Struktur Data dan Algoritma | Struktur Data & Algoritma |
| `FST-206` | Etika Profesi & Hukum Digital | Etika Profesi & Hukum Dig. |
| `STI-101` | Pengantar Sistem dan Teknologi Informasi | Pengantar Sistem & TI |
| `STI-413` | Pembelajaran Mesin | Machine Learning |
| `STI-726` | Integrasi Layanan Cerdas Berbasis AI | Integrasi Layanan Cerdas AI |
| `STI-728` | Inovasi Teknologi dan Startup Digital | Inovasi & Startup Digital |
| `STA-501` | Sistem Pendukung Keputusan | Decision Support Systems |
| `STB-501` | Keamanan Jaringan dan Forensik Digital | Network Security & Digital Forensics |
| `STC-501` | Riset & Desain Pengalaman Pengguna (UX) | User Experience Research & Design |

**Dampak:** Tidak mengganggu isi, tetapi mengurangi keterbacaan dan konsistensi dokumen akreditasi. **Rekomendasi:** Standarisasi penamaan di seluruh dokumen turunan mengikuti **nama resmi di 005**.

---

### 3.7 ⚠️ TEMUAN P2-7: MKU-406 & MKU-508 Tidak Ada di 007

| Kode | 005 | 007 | Keterangan |
|---|:---:|:---:|---|
| `MKU-406` (Agama II) | ✅ 0 SKS | ❌ | MK 0 SKS — tidak memerlukan CPMK |
| `MKU-508` (Kewirausahaan II) | ✅ 0 SKS | ❌ | MK 0 SKS — tidak memerlukan CPMK |

**Kesimpulan:** Ini **bukan inkonsistensi substantif** — MK dengan 0 SKS wajar tidak memiliki CPMK. 007 memuat 65 MK yang memerlukan CPMK (semua MK berbobot SKS > 0). **Catatan:** Sebutkan dalam dokumen bahwa 007 secara desain mencakup 65 MK berbobot SKS (2 MK 0 SKS dikecualikan).

---

## 4. HASIL VERIFIKASI YANG SELALAH (✅)

| Aspek | Hasil |
|---|---|
| **Komposisi makro** | 67 MK portofolio / 55 MK paket / 146 SKS — selaras di 000 & 005. |
| **Aritmetika SKS per semester** | 005 valid: 19/20/20/21/21/19/20/6 = 146 SKS. |
| **13 MK FST / 36 SKS** | 005, 004, 043, 055 semuanya konsisten (kecuali nama FST-204/205). |
| **Pemetaan FST di 043 vs 007** | 043 (matriks FST) **selaras** dengan 007: nama, SKS, tipe, semester, prasyarat, CPL, CPMK ABCD, dan rencana 16 pertemuan. |
| **14 CPL / 4 PL / 3 PEO** | Selaras makro di 000, 004, 011, 043, 055. |
| **Pemetaan CPL di 055** | 055 (portofolio OBE) konsisten dengan 004/011 untuk MK yang ada (kecuali FST-204/205 & STI-624/625/726/727). |
| **Tidak ada kode fiktif** | Tidak ada kode MK di dokumen turunan yang tidak ada di 005 (selain duplikasi STI-726/727). |

---

## 5. REKOMENDASI TINDAK LANJUT

### Prioritas P0 (Harus segera diperbaiki)
1. **Sepakati dan standardisasi nama FST-204 & FST-205** di seluruh dokumen. Disarankan mengikuti **007/004/043/055** (FST-204 = Organisasi dan Arsitektur Komputer; FST-205 = Pemrograman Lanjut), lalu **revisi 005**.
2. **Tambahkan STI-624 & STI-625** di **004** (matriks keterlacakan) dan **011** (implementasi OBE) sesuai data 005/007.

### Prioritas P1 (Perbaiki dalam siklus berikutnya)
3. **Hapus baris skema lama STI-726/727 di Sem 6** dari **004** dan **011** — ganti dengan STI-624/STI-625.
4. **Standardisasi SKS STI-727 = 2 SKS** di semua dokumen (sesuai 005 final).
5. **Revisi 000 CHANGELOG** — perbarui referensi STI-625 Smart City menjadi STI-727 Smart City (Sem 7).

### Prioritas P2 (Pembenahan kosmetik)
6. **Standardisasi penamaan** 42+ MK di dokumen turunan mengikuti nama resmi 005 (dan → &, singkatan, Inggris → Indonesia).
7. **Catatan transparansi:** tambahkan catatan bahwa 007 mencakup 65 MK berbobot SKS (2 MK 0 SKS dikecualikan).

---

## 6. KESIMPULAN

Kurikulum SISTEKIN 2026 **secara makro selaras** — komposisi 67 MK / 146 SKS / 8 semester, 3 PEO, 4 PL, 14 CPL, dan skema 4x asesmen telah konsisten di sebagian besar dokumen. **Namun, masih terdapat 2 inkonsistensi kritis (P0) dan 3 inkonsistensi signifikan (P1)** yang harus diselesaikan agar seluruh ekosistem dokumen siap untuk penyusunan Buku KPT dan akreditasi:

1. **FST-204/FST-205** — perlu penetapan nama tunggal (005 vs 007/004/043/055).
2. **STI-624/STI-625 hilang & STI-726/727 duplikat** di 004/011 — dokumen turunan belum mengikuti skema final Sem 6/7.

Setelah rekomendasi P0 dan P1 ditindaklanjuti, seluruh dokumen kurikulum dapat dinyatakan **100% selaras** dan siap sebagai *single source of truth* untuk akreditasi.

---

*Laporan audit ini disusun sebagai bagian dari siklus penjaminan mutu kurikulum SISTEKIN 2026. Semua temuan dapat direproduksi melalui parsing otomatis dan verifikasi manual terhadap dokumen sumber di folder `KURIKULUM2026_REVISI/`.*
