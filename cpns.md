# Update Lengkap Formasi CPNS 2026: `D-III Teknologi Informasi` & `D-IV TRPL`

> **Terakhir diperbarui:** Rabu, **2 Desember 2026 pukul 09.00 WIB**  
> **Sumber Data:** API Live Resmi *Daftar Formasi* SSCASN BKN (`sscasn.bkn.go.id/daftar-formasi` via endpoint berbasis event `/portal/api/event` & `/portal/api/spf/01a1f6d0-b9de-7098-8ffc-ea929f5ad285` — *Seleksi CASN Nasional 2026*) + Portal & PDF Pengumuman Resmi Instansi *(Kejaksaan RI, BPKP, BPK, Kementerian Hukum, Kemlu, BSSN, Kemenkeu, Kementerian Pertanian, BPS, Kemendikdasmen, Kemenkes, Kemenag, Kemenimipas, BIN, dan Kemendukbangga/BKKBN)*.  
> **Dasar Hukum:** KepmenPANRB No. 613 Tahun 2026 (Total Nasional: **154.052 formasi**, 100% Instansi Pusat di **24 Kementerian/Lembaga**, 0 formasi Pemda) & Surat Kepala BKN No. 7758/B-KS.04.01/SD/K/2026.

---

## 0. Status Sinkronisasi Nasional CPNS 2026 (22 / 24 Instansi Pusat 100% Live di SSCASN)

Per **2 Desember 2026 pukul 09.00 WIB**, API live resmi SSCASN BKN telah **pulih penuh** dengan skema endpoint baru berbasis event (`/portal/api/event` → `/portal/api/spf/{event_id}`). Sebanyak **22 dari 24 instansi pusat CPNS 2026** kini **100% tayang live di SSCASN** dengan total **`21.429` baris formasi** dan **`132.498` kuota** (+7 instansi live dibanding snapshot 30 Nov 13:00 WIB):
- **BARU LIVE & FORMASI BARU — Kementerian Imigrasi dan Pemasyarakatan / Kemenimipas (`SDM/SA.02.01/19/2026`, `206` baris, `10.629` kuota):** Membuka **`+38` kuota `D-III Teknologi Informasi`** (*Pranata Komputer Terampil*, 100% Umum: 37 kursi *UPT Imigrasi dan Pemasyarakatan 1* + 1 kursi *Unit Pusat 1*, gaji Rp 5,24–6,55 jt, **eksklusif 1 prodi tunggal `D-III TEKNOLOGI INFORMASI` tanpa pesaing prodi lain!**) dan terkonfirmasi final **`0` kuota `D-IV TRPL`** *(9 Prakom Ahli Pertama hanya menerima `D-IV/S-1 Teknologi Informasi`)*.
- **KEMBALI LIVE — Kemendukbangga / BKKBN (`7608/KP.02.02/B4/2026`, `173` baris, `1.049` kuota):** Resmi tayang kembali live di SSCASN dengan rincian identik (`506` `D-III TI` [500 PLKB + 6 Prakom] & `1` `D-IV TRPL` [Prakom Banten]).
- **RESMI LIVE — Kemendikdasmen (`26289/B/MDM.A/KP.01.01/2026`, `1.229` baris, `3.187` kuota):** Resmi tayang live di SSCASN → **`43` kuota `D-III TI`** (100% Umum, 10 baris — 100% identik dengan PDF resmi 30 Nov) & **`0` kuota `D-IV TRPL`**.
- **TERKONFIRMASI FINAL `0` / `0` DI LIVE SSCASN (+4 Instansi):** **Badan Intelijen Negara / BIN** (`202` baris, `300` kuota), **Kemenkes** (`9.922` baris, `12.612` kuota), **BPS** (`135` baris, `7.285` kuota), dan **Kemenag** (`2.319` baris, `5.840` kuota) seluruhnya sudah live di SSCASN dan terverifikasi final **`0` `D-III TI`** serta **`0` `D-IV TRPL`**.
- **Catatan Non-CPNS di API SSCASN (Event Terpisah):** **Kementerian Sosial** kini dipisahkan ke 2 event khusus PPPK (*Seleksi CASN Sekolah Rakyat 2026*: `1.754` baris / `8.180` kuota PPPK Guru & Teknis; dan *Seleksi CASN Guru Agama Sekolah Rakyat 2026*: `258` baris / `331` kuota PPPK Guru — total `2.012` baris / `8.511` kuota non-CPNS), sehingga tidak masuk hitungan 24 instansi CPNS 2026.

| No | Instansi Pusat CPNS (Aktif 100% Live di SSCASN — 2 Des 2026 09:00 WIB) | Baris Formasi | Total Kuota | Kuota `D-III TI` | Kuota `D-IV TRPL` |
|---:|---|---:|---:|---:|---:|
| 1 | Kementerian Kehutanan | 3.782 | 70.000 | **112** | **158** |
| 2 | Kementerian Kesehatan *(BARU Live)* | 9.922 | 12.612 | 0 | 0 |
| 3 | **Kementerian Imigrasi dan Pemasyarakatan** *(BARU Live)* | 206 | 10.629 | **38** | 0 |
| 4 | Badan Pusat Statistik *(BARU Live)* | 135 | 7.285 | 0 | 0 |
| 5 | Kementerian Agama *(BARU Live)* | 2.319 | 5.840 | 0 | 0 |
| 6 | Mahkamah Agung RI | 22 | 4.430 | 0 | 0 |
| 7 | **Kementerian Pendidikan Dasar dan Menengah** *(BARU Live)* | 1.229 | 3.187 | **43** | 0 |
| 8 | Kementerian Pertanian | 1.013 | 2.364 | **22** | **1** |
| 9 | Kementerian Kelautan dan Perikanan | 606 | 2.132 | **2** | **2** |
| 10 | Badan Pengawasan Keuangan dan Pembangunan | 27 | 2.007 | **18** | 0 |
| 11 | Kementerian Keuangan | 158 | 1.915 | **10** | 0 |
| 12 | Kejaksaan Republik Indonesia | 30 | 1.660 | **520** | 0 |
| 13 | Badan Gizi Nasional | 552 | 1.618 | 0 | **26** |
| 14 | Kementerian Hukum | 53 | 1.297 | 0 | 0 |
| 15 | **Kemendukbangga / BKKBN** *(Kembali Live)* | 173 | 1.049 | **506** | **1** |
| 16 | Kementerian Hak Asasi Manusia | 16 | 1.000 | 0 | 0 |
| 17 | Kementerian Koperasi | 274 | 986 | **62** | 0 |
| 18 | Badan Pemeriksa Keuangan | 51 | 952 | 0 | 0 |
| 19 | Kepolisian Negara | 633 | 750 | 0 | **52** |
| 20 | Badan Intelijen Negara *(BARU Live)* | 202 | 300 | 0 | 0 |
| 21 | Kementerian Luar Negeri | 24 | 285 | 0 | 0 |
| 22 | Badan Siber dan Sandi Negara | 2 | 200 | 0 | 0 |
| | **TOTAL LIVE DI SSCASN (22 / 24 Instansi Pusat CPNS)** | **21.429** | **132.498** | **1.333** | **240** |

### 2 Instansi Pusat yang Belum Rilis Pengumuman Resmi & Belum Tayang di SSCASN
1. **Kementerian Pendidikan Tinggi, Sains, dan Teknologi (Kemdiktisaintek)** *(mengonfirmasi alokasi **10.456 formasi**: 10.022 dosen & tendik PTN + 225 guru & 209 tendik SMA Unggul Garuda — ditargetkan tampil penuh di SSCASN mulai **3 Desember 2026**; portal [osdm.kemdiktisaintek.go.id/pengadaan](https://osdm.kemdiktisaintek.go.id/pengadaan) masih berstatus "Menunggu Jadwal")*
2. **Kementerian Pemuda dan Olahraga (Kemenpora)** *(portal [kemenpora.go.id/pengumuman](https://www.kemenpora.go.id/pengumuman) — belum ada pengumuman CPNS 2026)*

### Jadwal Resmi Seleksi CPNS 2026
| Tahapan | Jadwal |
|---|---|
| Pengumuman Seleksi | 25 November – 9 Desember 2026 |
| **Pendaftaran Seleksi (SSCASN)** | **27 November – 21 Desember 2026** |
| Seleksi Administrasi | 27 November 2026 – 4 Januari 2027 |
| Pengumuman Administrasi & Masa Sanggah | 5 – 16 Januari 2027 |
| **Pelaksanaan SKD (CAT BKN)** | **2 – 21 Februari 2027** |
| Pengumuman Hasil SKD | 1 – 7 Maret 2027 |
| **Pelaksanaan SKB (CAT / Non-CAT)** | **30 Maret – 6 April 2027 (CAT) / 3 – 12 April 2027 (Non-CAT)** |
| Pengumuman Kelulusan Akhir | 15 – 20 April 2027 |
| Target Penetapan NIP CPNS | 1 Juni 2027 |

---

## 1. Formasi `D-III Teknologi Informasi`

> **Ringkasan 100% Live SSCASN (2 Des 2026 pukul 09.00 WIB):** **10 Instansi aktif** · **23 Jabatan** · **206 Baris Formasi** · **1.333 Kuota** (**1.257 Umum**, **76 Khusus** *[51 Disabilitas, 25 Putra/Putri Papua]*)  
> *Pembaruan 2 Des 2026:* **Kemenimipas** resmi live di SSCASN membuka **`+38` kuota** *Pranata Komputer Terampil* (**eksklusif 1 prodi tunggal `D-III TEKNOLOGI INFORMASI`**, 100% Umum, tanpa TOEFL di SSCASN); **Kemendukbangga / BKKBN** (`506` kuota) kembali live; **Kemendikdasmen** (`43` kuota) resmi live identik dengan PDF; sedangkan **BIN**, **BPS**, **Kemenkes**, dan **Kemenag** terverifikasi final **`0` formasi `D-III TI`**.

### 1.1 Tabel Rekapitulasi per Instansi & Jabatan

| No | Instansi | Jabatan | Total | Umum | Disabilitas | Papua | Unit/Lokasi | Prodi Pesaing | Rentang Gaji (SSCASN / PDF) | Usia | Syarat Khusus (SSCASN / PDF Resmi) |
|---:|---|---|---:|---:|---:|---:|---:|---:|---|---|---|
| 1 | **Kejaksaan Republik Indonesia** | Pranata Komputer Terampil | **520** | 470 | 34 | 16 | 1 | 4 prodi | Rp 7,08 jt – 7,64 jt | 18–35 th | TOEFL (min. 400)/IELTS/TOEIC asli; Surat Dokter Tinggi/Berat/BMI (dr. PNS/Fasyankes Pemerintah); Akta Lahir (jalur Papua); Suket Kepala Desa/Suku (jalur Papua) |
| 2 | **Kemendukbangga / BKKBN** | Petugas Lapangan Keluarga Berencana Terampil | **500** | 491 | 5 | 4 | 21 | 64 prodi | Rp 2,49 jt – 7,55 jt | 18–35 th | TOEFL (ITP/prediction) ≥ 450 atau IELTS ≥ 5.0 (kecuali Papua); Akta Lahir (jalur Papua); Suket Kepala Desa/Suku (jalur Papua) |
| 3 | **Kementerian Kehutanan** | Pranata Sumber Daya Manusia Aparatur Terampil | **49** | 39 | 5 | 5 | 27 | 15 prodi | Rp 2,49 jt – 6,50 jt | 18–35 th | Akta Lahir (jalur Papua); Suket Kepala Desa/Suku (jalur Papua) |
| 4 | **Kementerian Koperasi** | Arsiparis Terampil | **48** | 44 | 4 | 0 | 28 | 6 prodi | Rp 4,98 jt – 6,35 jt | 18–35 th | Standar SSCASN *(tanpa TOEFL/BMI)* |
| 5 | **Kementerian Kehutanan** | Arsiparis Terampil | **41** | 40 | 1 | 0 | 37 | 77 prodi | Rp 2,49 jt – 6,50 jt | 18–35 th | Standar SSCASN *(tanpa TOEFL/BMI)* |
| 6 | **Kemenimipas** *(BARU Live 2 Des)* | Pranata Komputer Terampil | **38** | 38 | 0 | 0 | 2 | **1 prodi tunggal!** | Rp 5,24 jt – 6,55 jt | 18–35 th | Standar SSCASN *(tanpa TOEFL/BMI di SSCASN)*; cek IPK ≥ 2,75 & syarat tinggi badan 160/155 cm di Pengumuman `SDM/SA.02.01/19/2026` |
| 7 | **Kemendikdasmen** *(Live SSCASN)* | PENGOLAH DATA DAN INFORMASI | **37** | 37 | 0 | 0 | 5 | **4–6 prodi** *(8 gabungan)* | Rp 5,44 jt – 6,64 jt | 18–35 th | IPK ≥ 3,00; SKB murni CAT; standar SSCASN *(tanpa TOEFL/BMI)* |
| 8 | **Kementerian Kehutanan** | Pranata Komputer Terampil | **22** | 22 | 0 | 0 | 19 | 8 prodi | Rp 2,49 jt – 6,50 jt | 18–35 th | Standar SSCASN *(tanpa TOEFL/BMI)* |
| 9 | **Badan Pengawasan Keuangan dan Pembangunan** | PENGOLAH DATA DAN INFORMASI | **18** | 18 | 0 | 0 | 1 | 9 prodi | Rp 7,70 jt – 9,20 jt | 18–35 th | Standar SSCASN *(tanpa TOEFL/BMI)* |
| 10 | **Kementerian Koperasi** | Pranata Komputer Terampil | **13** | 13 | 0 | 0 | 13 | 7 prodi | Rp 4,98 jt – 6,36 jt | 18–35 th | Standar SSCASN *(tanpa TOEFL/BMI)* |
| 11 | **Kementerian Keuangan** | PENGOLAH DATA DAN INFORMASI | **10** | 10 | 0 | 0 | 1 | 4 prodi | Rp 6,10 jt – 10,16 jt | 18–25 th | IPK ≥ 3,00; usia ≤ 25 th 0 bln 0 hr saat *submit*; tanpa TOEFL/BMI; ikatan dinas 5 th; SKB Psikotes & TKK (gugur) |
| 12 | **Kementerian Pertanian** | PENGOLAH DATA DAN INFORMASI | **9** | 7 | 2 | 0 | 4 | 5–9 prodi *(15 gabungan)* | Rp 2,49 jt – 6,00 jt | 18–35 th | IPK ≥ 3,00; tanpa TOEFL/BMI; jalur Disabilitas wajib Surat Dokter RS Pemerintah/Puskesmas & link video 3–5 menit |
| 13 | **Kemendukbangga / BKKBN** | Pranata Komputer Terampil | **6** | 6 | 0 | 0 | 6 | 8 prodi | Rp 2,49 jt – 7,55 jt | 18–35 th | TOEFL (ITP/prediction) ≥ 450 atau IELTS ≥ 5.0 (kecuali Papua) |
| 14 | **Kementerian Pertanian** | Pranata Komputer Terampil | **6** | 6 | 0 | 0 | 5 | 3–5 prodi *(6 gabungan)* | Rp 2,49 jt – 6,00 jt | 18–35 th | IPK ≥ 3,00; standar SSCASN *(tanpa TOEFL/BMI)* |
| 15 | **Kemendikdasmen** *(Live SSCASN)* | Pranata Komputer Terampil | **3** | 3 | 0 | 0 | 2 | **3 prodi** *(5 gabungan)* | Rp 5,06 jt – 6,82 jt | 18–35 th | IPK ≥ 3,00; SKB murni CAT; standar SSCASN *(tanpa TOEFL/BMI)* |
| 16 | **Kementerian Pertanian** | Arsiparis Terampil | **3** | 3 | 0 | 0 | 1 | 6 prodi | Rp 2,49 jt – 6,00 jt | 18–35 th | IPK ≥ 3,00; standar SSCASN *(tanpa TOEFL/BMI)* |
| 17 | **Kementerian Kelautan dan Perikanan** | Pranata Sumber Daya Manusia Aparatur Terampil | **2** | 2 | 0 | 0 | 2 | 15 prodi | Rp 6,40 jt – 6,90 jt | 18–35 th | Standar SSCASN *(tanpa TOEFL/BMI)* |
| 18 | **Kemendikdasmen** *(Live SSCASN)* | Arsiparis Terampil | **2** | 2 | 0 | 0 | 2 | 4–8 prodi *(11 gabungan)* | Rp 5,06 jt – 6,82 jt | 18–35 th | IPK ≥ 3,00; SKB murni CAT; standar SSCASN *(tanpa TOEFL/BMI)* |
| 19 | **Kementerian Pertanian** | Pranata Hubungan Masyarakat Terampil | **2** | 2 | 0 | 0 | 2 | 4–7 prodi *(9 gabungan)* | Rp 2,49 jt – 6,00 jt | 18–35 th | IPK ≥ 3,00; standar SSCASN *(tanpa TOEFL/BMI)* |
| 20 | **Kementerian Koperasi** | PENGOLAH DATA DAN INFORMASI | **1** | 1 | 0 | 0 | 1 | 4 prodi | Rp 4,98 jt – 6,18 jt | 18–35 th | Standar SSCASN *(tanpa TOEFL/BMI)* |
| 21 | **Kemendikdasmen** *(Live SSCASN)* | Pranata Hubungan Masyarakat Terampil | **1** | 1 | 0 | 0 | 1 | 7 prodi | Rp 5,06 jt – 6,82 jt | 18–35 th | IPK ≥ 3,00; SKB murni CAT; standar SSCASN *(tanpa TOEFL/BMI)* |
| 22 | **Kementerian Pertanian** | Penata Laksana Barang Terampil | **1** | 1 | 0 | 0 | 1 | **2 prodi** | Rp 2,79 jt – 6,70 jt | 18–35 th | IPK ≥ 3,00; standar SSCASN *(tanpa TOEFL/BMI)* |
| 23 | **Kementerian Pertanian** | Pranata Sumber Daya Manusia Aparatur Terampil | **1** | 1 | 0 | 0 | 1 | 4 prodi | Rp 2,49 jt – 6,00 jt | 18–35 th | IPK ≥ 3,00; standar SSCASN *(tanpa TOEFL/BMI)* |

### 1.2 Rincian Detail Lengkap per Instansi, Jabatan, Syarat & Seluruh Lokasi Penempatan

#### 1.2.1. Kejaksaan Republik Indonesia — Pranata Komputer Terampil (520 Kuota)

- **Rentang Penghasilan (SSCASN):** Rp 7.078.720 s.d. Rp 7.644.006
- **Batas Usia:** 18 – 35 tahun
- **Uraian Tugas (*Jobdesc*):** Melaksanakan kegiatan pengelolaan, pengoperasian, pemeliharaan, dan dukungan teknis sistem teknologi informasi, perangkat komputer, jaringan, serta pengolahan data.
- **Seluruh Prodi Pesaing (4 prodi):** `D-III SISTEM INFORMASI`, `D-III TEKNIK INFORMATIKA`, `D-III TEKNIK KOMPUTER`, `D-III TEKNOLOGI INFORMASI`
- **Persyaratan Unggah Dokumen (SSCASN):**
  1. Sertifikat asli TOEFL iBT, TOEFL PBT (Prediction), TOEFL CBT, IELTS, atau TOEIC yang masih berlaku, diterbitkan oleh lembaga resmi, dan ditandatangani oleh pejabat yang berwenang.
  2. Surat Keterangan Dokter yang memuat hasil pengukuran tinggi badan, berat badan, dan perhitungan Body Mass Index (BMI), yang ditandatangani oleh dokter yang berstatus Pegawai Negeri Sipil (PNS) dengan mencantumkan Nomor Induk Pegawai (NIP).
  3. Transkrip nilai asli (bukan hasil legalisir) yang memuat informasi Indeks Prestasi Kumulatif (IPK) atau nilai bagi lulusan SMA/sederajat. Bagi pelamar lulusan perguruan tinggi dalam negeri, wajib melampirkan sertifikat atau tangkapan layar (screen capture) akreditasi perguruan tinggi dan/atau program studi pada saat tanggal kelulusan dari BAN-PT/PDDikti//LAM. Bagi pelamar lulusan perguruan tinggi luar negeri, wajib melampirkan surat penyetaraan ijazah dan konversi nilai IPK yang diterbitkan oleh kementerian yang membidangi pendidikan tinggi. Seluruh dokumen digabung dalam 1 (satu) dokumen (Scan berwarna).
  4. Scan berwarna Surat Lamaran dan Pernyataan yang dihasilkan dan diunduh dari laman SSCASN ditandatangani oleh pelamar menggunakan tanda tangan basah atau tanda tangan elektronik, serta dibubuhi meterai tempel atau meterai elektronik (e-meterai) Rp. 10.000,-;
  5. Akta Kelahiran atau Surat Keterangan Lahir.
  6. Surat keterangan dari Kepala Desa/Kepala Suku yang menyatakan bahwa Pelamar asli Papua.
- **Tambahan Syarat Resmi dari PDF Pengumuman Kejaksaan RI (`PENG-1/2026`):**
  - IPK minimal **3,00** (Umum) / **2,75** (Putra/Putri Papua) dari PT/Prodi terakreditasi saat kelulusan.
  - Sertifikat **TOEFL ≥ 400** (atau IELTS/TOEIC setara) yang masih berlaku.
  - Tinggi badan minimal **160 cm (Pria) / 155 cm (Wanita)** dengan **BMI 18,5 – 28,0** dibuktikan surat dokter PNS/Fasyankes Pemerintah.
  - Belum pernah menikah (atau sesuai ketentuan jabatan di PDF), tidak bertato/bertindik (pria), tidak buta warna.

**Daftar Lengkap Unit / Lokasi Penempatan (3 baris):**

| No | Unit Kerja / Lokasi Penempatan | Jenis Formasi | Kuota | Rentang Gaji |
|---:|---|---|---:|---|
| 1 | Kejaksaan Agung Jakarta | UMUM | **470** | Rp 7.078.720 – Rp 7.644.006 |
| 2 | Kejaksaan Agung Jakarta | PENYANDANG DISABILITAS | **34** | Rp 7.078.720 – Rp 7.644.006 |
| 3 | Kejaksaan Agung Jakarta | PUTRA/PUTRI PAPUA | **16** | Rp 7.078.720 – Rp 7.644.006 |

#### 1.2.2. Kementerian Kependudukan Dan Pembangunan Keluarga/Badan Kependudukan Dan Keluarga Berencana Nasional — Petugas Lapangan Keluarga Berencana Terampil (500 Kuota)

- **Rentang Penghasilan (SSCASN):** Rp 2.485.900 s.d. Rp 7.553.926
- **Batas Usia:** 18 – 35 tahun
- **Uraian Tugas (*Jobdesc*):** Melakukan pencatatan dan pelaporan, komunikasi, informasi, dan edukasi serta pelayanan program kependudukan, keluarga berencana, dan pembangunan keluarga.
- **Seluruh Prodi Pesaing (64 prodi):** `D-III ADMINISTRASI BISNIS`, `D-III AGAMA`, `D-III ANTROPOLOGI`, `D-III ANTROPOLOGI SOSIAL`, `D-III BIOLOGI`, `D-III DEMOGRAFI`, `D-III DESAIN`, `D-III DESAIN KOMUNIKASI VISUAL`, `D-III EKONOMI PEMBANGUNAN`, `D-III EKONOMI SUMBER DAYA`, `D-III GEOGRAFI`, `D-III HUKUM`, `D-III ILMU ADMINISTRASI NEGARA`, `D-III ILMU ADMINISTRASI NIAGA`, `D-III ILMU ADMINISTRASI PUBLIK`, `D-III ILMU AKUNTANSI`, `D-III ILMU DESIGN TERAPAN`, `D-III ILMU EKONOMI`, `D-III ILMU EKONOMI MANAJEMEN`, `D-III ILMU GIZI`, `D-III ILMU GIZI MASYARAKAT`, `D-III ILMU KEBIDANAN`, `D-III ILMU KEDOKTERAN`, `D-III ILMU KELUARGA`, `D-III ILMU KEPENDUDUKAN`, `D-III ILMU KEPERAWATAN`, `D-III ILMU KESEHATAN`, `D-III ILMU KESEHATAN LINGKUNGAN`, `D-III ILMU KESEJAHTERAAN SOSIAL`, `D-III ILMU KOMUNIKASI`, `D-III ILMU MANAJEMEN`, `D-III ILMU PEMBANGUNAN`, `D-III ILMU PEMERINTAHAN`, `D-III ILMU PENDIDIKAN ANAK USIA DINI`, `D-III ILMU PENDIDIKAN BIMBINGAN DAN KONSELING`, `D-III ILMU PENDIDIKAN LINGKUNGAN`, `D-III ILMU PENDIDIKAN MASYARAKAT`, `D-III ILMU PENDIDIKAN NON FORMAL`, `D-III ILMU PERENCANAAN WILAYAH`, `D-III ILMU PERENCANAAN WILAYAH DAN PEDESAAN`, `D-III ILMU SAINS POLITIK`, `D-III ILMU SOSIATRI`, `D-III KEBIJAKAN PUBLIK`, `D-III KESEHATAN MASYARAKAT`, `D-III KOMPUTER DAN INFORMATIKA`, `D-III KOMUNIKASI HUMAS`, `D-III KOMUNIKASI MASSA`, `D-III KOMUNIKASI PEMBANGUNAN`, `D-III KOMUNIKASI PENYIARAN ISLAM`, `D-III MANAJEMEN BISNIS`, `D-III MANAJEMEN KOMUNIKASI`, `D-III MANAJEMEN MEDIA DAN KOMUNIKASI`, `D-III MANAJEMEN PEMASARAN`, `D-III MULTIMEDIA`, `D-III PEMBANGUNAN SOSIAL`, `D-III PENDIDIKAN AGAMA`, `D-III PERENCANAAN WILAYAH DAN KOTA`, `D-III PERTANIAN`, `D-III PSIKOLOGI UMUM`, `D-III SOSIOLOGI`, `D-III SOSIOLOGI PEDESAAN`, `D-III STATISTIKA TERAPAN`, `D-III STUDI PEMBANGUNAN`, `D-III TEKNOLOGI INFORMASI`
- **Persyaratan Unggah Dokumen (SSCASN):**
  1. Transkrip nilai asli (bukan hasil legalisir) yang memuat informasi Indeks Prestasi Kumulatif (IPK) atau nilai bagi lulusan SMA/sederajat. Bagi pelamar lulusan perguruan tinggi dalam negeri, wajib melampirkan sertifikat atau tangkapan layar (screen capture) akreditasi perguruan tinggi dan/atau program studi pada saat tanggal kelulusan dari BAN-PT/PDDikti//LAM. Bagi pelamar lulusan perguruan tinggi luar negeri, wajib melampirkan surat penyetaraan ijazah dan konversi nilai IPK yang diterbitkan oleh kementerian yang membidangi pendidikan tinggi. Seluruh dokumen digabung dalam 1 (satu) dokumen (Scan berwarna).
  2. Scan berwarna Surat Lamaran dan Pernyataan yang dihasilkan dan diunduh dari laman SSCASN ditandatangani oleh pelamar menggunakan tanda tangan basah atau tanda tangan elektronik, serta dibubuhi meterai tempel atau meterai elektronik (e-meterai) Rp. 10.000,-;
  3. Sertifikat TOEFL (ITP atau prediction) paling rendah 450 atau skor IELTS paling rendah 5.0 yang diperoleh dalam 2 (dua) tahun terakhir, dikecualikan bagi pelamar kebutuhan khusus putra/putri Papua
  4. Akta Kelahiran atau Surat Keterangan Lahir.
  5. Surat keterangan dari Kepala Desa/Kepala Suku yang menyatakan bahwa Pelamar asli Papua.

**Daftar Lengkap Unit / Lokasi Penempatan (26 baris):**

| No | Unit Kerja / Lokasi Penempatan | Jenis Formasi | Kuota | Rentang Gaji |
|---:|---|---|---:|---|
| 1 | Kementerian Kependudukan dan Pembangunan Keluarga/Badan Kependudukan dan Keluarga Berencana Nasional \| Perwakilan BKKBN Provinsi Aceh | UMUM | **64** | Rp 2.485.900 – Rp 7.553.926 |
| 2 | Kementerian Kependudukan dan Pembangunan Keluarga/Badan Kependudukan dan Keluarga Berencana Nasional \| Perwakilan BKKBN Provinsi Jawa Tengah | UMUM | **58** | Rp 2.485.900 – Rp 7.553.926 |
| 3 | Kementerian Kependudukan dan Pembangunan Keluarga/Badan Kependudukan dan Keluarga Berencana Nasional \| Perwakilan BKKBN Provinsi Jawa Timur | UMUM | **57** | Rp 2.485.900 – Rp 7.553.926 |
| 4 | Kementerian Kependudukan dan Pembangunan Keluarga/Badan Kependudukan dan Keluarga Berencana Nasional \| Perwakilan BKKBN Provinsi Kalimantan Barat | UMUM | **46** | Rp 2.485.900 – Rp 7.553.926 |
| 5 | Kementerian Kependudukan dan Pembangunan Keluarga/Badan Kependudukan dan Keluarga Berencana Nasional \| Perwakilan BKKBN Provinsi Kalimantan Tengah | UMUM | **35** | Rp 2.485.900 – Rp 7.553.926 |
| 6 | Kementerian Kependudukan dan Pembangunan Keluarga/Badan Kependudukan dan Keluarga Berencana Nasional \| Perwakilan BKKBN Provinsi Sulawesi Utara | UMUM | **35** | Rp 2.485.900 – Rp 7.553.926 |
| 7 | Kementerian Kependudukan dan Pembangunan Keluarga/Badan Kependudukan dan Keluarga Berencana Nasional \| Perwakilan BKKBN Provinsi Riau | UMUM | **30** | Rp 2.485.900 – Rp 7.553.926 |
| 8 | Kementerian Kependudukan dan Pembangunan Keluarga/Badan Kependudukan dan Keluarga Berencana Nasional \| Perwakilan BKKBN Provinsi Papua Barat | UMUM | **25** | Rp 2.485.900 – Rp 7.553.926 |
| 9 | Kementerian Kependudukan dan Pembangunan Keluarga/Badan Kependudukan dan Keluarga Berencana Nasional \| Perwakilan BKKBN Provinsi Kalimantan Timur | UMUM | **20** | Rp 2.485.900 – Rp 7.553.926 |
| 10 | Kementerian Kependudukan dan Pembangunan Keluarga/Badan Kependudukan dan Keluarga Berencana Nasional \| Perwakilan BKKBN Provinsi Maluku | UMUM | **18** | Rp 2.485.900 – Rp 7.553.926 |
| 11 | Kementerian Kependudukan dan Pembangunan Keluarga/Badan Kependudukan dan Keluarga Berencana Nasional \| Perwakilan BKKBN Provinsi Nusa Tenggara Timur | UMUM | **17** | Rp 2.485.900 – Rp 7.553.926 |
| 12 | Kementerian Kependudukan dan Pembangunan Keluarga/Badan Kependudukan dan Keluarga Berencana Nasional \| Perwakilan BKKBN Provinsi Papua | UMUM | **15** | Rp 2.485.900 – Rp 7.553.926 |
| 13 | Kementerian Kependudukan dan Pembangunan Keluarga/Badan Kependudukan dan Keluarga Berencana Nasional \| Perwakilan BKKBN Provinsi Sumatera Utara | UMUM | **15** | Rp 2.485.900 – Rp 7.553.926 |
| 14 | Kementerian Kependudukan dan Pembangunan Keluarga/Badan Kependudukan dan Keluarga Berencana Nasional \| Perwakilan BKKBN Provinsi Banten | UMUM | **10** | Rp 2.485.900 – Rp 7.553.926 |
| 15 | Kementerian Kependudukan dan Pembangunan Keluarga/Badan Kependudukan dan Keluarga Berencana Nasional \| Perwakilan BKKBN Provinsi Bengkulu | UMUM | **10** | Rp 2.485.900 – Rp 7.553.926 |
| 16 | Kementerian Kependudukan dan Pembangunan Keluarga/Badan Kependudukan dan Keluarga Berencana Nasional \| Perwakilan BKKBN Provinsi Gorontalo | UMUM | **6** | Rp 2.485.900 – Rp 7.553.926 |
| 17 | Kementerian Kependudukan dan Pembangunan Keluarga/Badan Kependudukan dan Keluarga Berencana Nasional \| Perwakilan BKKBN Provinsi Kalimantan Selatan | UMUM | **6** | Rp 2.485.900 – Rp 7.553.926 |
| 18 | Kementerian Kependudukan dan Pembangunan Keluarga/Badan Kependudukan dan Keluarga Berencana Nasional \| Perwakilan BKKBN Provinsi Kepulauan Riau | UMUM | **6** | Rp 2.485.900 – Rp 7.553.926 |
| 19 | Kementerian Kependudukan dan Pembangunan Keluarga/Badan Kependudukan dan Keluarga Berencana Nasional \| Perwakilan BKKBN Provinsi Lampung | UMUM | **6** | Rp 2.485.900 – Rp 7.553.926 |
| 20 | Kementerian Kependudukan dan Pembangunan Keluarga/Badan Kependudukan dan Keluarga Berencana Nasional \| Perwakilan BKKBN Provinsi Maluku Utara | UMUM | **6** | Rp 2.485.900 – Rp 7.553.926 |
| 21 | Kementerian Kependudukan dan Pembangunan Keluarga/Badan Kependudukan dan Keluarga Berencana Nasional \| Perwakilan BKKBN Provinsi Sulawesi Tengah | UMUM | **6** | Rp 2.485.900 – Rp 7.553.926 |
| 22 | Kementerian Kependudukan dan Pembangunan Keluarga/Badan Kependudukan dan Keluarga Berencana Nasional \| Perwakilan BKKBN Provinsi Jawa Tengah | PENYANDANG DISABILITAS | **2** | Rp 2.485.900 – Rp 7.553.926 |
| 23 | Kementerian Kependudukan dan Pembangunan Keluarga/Badan Kependudukan dan Keluarga Berencana Nasional \| Perwakilan BKKBN Provinsi Jawa Timur | PENYANDANG DISABILITAS | **2** | Rp 2.485.900 – Rp 7.553.926 |
| 24 | Kementerian Kependudukan dan Pembangunan Keluarga/Badan Kependudukan dan Keluarga Berencana Nasional \| Perwakilan BKKBN Provinsi Papua | PUTRA/PUTRI PAPUA | **2** | Rp 2.485.900 – Rp 7.553.926 |
| 25 | Kementerian Kependudukan dan Pembangunan Keluarga/Badan Kependudukan dan Keluarga Berencana Nasional \| Perwakilan BKKBN Provinsi Papua Barat | PUTRA/PUTRI PAPUA | **2** | Rp 2.485.900 – Rp 7.553.926 |
| 26 | Kementerian Kependudukan dan Pembangunan Keluarga/Badan Kependudukan dan Keluarga Berencana Nasional \| Perwakilan BKKBN Provinsi Aceh | PENYANDANG DISABILITAS | **1** | Rp 2.485.900 – Rp 7.553.926 |

#### 1.2.3. Kementerian Kehutanan — Pranata Sumber Daya Manusia Aparatur Terampil (49 Kuota)

- **Rentang Penghasilan (SSCASN):** Rp 2.485.900 s.d. Rp 6.500.000
- **Batas Usia:** 18 – 35 tahun
- **Uraian Tugas (*Jobdesc*):** Melakukan pengelolaan sistem SDM Aparatur melalui kegiatan perumusan, analisis, evaluasi, pengembangan, asistensi, konsultasi dan penyusunan saran kebijakan dalam konteks kebutuhan serta kepentingan terbaik organisasi sesuai dengan peraturan perundang-undangan dan praktik SDM profesional mutakhir untuk menghasilkan pegawai aparatur sipil negara yang profesional, memiliki nilai dasar, etika profesi, bebas dari intervensi politik, bersih dari praktik korupsi, kolusi, dan nepotisme.
- **Seluruh Prodi Pesaing (15 prodi):** `D-III ADMINISTRASI NEGARA`, `D-III ADMINISTRASI PERKANTORAN`, `D-III ADMINISTRASI PUBLIK`, `D-III KESEKRETARIATAN`, `D-III MANAJEMEN`, `D-III MANAJEMEN ADMINISTRASI`, `D-III MANAJEMEN INFORMATIKA`, `D-III MANAJEMEN PERKANTORAN`, `D-III MANAJEMEN PERSONALIA`, `D-III MANAJEMEN SUMBER DAYA MANUSIA`, `D-III SISTEM INFORMASI`, `D-III TEKNIK INFORMATIKA`, `D-III TEKNIK KOMPUTER`, `D-III TEKNOLOGI INFORMASI`, `D-III TEKNOLOGI KOMPUTER`
- **Persyaratan Unggah Dokumen (SSCASN):**
  1. Transkrip nilai asli (bukan hasil legalisir) yang memuat informasi Indeks Prestasi Kumulatif (IPK) atau nilai bagi lulusan SMA/sederajat. Bagi pelamar lulusan perguruan tinggi dalam negeri, wajib melampirkan sertifikat atau tangkapan layar (screen capture) akreditasi perguruan tinggi dan/atau program studi pada saat tanggal kelulusan dari BAN-PT/PDDikti//LAM. Bagi pelamar lulusan perguruan tinggi luar negeri, wajib melampirkan surat penyetaraan ijazah dan konversi nilai IPK yang diterbitkan oleh kementerian yang membidangi pendidikan tinggi. Seluruh dokumen digabung dalam 1 (satu) dokumen (Scan berwarna).
  2. Scan berwarna Surat Lamaran dan Pernyataan yang dihasilkan dan diunduh dari laman SSCASN ditandatangani oleh pelamar menggunakan tanda tangan basah atau tanda tangan elektronik, serta dibubuhi meterai tempel atau meterai elektronik (e-meterai) Rp. 10.000,-;
  3. Akta Kelahiran atau Surat Keterangan Lahir.
  4. Surat keterangan dari Kepala Desa/Kepala Suku yang menyatakan bahwa Pelamar asli Papua.

**Daftar Lengkap Unit / Lokasi Penempatan (37 baris):**

| No | Unit Kerja / Lokasi Penempatan | Jenis Formasi | Kuota | Rentang Gaji |
|---:|---|---|---:|---|
| 1 | Kementerian Kehutanan \| Badan Penyuluhan dan Pengembangan Sumber Daya Manusia \| Balai Penyuluhan dan Pengembangan Sumber Daya Manusia Wilayah II \| Subbagian Tata Usaha | UMUM | **2** | Rp 2.485.900 – Rp 6.500.000 |
| 2 | Kementerian Kehutanan \| Badan Penyuluhan dan Pengembangan Sumber Daya Manusia \| Balai Penyuluhan dan Pengembangan Sumber Daya Manusia Wilayah III \| Subbagian Tata Usaha | UMUM | **2** | Rp 2.485.900 – Rp 6.500.000 |
| 3 | Kementerian Kehutanan \| Direktorat Jenderal Konservasi Sumber Daya Alam dan Ekosistem \| Balai Besar Konservasi Sumber Daya Alam Jawa Timur \| Bagian Tata Usaha | UMUM | **2** | Rp 2.485.900 – Rp 6.500.000 |
| 4 | Kementerian Kehutanan \| Direktorat Jenderal Konservasi Sumber Daya Alam dan Ekosistem \| Balai Taman Nasional Alas Purwo \| Subbagian Tata Usaha | UMUM | **2** | Rp 2.485.900 – Rp 6.500.000 |
| 5 | Kementerian Kehutanan \| Direktorat Jenderal Konservasi Sumber Daya Alam dan Ekosistem \| Balai Taman Nasional Bali Barat \| Subbagian Tata Usaha | UMUM | **2** | Rp 2.485.900 – Rp 6.500.000 |
| 6 | Kementerian Kehutanan \| Direktorat Jenderal Konservasi Sumber Daya Alam dan Ekosistem \| Balai Taman Nasional Bukit Baka Bukit raya \| Subbagian Tata Usaha | UMUM | **2** | Rp 2.485.900 – Rp 6.500.000 |
| 7 | Kementerian Kehutanan \| Direktorat Jenderal Konservasi Sumber Daya Alam dan Ekosistem \| Balai Taman Nasional Manupeu Tanah Daru dan Laiwangi Wanggameti \| Subbagian Tata Usaha | UMUM | **2** | Rp 2.485.900 – Rp 6.500.000 |
| 8 | Kementerian Kehutanan \| Direktorat Jenderal Konservasi Sumber Daya Alam dan Ekosistem \| Balai Taman Nasional Siberut \| Subbagian Tata Usaha | UMUM | **2** | Rp 2.485.900 – Rp 6.500.000 |
| 9 | Kementerian Kehutanan \| Direktorat Jenderal Pengelolaan Daerah Aliran Sungai dan Rehabilitasi Hutan \| Balai Pengelolaan Daerah Aliran Sungai Asahan Barumun \| Subbagian Tata Usaha | UMUM | **2** | Rp 2.485.900 – Rp 6.500.000 |
| 10 | Kementerian Kehutanan \| Direktorat Jenderal Pengelolaan Daerah Aliran Sungai dan Rehabilitasi Hutan \| Balai Pengelolaan Daerah Aliran Sungai Sei Jang Duriangkang \| Subbagian Tata Usaha | UMUM | **2** | Rp 2.485.900 – Rp 6.500.000 |
| 11 | Kementerian Kehutanan \| Direktorat Jenderal Pengelolaan Hutan Lestari \| Balai Pengelolaan Hutan Lestari Wilayah VI \| Subbagian Tata Usaha | UMUM | **2** | Rp 2.485.900 – Rp 6.500.000 |
| 12 | Kementerian Kehutanan \| Direktorat Jenderal Planologi Kehutanan \| Balai Pemantapan Kawasan Hutan Wilayah XII \| Subbagian Tata Usaha | UMUM | **2** | Rp 2.485.900 – Rp 6.500.000 |
| 13 | Kementerian Kehutanan \| Badan Penyuluhan dan Pengembangan Sumber Daya Manusia \| Pusat Perencanaan Pengembangan Sumber Daya Manusia \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.485.900 – Rp 6.500.000 |
| 14 | Kementerian Kehutanan \| Badan Penyuluhan dan Pengembangan Sumber Daya Manusia \| Sekolah Menengah Kejuruan Kehutanan Negeri Kadipaten \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.485.900 – Rp 6.500.000 |
| 15 | Kementerian Kehutanan \| Badan Penyuluhan dan Pengembangan Sumber Daya Manusia \| Sekolah Menengah Kejuruan Kehutanan Negeri Pekanbaru \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.485.900 – Rp 6.500.000 |
| 16 | Kementerian Kehutanan \| Direktorat Jenderal Konservasi Sumber Daya Alam dan Ekosistem \| Balai Taman Nasional Aketajawe Lolobata \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.485.900 – Rp 6.500.000 |
| 17 | Kementerian Kehutanan \| Direktorat Jenderal Konservasi Sumber Daya Alam dan Ekosistem \| Balai Taman Nasional Manusela \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.485.900 – Rp 6.500.000 |
| 18 | Kementerian Kehutanan \| Direktorat Jenderal Konservasi Sumber Daya Alam dan Ekosistem \| Balai Taman Nasional Taka Bone Rate \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.485.900 – Rp 6.500.000 |
| 19 | Kementerian Kehutanan \| Direktorat Jenderal Konservasi Sumber Daya Alam dan Ekosistem \| Balai Taman Nasional Wakatobi \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.485.900 – Rp 6.500.000 |
| 20 | Kementerian Kehutanan \| Direktorat Jenderal Konservasi Sumber Daya Alam dan Ekosistem \| Sekretariat Direktorat Jenderal Konservasi Sumber Daya Alam dan Ekosistem \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.485.900 – Rp 6.500.000 |
| 21 | Kementerian Kehutanan \| Direktorat Jenderal Penegakan Hukum Kehutanan \| Direktorat Penindakan Pidana Kehutanan \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.485.900 – Rp 6.500.000 |
| 22 | Kementerian Kehutanan \| Direktorat Jenderal Pengelolaan Daerah Aliran Sungai dan Rehabilitasi Hutan \| Balai Pengelolaan Daerah Aliran Sungai Jeneberang Saddang \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.485.900 – Rp 6.500.000 |
| 23 | Kementerian Kehutanan \| Direktorat Jenderal Pengelolaan Daerah Aliran Sungai dan Rehabilitasi Hutan \| Direktorat Perencanaan dan Evaluasi Pengelolaan Daerah Aliran Sungai \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.485.900 – Rp 6.500.000 |
| 24 | Kementerian Kehutanan \| Direktorat Jenderal Pengelolaan Daerah Aliran Sungai dan Rehabilitasi Hutan \| Direktorat Rehabilitasi Mangrove \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.485.900 – Rp 6.500.000 |
| 25 | Kementerian Kehutanan \| Inspektorat Jenderal \| Inspektorat Investigasi \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.485.900 – Rp 6.500.000 |
| 26 | Kementerian Kehutanan \| Sekretariat Jenderal \| Biro Perencanaan \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.485.900 – Rp 6.500.000 |
| 27 | Kementerian Kehutanan \| Sekretariat Jenderal \| Biro Sumber Daya Manusia dan Organisasi \| Bagian Pengelolaan Jabatan Fungsional, Organisasi, dan Tata Laksana | UMUM | **1** | Rp 2.485.900 – Rp 6.500.000 |
| 28 | Kementerian Kehutanan \| Badan Penyuluhan dan Pengembangan Sumber Daya Manusia \| Pusat Perencanaan Pengembangan Sumber Daya Manusia \| Subbagian Tata Usaha | PENYANDANG DISABILITAS | **1** | Rp 2.485.900 – Rp 6.500.000 |
| 29 | Kementerian Kehutanan \| Direktorat Jenderal Konservasi Sumber Daya Alam dan Ekosistem \| Balai Taman Nasional Aketajawe Lolobata \| Subbagian Tata Usaha | PUTRA/PUTRI PAPUA | **1** | Rp 2.485.900 – Rp 6.500.000 |
| 30 | Kementerian Kehutanan \| Direktorat Jenderal Konservasi Sumber Daya Alam dan Ekosistem \| Balai Taman Nasional Manusela \| Subbagian Tata Usaha | PUTRA/PUTRI PAPUA | **1** | Rp 2.485.900 – Rp 6.500.000 |
| 31 | Kementerian Kehutanan \| Direktorat Jenderal Konservasi Sumber Daya Alam dan Ekosistem \| Balai Taman Nasional Taka Bone Rate \| Subbagian Tata Usaha | PUTRA/PUTRI PAPUA | **1** | Rp 2.485.900 – Rp 6.500.000 |
| 32 | Kementerian Kehutanan \| Direktorat Jenderal Konservasi Sumber Daya Alam dan Ekosistem \| Balai Taman Nasional Wakatobi \| Subbagian Tata Usaha | PUTRA/PUTRI PAPUA | **1** | Rp 2.485.900 – Rp 6.500.000 |
| 33 | Kementerian Kehutanan \| Direktorat Jenderal Penegakan Hukum Kehutanan \| Direktorat Penindakan Pidana Kehutanan \| Subbagian Tata Usaha | PENYANDANG DISABILITAS | **1** | Rp 2.485.900 – Rp 6.500.000 |
| 34 | Kementerian Kehutanan \| Direktorat Jenderal Pengelolaan Daerah Aliran Sungai dan Rehabilitasi Hutan \| Balai Pengelolaan Daerah Aliran Sungai Jeneberang Saddang \| Subbagian Tata Usaha | PUTRA/PUTRI PAPUA | **1** | Rp 2.485.900 – Rp 6.500.000 |
| 35 | Kementerian Kehutanan \| Direktorat Jenderal Pengelolaan Daerah Aliran Sungai dan Rehabilitasi Hutan \| Direktorat Perencanaan dan Evaluasi Pengelolaan Daerah Aliran Sungai \| Subbagian Tata Usaha | PENYANDANG DISABILITAS | **1** | Rp 2.485.900 – Rp 6.500.000 |
| 36 | Kementerian Kehutanan \| Direktorat Jenderal Pengelolaan Daerah Aliran Sungai dan Rehabilitasi Hutan \| Direktorat Rehabilitasi Mangrove \| Subbagian Tata Usaha | PENYANDANG DISABILITAS | **1** | Rp 2.485.900 – Rp 6.500.000 |
| 37 | Kementerian Kehutanan \| Inspektorat Jenderal \| Inspektorat Investigasi \| Subbagian Tata Usaha | PENYANDANG DISABILITAS | **1** | Rp 2.485.900 – Rp 6.500.000 |

#### 1.2.4. Kementerian Koperasi — Arsiparis Terampil (48 Kuota)

- **Rentang Penghasilan (SSCASN):** Rp 4.977.040 s.d. Rp 6.346.300
- **Batas Usia:** 18 – 35 tahun
- **Uraian Tugas (*Jobdesc*):** Melaksanakan kegiatan pengelolaan arsip dinamis, pengelolaan arsip statis, pembinaan kearsipan dan pengolahan dan penyajian arsip menjadi informasi
- **Seluruh Prodi Pesaing (7 prodi):** `D-III ADMINISTRASI NEGARA`, `D-III ADMINISTRASI PUBLIK`, `D-III BAHASA INGGRIS`, `D-III PERPUSTAKAAN`, `D-III SEKRETARIS`, `D-III TEKNOLOGI INFORMASI`, `D-III TEKNOLOGI KOMPUTER`
- **Persyaratan Unggah Dokumen (SSCASN):**
  1. Transkrip nilai asli (bukan hasil legalisir) yang memuat informasi Indeks Prestasi Kumulatif (IPK) atau nilai bagi lulusan SMA/sederajat. Bagi pelamar lulusan perguruan tinggi dalam negeri, wajib melampirkan sertifikat atau tangkapan layar (screen capture) akreditasi perguruan tinggi dan/atau program studi pada saat tanggal kelulusan dari BAN-PT/PDDikti//LAM. Bagi pelamar lulusan perguruan tinggi luar negeri, wajib melampirkan surat penyetaraan ijazah dan konversi nilai IPK yang diterbitkan oleh kementerian yang membidangi pendidikan tinggi. Seluruh dokumen digabung dalam 1 (satu) dokumen (Scan berwarna).
  2. Scan berwarna Surat Lamaran dan Pernyataan yang dihasilkan dan diunduh dari laman SSCASN ditandatangani oleh pelamar menggunakan tanda tangan basah atau tanda tangan elektronik, serta dibubuhi meterai tempel atau meterai elektronik (e-meterai) Rp. 10.000,-;

**Daftar Lengkap Unit / Lokasi Penempatan (32 baris):**

| No | Unit Kerja / Lokasi Penempatan | Jenis Formasi | Kuota | Rentang Gaji |
|---:|---|---|---:|---|
| 1 | Kementerian Koperasi \| Deputi Bidang Kelembagaan dan Digitalisasi Koperasi \| Asisten Deputi Digitalisasi | UMUM | **2** | Rp 4.977.040 – Rp 6.346.300 |
| 2 | Kementerian Koperasi \| Deputi Bidang Kelembagaan dan Digitalisasi Koperasi \| Asisten Deputi Restrukturisasi dan Revitalisasi | UMUM | **2** | Rp 4.977.040 – Rp 6.346.300 |
| 3 | Kementerian Koperasi \| Deputi Bidang Kelembagaan dan Digitalisasi Koperasi \| Asisten Deputi Tata Kelola dan Manajemen Risiko | UMUM | **2** | Rp 4.977.040 – Rp 6.346.300 |
| 4 | Kementerian Koperasi \| Deputi Bidang Pengembangan Talenta dan Daya Saing Koperasi \| Asisten Deputi Literasi dan Penyuluhan | UMUM | **2** | Rp 4.977.040 – Rp 6.346.300 |
| 5 | Kementerian Koperasi \| Deputi Bidang Pengembangan Talenta dan Daya Saing Koperasi \| Asisten Deputi Pemasaran | UMUM | **2** | Rp 4.977.040 – Rp 6.346.300 |
| 6 | Kementerian Koperasi \| Deputi Bidang Pengembangan Talenta dan Daya Saing Koperasi \| Asisten Deputi Pembiayaan | UMUM | **2** | Rp 4.977.040 – Rp 6.346.300 |
| 7 | Kementerian Koperasi \| Deputi Bidang Pengembangan Talenta dan Daya Saing Koperasi \| Asisten Deputi Peningkatan Kapasitas Sumber Daya Manusia dan Talenta | UMUM | **2** | Rp 4.977.040 – Rp 6.346.300 |
| 8 | Kementerian Koperasi \| Deputi Bidang Pengembangan Talenta dan Daya Saing Koperasi \| Asisten Deputi Rantai Pasok | UMUM | **2** | Rp 4.977.040 – Rp 6.346.300 |
| 9 | Kementerian Koperasi \| Deputi Bidang Pengembangan Usaha Koperasi \| Asisten Deputi Akselerasi Jaringan Usaha | UMUM | **2** | Rp 4.977.040 – Rp 6.346.300 |
| 10 | Kementerian Koperasi \| Deputi Bidang Pengembangan Usaha Koperasi \| Asisten Deputi Kemitraan | UMUM | **2** | Rp 4.977.040 – Rp 6.346.300 |
| 11 | Kementerian Koperasi \| Deputi Bidang Pengembangan Usaha Koperasi \| Asisten Deputi Pemetaan Potensi Usaha | UMUM | **2** | Rp 4.977.040 – Rp 6.346.300 |
| 12 | Kementerian Koperasi \| Deputi Bidang Pengembangan Usaha Koperasi \| Asisten Deputi Pengembangan Produksi | UMUM | **2** | Rp 4.977.040 – Rp 6.346.300 |
| 13 | Kementerian Koperasi \| Sekretariat Kementerian \| Biro Hukum dan Kerja Sama | UMUM | **2** | Rp 4.977.040 – Rp 6.346.300 |
| 14 | Kementerian Koperasi \| Sekretariat Kementerian \| Biro Manajemen Kinerja dan Dukungan Strategis Pimpinan | UMUM | **2** | Rp 4.977.040 – Rp 6.346.300 |
| 15 | Kementerian Koperasi \| Sekretariat Kementerian \| Biro Sumber Daya Manusia dan Organisasi; | UMUM | **2** | Rp 4.977.040 – Rp 6.346.300 |
| 16 | Kementerian Koperasi \| Sekretariat Kementerian \| Biro Umum dan Keuangan | UMUM | **2** | Rp 4.977.040 – Rp 6.346.300 |
| 17 | Kementerian Koperasi \| Deputi Bidang Kelembagaan dan Digitalisasi Koperasi \| Asisten Deputi Organisasi dan Badan Hukum | UMUM | **1** | Rp 4.977.040 – Rp 6.346.300 |
| 18 | Kementerian Koperasi \| Deputi Bidang Kelembagaan dan Digitalisasi Koperasi \| Asisten Deputi Pengelolaan Data | UMUM | **1** | Rp 4.977.040 – Rp 6.346.300 |
| 19 | Kementerian Koperasi \| Deputi Bidang Kelembagaan dan Digitalisasi Koperasi \| Sekretariat Deputi Bidang Kelembagaan dan Digitalisasi Koperasi | UMUM | **1** | Rp 4.977.040 – Rp 6.346.300 |
| 20 | Kementerian Koperasi \| Deputi Bidang Pengawasan Koperasi \| Asisten Deputi Kepatuhan Prinsip dan Penilaian Kesehatan | UMUM | **1** | Rp 4.977.040 – Rp 6.346.300 |
| 21 | Kementerian Koperasi \| Deputi Bidang Pengawasan Koperasi \| Asisten Deputi Pelindungan Anggota | UMUM | **1** | Rp 4.977.040 – Rp 6.346.300 |
| 22 | Kementerian Koperasi \| Deputi Bidang Pengawasan Koperasi \| Asisten Deputi Pemeriksaan | UMUM | **1** | Rp 4.977.040 – Rp 6.346.300 |
| 23 | Kementerian Koperasi \| Deputi Bidang Pengawasan Koperasi \| Asisten Deputi Pengawasan Penataan Usaha | UMUM | **1** | Rp 4.977.040 – Rp 6.346.300 |
| 24 | Kementerian Koperasi \| Deputi Bidang Pengawasan Koperasi \| Sekretariat Deputi Bidang Pengawasan Koperasi | UMUM | **1** | Rp 4.977.040 – Rp 6.346.300 |
| 25 | Kementerian Koperasi \| Deputi Bidang Pengembangan Talenta dan Daya Saing Koperasi \| Sekretariat Deputi Bidang Pengembangan Talenta dan Daya Saing Koperasi | UMUM | **1** | Rp 4.977.040 – Rp 6.346.300 |
| 26 | Kementerian Koperasi \| Deputi Bidang Pengembangan Usaha Koperasi \| Sekretariat Deputi Bidang Pengembangan Usaha Koperasi | UMUM | **1** | Rp 4.977.040 – Rp 6.346.300 |
| 27 | Kementerian Koperasi \| Inspektorat | UMUM | **1** | Rp 4.977.040 – Rp 6.346.300 |
| 28 | Kementerian Koperasi \| Sekretariat Kementerian \| Biro Hubungan Masyarakat, Tata Usaha, dan Teknologi Informasi | UMUM | **1** | Rp 4.977.040 – Rp 6.346.300 |
| 29 | Kementerian Koperasi \| Deputi Bidang Kelembagaan dan Digitalisasi Koperasi \| Asisten Deputi Organisasi dan Badan Hukum | PENYANDANG DISABILITAS | **1** | Rp 4.977.040 – Rp 6.346.300 |
| 30 | Kementerian Koperasi \| Deputi Bidang Kelembagaan dan Digitalisasi Koperasi \| Sekretariat Deputi Bidang Kelembagaan dan Digitalisasi Koperasi | PENYANDANG DISABILITAS | **1** | Rp 4.977.040 – Rp 6.346.300 |
| 31 | Kementerian Koperasi \| Deputi Bidang Pengembangan Talenta dan Daya Saing Koperasi \| Sekretariat Deputi Bidang Pengembangan Talenta dan Daya Saing Koperasi | PENYANDANG DISABILITAS | **1** | Rp 4.977.040 – Rp 6.346.300 |
| 32 | Kementerian Koperasi \| Sekretariat Kementerian \| Biro Hubungan Masyarakat, Tata Usaha, dan Teknologi Informasi | PENYANDANG DISABILITAS | **1** | Rp 4.977.040 – Rp 6.346.300 |

#### 1.2.5. Kementerian Kehutanan — Arsiparis Terampil (41 Kuota)

- **Rentang Penghasilan (SSCASN):** Rp 2.485.900 s.d. Rp 6.500.000
- **Batas Usia:** 18 – 35 tahun
- **Uraian Tugas (*Jobdesc*):** Melaksanakan kegiatan pengelolaan arsip dan pembinaan kearsipan sesuai dengan peraturan ketatalaksanaan kearsipan dan prosedur pengelolaan kearsipan untuk tertib administrasi kearsipan di lingkungan kerja.
- **Seluruh Prodi Pesaing (77 prodi):** `D-III ADMINISTRASI BISNIS`, `D-III ADMINISTRASI LAYANAN KESEHATAN`, `D-III ADMINISTRASI NEGARA`, `D-III ADMINISTRASI NIAGA`, `D-III ADMINISTRASI PERKANTORAN`, `D-III ADMINISTRASI PERKANTORAN KEIMIGRASIAN`, `D-III ADMINISTRASI PERPAJAKAN`, `D-III ADMINISTRASI PUBLIK`, `D-III ADMINISTRASI RUMAH SAKIT`, `D-III AGRIBISNIS`, `D-III AKUNTANSI`, `D-III ANALISIS KIMIA`, `D-III ASURANSI JIWA`, `D-III ASURANSI KERUGIAN`, `D-III ASURANSI KESEHATAN`, `D-III BAHASA ARAB`, `D-III BAHASA BALI`, `D-III BAHASA BELANDA`, `D-III BAHASA INDONESIA`, `D-III BAHASA INGGRIS`, `D-III BAHASA JAWA`, `D-III BAHASA JEPANG`, `D-III BAHASA JERMAN`, `D-III BAHASA KOREA`, `D-III BAHASA MANDARIN`, `D-III BAHASA PERANCIS`, `D-III BUDI DAYA TANAMAN HORTIKULTURA`, `D-III DESAIN GRAFIS`, `D-III DESAIN KOMUNIKASI VISUAL`, `D-III DESAIN PRODUK`, `D-III ENTOMOLOGI PERMUKIMAN`, `D-III FARMASI`, `D-III FOTOGRAFI`, `D-III GAMBAR ARSITEKTUR`, `D-III GIZI`, `D-III HUBUNGAN MASYARAKAT`, `D-III ILMU INFORMASI PERPUSTAKAAN DAN KEARSIPAN`, `D-III JURNALISTIK`, `D-III KEARSIPAN`, `D-III KESEKRETARIATAN`, `D-III KOPERASI`, `D-III MANAJEMEN`, `D-III MANAJEMEN ASET`, `D-III MANAJEMEN INDUSTRI`, `D-III MANAJEMEN KEUANGAN`, `D-III MANAJEMEN LOGISTIK`, `D-III MANAJEMEN PAJAK`, `D-III MANAJEMEN PEMASARAN`, `D-III MANAJEMEN SUMBER DAYA MANUSIA`, `D-III MULTIMEDIA`, `D-III MUSIK`, `D-III PEMBANGUNAN SOSIAL`, `D-III PENERBITAN`, `D-III PENGOLAHAN LIMBAH INDUSTRI KIMIA`, `D-III PENJAMINAN MUTU INDUSTRI PANGAN`, `D-III PENYIARAN`, `D-III PENYULUHAN KEHUTANAN`, `D-III PENYULUHAN PERKEBUNAN`, `D-III PENYULUHAN PERTANIAN`, `D-III PERBANKAN DAN KEUANGAN`, `D-III PERIKLANAN`, `D-III PERPUSTAKAAN`, `D-III PRODUKSI FILM DAN TELEVISI`, `D-III REKAM MEDIS DAN INFORMASI KESEHATAN`, `D-III REKAYASA PERANGKAT LUNAK APLIKASI`, `D-III SEKRETARIS`, `D-III SISTEM INFORMASI`, `D-III SISTEM INFORMASI AKUNTANSI`, `D-III SISTEM INFORMASI GEOGRAFIS`, `D-III SOSIOLOGI PEDESAAN`, `D-III STATISTIKA BISNIS`, `D-III STATISTIKA TERAPAN`, `D-III TEKNISI PERPUSTAKAAN`, `D-III TEKNOLOGI CETAK`, `D-III TEKNOLOGI INFORMASI`, `D-III TEKNOLOGI KOMPUTER`, `D-III TEKNOLOGI KOMPUTER GRAFIS`
- **Persyaratan Unggah Dokumen (SSCASN):**
  1. Transkrip nilai asli (bukan hasil legalisir) yang memuat informasi Indeks Prestasi Kumulatif (IPK) atau nilai bagi lulusan SMA/sederajat. Bagi pelamar lulusan perguruan tinggi dalam negeri, wajib melampirkan sertifikat atau tangkapan layar (screen capture) akreditasi perguruan tinggi dan/atau program studi pada saat tanggal kelulusan dari BAN-PT/PDDikti//LAM. Bagi pelamar lulusan perguruan tinggi luar negeri, wajib melampirkan surat penyetaraan ijazah dan konversi nilai IPK yang diterbitkan oleh kementerian yang membidangi pendidikan tinggi. Seluruh dokumen digabung dalam 1 (satu) dokumen (Scan berwarna).
  2. Scan berwarna Surat Lamaran dan Pernyataan yang dihasilkan dan diunduh dari laman SSCASN ditandatangani oleh pelamar menggunakan tanda tangan basah atau tanda tangan elektronik, serta dibubuhi meterai tempel atau meterai elektronik (e-meterai) Rp. 10.000,-;

**Daftar Lengkap Unit / Lokasi Penempatan (38 baris):**

| No | Unit Kerja / Lokasi Penempatan | Jenis Formasi | Kuota | Rentang Gaji |
|---:|---|---|---:|---|
| 1 | Kementerian Kehutanan \| Direktorat Jenderal Konservasi Sumber Daya Alam dan Ekosistem \| Balai Besar Taman Nasional Bukit Barisan Selatan \| Bagian Tata Usaha | UMUM | **2** | Rp 2.485.900 – Rp 6.500.000 |
| 2 | Kementerian Kehutanan \| Direktorat Jenderal Konservasi Sumber Daya Alam dan Ekosistem \| Balai Taman Nasional Karimunjawa \| Subbagian Tata Usaha | UMUM | **2** | Rp 2.485.900 – Rp 6.500.000 |
| 3 | Kementerian Kehutanan \| Direktorat Jenderal Planologi Kehutanan \| Balai Pemantapan Kawasan Hutan Wilayah XX \| Subbagian Tata Usaha | UMUM | **2** | Rp 2.485.900 – Rp 6.500.000 |
| 4 | Kementerian Kehutanan \| Badan Penyuluhan dan Pengembangan Sumber Daya Manusia \| Pusat Pendidikan dan Pelatihan Sumber Daya Manusia \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.485.900 – Rp 6.500.000 |
| 5 | Kementerian Kehutanan \| Direktorat Jenderal Konservasi Sumber Daya Alam dan Ekosistem \| Balai Besar Konservasi Sumber Daya Alam Nusa Tenggara Timur \| Bagian Tata Usaha | UMUM | **1** | Rp 2.485.900 – Rp 6.500.000 |
| 6 | Kementerian Kehutanan \| Direktorat Jenderal Konservasi Sumber Daya Alam dan Ekosistem \| Balai Besar Taman Nasional Gunung Leuser \| Bagian Tata Usaha | UMUM | **1** | Rp 2.485.900 – Rp 6.500.000 |
| 7 | Kementerian Kehutanan \| Direktorat Jenderal Konservasi Sumber Daya Alam dan Ekosistem \| Balai Konservasi Sumber Daya Alam Bengkulu \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.485.900 – Rp 6.500.000 |
| 8 | Kementerian Kehutanan \| Direktorat Jenderal Konservasi Sumber Daya Alam dan Ekosistem \| Balai Konservasi Sumber Daya Alam Jakarta \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.485.900 – Rp 6.500.000 |
| 9 | Kementerian Kehutanan \| Direktorat Jenderal Konservasi Sumber Daya Alam dan Ekosistem \| Balai Konservasi Sumber Daya Alam Jawa Tengah \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.485.900 – Rp 6.500.000 |
| 10 | Kementerian Kehutanan \| Direktorat Jenderal Konservasi Sumber Daya Alam dan Ekosistem \| Balai Konservasi Sumber Daya Alam Kalimantan Barat \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.485.900 – Rp 6.500.000 |
| 11 | Kementerian Kehutanan \| Direktorat Jenderal Konservasi Sumber Daya Alam dan Ekosistem \| Balai Konservasi Sumber Daya Alam Maluku \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.485.900 – Rp 6.500.000 |
| 12 | Kementerian Kehutanan \| Direktorat Jenderal Konservasi Sumber Daya Alam dan Ekosistem \| Balai Konservasi Sumber Daya Alam Nusa Tenggara Barat \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.485.900 – Rp 6.500.000 |
| 13 | Kementerian Kehutanan \| Direktorat Jenderal Konservasi Sumber Daya Alam dan Ekosistem \| Balai Konservasi Sumber Daya Alam Sulawesi Tenggara \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.485.900 – Rp 6.500.000 |
| 14 | Kementerian Kehutanan \| Direktorat Jenderal Konservasi Sumber Daya Alam dan Ekosistem \| Balai Konservasi Sumber Daya Alam Sumatera Barat \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.485.900 – Rp 6.500.000 |
| 15 | Kementerian Kehutanan \| Direktorat Jenderal Konservasi Sumber Daya Alam dan Ekosistem \| Balai Taman Nasional Gunung Merapi \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.485.900 – Rp 6.500.000 |
| 16 | Kementerian Kehutanan \| Direktorat Jenderal Konservasi Sumber Daya Alam dan Ekosistem \| Balai Taman Nasional Gunung Palung \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.485.900 – Rp 6.500.000 |
| 17 | Kementerian Kehutanan \| Direktorat Jenderal Konservasi Sumber Daya Alam dan Ekosistem \| Balai Taman Nasional Sebangau \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.485.900 – Rp 6.500.000 |
| 18 | Kementerian Kehutanan \| Direktorat Jenderal Konservasi Sumber Daya Alam dan Ekosistem \| Balai Taman Nasional Tesso Nilo \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.485.900 – Rp 6.500.000 |
| 19 | Kementerian Kehutanan \| Direktorat Jenderal Konservasi Sumber Daya Alam dan Ekosistem \| Direktorat Konservasi Spesies dan Genetik \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.485.900 – Rp 6.500.000 |
| 20 | Kementerian Kehutanan \| Direktorat Jenderal Konservasi Sumber Daya Alam dan Ekosistem \| Direktorat Pemanfaatan Jasa Lingkungan \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.485.900 – Rp 6.500.000 |
| 21 | Kementerian Kehutanan \| Direktorat Jenderal Konservasi Sumber Daya Alam dan Ekosistem \| Direktorat Pemulihan Ekosistem dan Bina Areal Preservasi \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.485.900 – Rp 6.500.000 |
| 22 | Kementerian Kehutanan \| Direktorat Jenderal Konservasi Sumber Daya Alam dan Ekosistem \| Sekretariat Direktorat Jenderal Konservasi Sumber Daya Alam dan Ekosistem \| Bagian Keuangan, Sumber Daya Manusia, Organisasi, dan Tata Laksana | UMUM | **1** | Rp 2.485.900 – Rp 6.500.000 |
| 23 | Kementerian Kehutanan \| Direktorat Jenderal Penegakan Hukum Kehutanan \| Balai Penegakan Hukum Kehutanan Wilayah Sumatera \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.485.900 – Rp 6.500.000 |
| 24 | Kementerian Kehutanan \| Direktorat Jenderal Penegakan Hukum Kehutanan \| Direktorat Pendayagunaan Sumber Daya dan Pengamanan Hutan \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.485.900 – Rp 6.500.000 |
| 25 | Kementerian Kehutanan \| Direktorat Jenderal Penegakan Hukum Kehutanan \| Direktorat Pengawasan, Pengenaan Sanksi Administratif dan Keperdataan Kehutanan \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.485.900 – Rp 6.500.000 |
| 26 | Kementerian Kehutanan \| Direktorat Jenderal Penegakan Hukum Kehutanan \| Sekretariat Direktorat Jenderal Penegakan Hukum Kehutanan \| Bagian Program, Evaluasi, Hukum, dan Kerja Sama Teknik | UMUM | **1** | Rp 2.485.900 – Rp 6.500.000 |
| 27 | Kementerian Kehutanan \| Direktorat Jenderal Pengelolaan Daerah Aliran Sungai dan Rehabilitasi Hutan \| Balai Pengelolaan Daerah Aliran Sungai Indragiri Rokan \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.485.900 – Rp 6.500.000 |
| 28 | Kementerian Kehutanan \| Direktorat Jenderal Pengelolaan Daerah Aliran Sungai dan Rehabilitasi Hutan \| Balai Pengelolaan Daerah Aliran Sungai Mahakam Berau \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.485.900 – Rp 6.500.000 |
| 29 | Kementerian Kehutanan \| Direktorat Jenderal Pengelolaan Daerah Aliran Sungai dan Rehabilitasi Hutan \| Balai Pengelolaan Daerah Aliran Sungai Solo \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.485.900 – Rp 6.500.000 |
| 30 | Kementerian Kehutanan \| Direktorat Jenderal Pengelolaan Daerah Aliran Sungai dan Rehabilitasi Hutan \| Balai Pengelolaan Daerah Aliran Sungai Way Seputih Way Sekampung \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.485.900 – Rp 6.500.000 |
| 31 | Kementerian Kehutanan \| Direktorat Jenderal Pengelolaan Hutan Lestari \| Balai Pengelolaan Hutan Lestari Wilayah I \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.485.900 – Rp 6.500.000 |
| 32 | Kementerian Kehutanan \| Direktorat Jenderal Pengelolaan Hutan Lestari \| Balai Pengelolaan Hutan Lestari Wilayah V \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.485.900 – Rp 6.500.000 |
| 33 | Kementerian Kehutanan \| Direktorat Jenderal Perhutanan Sosial \| Direktorat Pengembangan Usaha Perhutanan Sosial \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.485.900 – Rp 6.500.000 |
| 34 | Kementerian Kehutanan \| Direktorat Jenderal Planologi Kehutanan \| Direktorat Inventarisasi dan Pemantauan Sumber Daya Hutan \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.485.900 – Rp 6.500.000 |
| 35 | Kementerian Kehutanan \| Direktorat Jenderal Planologi Kehutanan \| Sekretariat Direktorat Jenderal Planologi Kehutanan \| Bagian Keuangan, Sumber Daya Manusia, Organisasi dan Tata laksana | UMUM | **1** | Rp 2.485.900 – Rp 6.500.000 |
| 36 | Kementerian Kehutanan \| Pusat Pengembangan Hutan Berkelanjutan \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.485.900 – Rp 6.500.000 |
| 37 | Kementerian Kehutanan \| Sekretariat Jenderal \| Biro Umum \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.485.900 – Rp 6.500.000 |
| 38 | Kementerian Kehutanan \| Direktorat Jenderal Perhutanan Sosial \| Direktorat Pengembangan Usaha Perhutanan Sosial \| Subbagian Tata Usaha | PENYANDANG DISABILITAS | **1** | Rp 2.485.900 – Rp 6.500.000 |

#### 1.2.6. Kementerian Kehutanan — Pranata Komputer Terampil (22 Kuota)

- **Rentang Penghasilan (SSCASN):** Rp 2.485.900 s.d. Rp 6.500.000
- **Batas Usia:** 18 – 35 tahun
- **Uraian Tugas (*Jobdesc*):** Melaksanakan kegiatan teknologi informasi berbasis komputer yang meliputi tata kelola dan tata laksana teknologi informasi, infrastruktur teknologi informasi, serta sistem informasi dan multimedia.
- **Seluruh Prodi Pesaing (8 prodi):** `D-III PERANCANGAN PERMAINAN`, `D-III REKAYASA PERANGKAT LUNAK APLIKASI`, `D-III SISTEM INFORMASI`, `D-III SISTEM INFORMASI GEOGRAFIS`, `D-III TEKNIK INFORMATIKA`, `D-III TEKNOLOGI INFORMASI`, `D-III TEKNOLOGI KOMPUTER GRAFIS`, `D-III TEKNOLOGI PERMAINAN`
- **Persyaratan Unggah Dokumen (SSCASN):**
  1. Transkrip nilai asli (bukan hasil legalisir) yang memuat informasi Indeks Prestasi Kumulatif (IPK) atau nilai bagi lulusan SMA/sederajat. Bagi pelamar lulusan perguruan tinggi dalam negeri, wajib melampirkan sertifikat atau tangkapan layar (screen capture) akreditasi perguruan tinggi dan/atau program studi pada saat tanggal kelulusan dari BAN-PT/PDDikti//LAM. Bagi pelamar lulusan perguruan tinggi luar negeri, wajib melampirkan surat penyetaraan ijazah dan konversi nilai IPK yang diterbitkan oleh kementerian yang membidangi pendidikan tinggi. Seluruh dokumen digabung dalam 1 (satu) dokumen (Scan berwarna).
  2. Scan berwarna Surat Lamaran dan Pernyataan yang dihasilkan dan diunduh dari laman SSCASN ditandatangani oleh pelamar menggunakan tanda tangan basah atau tanda tangan elektronik, serta dibubuhi meterai tempel atau meterai elektronik (e-meterai) Rp. 10.000,-;

**Daftar Lengkap Unit / Lokasi Penempatan (19 baris):**

| No | Unit Kerja / Lokasi Penempatan | Jenis Formasi | Kuota | Rentang Gaji |
|---:|---|---|---:|---|
| 1 | Kementerian Kehutanan \| Direktorat Jenderal Perhutanan Sosial \| Balai Perhutanan Sosial Banjarbaru \| Subbagian Tata Usaha | UMUM | **2** | Rp 2.485.900 – Rp 6.500.000 |
| 2 | Kementerian Kehutanan \| Pusat Pengembangan Hutan Berkelanjutan \| Subbagian Tata Usaha | UMUM | **2** | Rp 2.485.900 – Rp 6.500.000 |
| 3 | Kementerian Kehutanan \| Sekretariat Jenderal \| Biro Sumber Daya Manusia dan Organisasi \| Bagian Administrasi Sumber Daya Manusia | UMUM | **2** | Rp 2.485.900 – Rp 6.500.000 |
| 4 | Kementerian Kehutanan \| Badan Penyuluhan dan Pengembangan Sumber Daya Manusia \| Balai Penyuluhan dan Pengembangan Sumber Daya Manusia Wilayah IV \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.485.900 – Rp 6.500.000 |
| 5 | Kementerian Kehutanan \| Direktorat Jenderal Konservasi Sumber Daya Alam dan Ekosistem \| Balai Besar Taman Nasional Bukit Barisan Selatan \| Bagian Tata Usaha | UMUM | **1** | Rp 2.485.900 – Rp 6.500.000 |
| 6 | Kementerian Kehutanan \| Direktorat Jenderal Konservasi Sumber Daya Alam dan Ekosistem \| Balai Besar Taman Nasional Kerinci Seblat \| Bagian Tata Usaha | UMUM | **1** | Rp 2.485.900 – Rp 6.500.000 |
| 7 | Kementerian Kehutanan \| Direktorat Jenderal Konservasi Sumber Daya Alam dan Ekosistem \| Balai Konservasi Sumber Daya Alam Kalimantan Barat \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.485.900 – Rp 6.500.000 |
| 8 | Kementerian Kehutanan \| Direktorat Jenderal Konservasi Sumber Daya Alam dan Ekosistem \| Direktorat Konservasi Spesies dan Genetik \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.485.900 – Rp 6.500.000 |
| 9 | Kementerian Kehutanan \| Direktorat Jenderal Penegakan Hukum Kehutanan \| Balai Pengendalian Kebakaran Hutan Wilayah Sumatera \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.485.900 – Rp 6.500.000 |
| 10 | Kementerian Kehutanan \| Direktorat Jenderal Pengelolaan Hutan Lestari \| Balai Pengelolaan Hutan Lestari Wilayah I \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.485.900 – Rp 6.500.000 |
| 11 | Kementerian Kehutanan \| Direktorat Jenderal Pengelolaan Hutan Lestari \| Balai Pengelolaan Hutan Lestari Wilayah V \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.485.900 – Rp 6.500.000 |
| 12 | Kementerian Kehutanan \| Direktorat Jenderal Pengelolaan Hutan Lestari \| Balai Pengelolaan Hutan Lestari Wilayah X \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.485.900 – Rp 6.500.000 |
| 13 | Kementerian Kehutanan \| Direktorat Jenderal Perhutanan Sosial \| Sekretariat Direktorat Jenderal Perhutanan Sosial \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.485.900 – Rp 6.500.000 |
| 14 | Kementerian Kehutanan \| Direktorat Jenderal Planologi Kehutanan \| Balai Pemantapan Kawasan Hutan Wilayah XX \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.485.900 – Rp 6.500.000 |
| 15 | Kementerian Kehutanan \| Direktorat Jenderal Planologi Kehutanan \| Direktorat Rencana, Perubahan Kawasan Hutan dan Pembentukan Wilayah Pengelolaan Hutan \| Subdirektorat Perubahan Peruntukan dan Fungsi Kawasan Hutan | UMUM | **1** | Rp 2.485.900 – Rp 6.500.000 |
| 16 | Kementerian Kehutanan \| Inspektorat Jenderal \| Sekretariat Inspektorat Jenderal \| Bagian Rencana dan Informasi Hasil Pengawasan | UMUM | **1** | Rp 2.485.900 – Rp 6.500.000 |
| 17 | Kementerian Kehutanan \| Pusat Pengembangan Hutan Berkelanjutan \| Bidang Perencanaan dan Formulasi Pengembangan Hutan Berkelanjutan | UMUM | **1** | Rp 2.485.900 – Rp 6.500.000 |
| 18 | Kementerian Kehutanan \| Sekretariat Jenderal \| Biro Umum \| Bagian Rumah Tangga Kementerian | UMUM | **1** | Rp 2.485.900 – Rp 6.500.000 |
| 19 | Kementerian Kehutanan \| Sekretariat Jenderal \| Biro Umum \| Bagian Tata Usaha Pimpinan | UMUM | **1** | Rp 2.485.900 – Rp 6.500.000 |

#### 1.2.7. Badan Pengawasan Keuangan dan Pembangunan — PENGOLAH DATA DAN INFORMASI (18 Kuota)

- **Rentang Penghasilan (SSCASN):** Rp 7.700.000 s.d. Rp 9.200.000
- **Batas Usia:** 18 – 35 tahun
- **Uraian Tugas (*Jobdesc*):** Melaksanakan pengelolaan, verifikasi, dan penyusunan terhadap data serta laporan di di bidang penyelenggaraan diklat
- **Seluruh Prodi Pesaing (9 prodi):** `D-III ADMINISTRASI PENDIDIKAN`, `D-III KOMUNIKASI`, `D-III MANAJEMEN INFORMASI`, `D-III MANAJEMEN INFORMATIKA`, `D-III MANAJEMEN PENDIDIKAN`, `D-III SISTEM INFORMASI`, `D-III TEKNIK KOMPUTER`, `D-III TEKNOLOGI INFORMASI`, `D-III TEKNOLOGI SISTEM INFORMASI`
- **Persyaratan Unggah Dokumen (SSCASN):**
  1. Scan berwarna Surat Lamaran dan Pernyataan yang dihasilkan dan diunduh dari laman SSCASN ditandatangani oleh pelamar menggunakan tanda tangan basah atau tanda tangan elektronik, serta dibubuhi meterai tempel atau meterai elektronik (e-meterai) Rp. 10.000,-;
  2. Transkrip nilai asli (bukan hasil legalisir) yang memuat informasi Indeks Prestasi Kumulatif (IPK) atau nilai bagi lulusan SMA/sederajat. Bagi pelamar lulusan perguruan tinggi dalam negeri, wajib melampirkan sertifikat atau tangkapan layar (screen capture) akreditasi perguruan tinggi dan/atau program studi pada saat tanggal kelulusan dari BAN-PT/PDDikti//LAM. Bagi pelamar lulusan perguruan tinggi luar negeri, wajib melampirkan surat penyetaraan ijazah dan konversi nilai IPK yang diterbitkan oleh kementerian yang membidangi pendidikan tinggi. Seluruh dokumen digabung dalam 1 (satu) dokumen (Scan berwarna).
- **Tambahan Syarat Resmi dari PDF Pengumuman BPKP (`2026`):**
  - IPK minimal **3,00** dari perguruan tinggi/prodi terakreditasi minimal B/Baik Sekali.
  - Tidak mensyaratkan TOEFL maupun syarat tinggi badan/BMI.

**Daftar Lengkap Unit / Lokasi Penempatan (1 baris):**

| No | Unit Kerja / Lokasi Penempatan | Jenis Formasi | Kuota | Rentang Gaji |
|---:|---|---|---:|---|
| 1 | Badan Pengawasan Keuangan dan Pembangunan \| PUSAT PENDIDIKAN DAN PELATIHAN PENGAWASAN | UMUM | **18** | Rp 7.700.000 – Rp 9.200.000 |

#### 1.2.8. Kementerian Koperasi — Pranata Komputer Terampil (13 Kuota)

- **Rentang Penghasilan (SSCASN):** Rp 4.977.040 s.d. Rp 6.356.300
- **Batas Usia:** 18 – 35 tahun
- **Uraian Tugas (*Jobdesc*):** Melaksanakan kegiatan teknologi informasi berbasis komputer yang meliputi tata kelola dan tata laksana teknologi informasi, infrastruktur teknologi informasi, serta sistem informasi dan multimedia
- **Seluruh Prodi Pesaing (7 prodi):** `D-III ILMU KOMPUTER`, `D-III KOMPUTERISASI AKUNTANSI`, `D-III MANAJEMEN INFORMATIKA`, `D-III SISTEM INFORMASI`, `D-III TEKNIK INFORMATIKA`, `D-III TEKNIK KOMPUTER`, `D-III TEKNOLOGI INFORMASI`
- **Persyaratan Unggah Dokumen (SSCASN):**
  1. Transkrip nilai asli (bukan hasil legalisir) yang memuat informasi Indeks Prestasi Kumulatif (IPK) atau nilai bagi lulusan SMA/sederajat. Bagi pelamar lulusan perguruan tinggi dalam negeri, wajib melampirkan sertifikat atau tangkapan layar (screen capture) akreditasi perguruan tinggi dan/atau program studi pada saat tanggal kelulusan dari BAN-PT/PDDikti//LAM. Bagi pelamar lulusan perguruan tinggi luar negeri, wajib melampirkan surat penyetaraan ijazah dan konversi nilai IPK yang diterbitkan oleh kementerian yang membidangi pendidikan tinggi. Seluruh dokumen digabung dalam 1 (satu) dokumen (Scan berwarna).
  2. Scan berwarna Surat Lamaran dan Pernyataan yang dihasilkan dan diunduh dari laman SSCASN ditandatangani oleh pelamar menggunakan tanda tangan basah atau tanda tangan elektronik, serta dibubuhi meterai tempel atau meterai elektronik (e-meterai) Rp. 10.000,-;

**Daftar Lengkap Unit / Lokasi Penempatan (13 baris):**

| No | Unit Kerja / Lokasi Penempatan | Jenis Formasi | Kuota | Rentang Gaji |
|---:|---|---|---:|---|
| 1 | Kementerian Koperasi \| Deputi Bidang Kelembagaan dan Digitalisasi Koperasi \| Asisten Deputi Digitalisasi | UMUM | **1** | Rp 4.977.040 – Rp 6.356.300 |
| 2 | Kementerian Koperasi \| Deputi Bidang Kelembagaan dan Digitalisasi Koperasi \| Asisten Deputi Pengelolaan Data | UMUM | **1** | Rp 4.977.040 – Rp 6.356.300 |
| 3 | Kementerian Koperasi \| Deputi Bidang Pengawasan Koperasi \| Asisten Deputi Kepatuhan Prinsip dan Penilaian Kesehatan | UMUM | **1** | Rp 4.977.040 – Rp 6.356.300 |
| 4 | Kementerian Koperasi \| Deputi Bidang Pengawasan Koperasi \| Asisten Deputi Pemeriksaan | UMUM | **1** | Rp 4.977.040 – Rp 6.356.300 |
| 5 | Kementerian Koperasi \| Deputi Bidang Pengawasan Koperasi \| Sekretariat Deputi Bidang Pengawasan Koperasi | UMUM | **1** | Rp 4.977.040 – Rp 6.356.300 |
| 6 | Kementerian Koperasi \| Deputi Bidang Pengembangan Talenta dan Daya Saing Koperasi \| Asisten Deputi Literasi dan Penyuluhan | UMUM | **1** | Rp 4.977.040 – Rp 6.356.300 |
| 7 | Kementerian Koperasi \| Deputi Bidang Pengembangan Talenta dan Daya Saing Koperasi \| Asisten Deputi Peningkatan Kapasitas Sumber Daya Manusia dan Talenta | UMUM | **1** | Rp 4.977.040 – Rp 6.356.300 |
| 8 | Kementerian Koperasi \| Deputi Bidang Pengembangan Usaha Koperasi \| Asisten Deputi Akselerasi Jaringan Usaha | UMUM | **1** | Rp 4.977.040 – Rp 6.356.300 |
| 9 | Kementerian Koperasi \| Deputi Bidang Pengembangan Usaha Koperasi \| Asisten Deputi Pemetaan Potensi Usaha | UMUM | **1** | Rp 4.977.040 – Rp 6.356.300 |
| 10 | Kementerian Koperasi \| Inspektorat | UMUM | **1** | Rp 4.977.040 – Rp 6.356.300 |
| 11 | Kementerian Koperasi \| Sekretariat Kementerian \| Biro Hukum dan Kerja Sama | UMUM | **1** | Rp 4.977.040 – Rp 6.356.300 |
| 12 | Kementerian Koperasi \| Sekretariat Kementerian \| Biro Sumber Daya Manusia dan Organisasi; | UMUM | **1** | Rp 4.977.040 – Rp 6.356.300 |
| 13 | Kementerian Koperasi \| Sekretariat Kementerian \| Biro Umum dan Keuangan | UMUM | **1** | Rp 4.977.040 – Rp 6.356.300 |

#### 1.2.9. Kementerian Keuangan — PENGOLAH DATA DAN INFORMASI (10 Kuota)

- **Rentang Penghasilan (SSCASN):** Rp 6.096.900 s.d. Rp 10.159.275
- **Batas Usia:** 18 – 25 tahun
- **Uraian Tugas (*Jobdesc*):** Melaksanakan pengelolaan, verifikasi, dan penyusunan terhadap data, dan laporan di lingkungan Instansi Pemerintah.
- **Seluruh Prodi Pesaing (4 prodi):** `D-III ILMU KOMPUTER`, `D-III TEKNIK INFORMATIKA`, `D-III TEKNIK KOMPUTER`, `D-III TEKNOLOGI INFORMASI`
- **Persyaratan Unggah Dokumen (SSCASN):**
  1. Transkrip nilai asli (bukan hasil legalisir) yang memuat informasi Indeks Prestasi Kumulatif (IPK) atau nilai bagi lulusan SMA/sederajat. Bagi pelamar lulusan perguruan tinggi dalam negeri, wajib melampirkan sertifikat atau tangkapan layar (screen capture) akreditasi perguruan tinggi dan/atau program studi pada saat tanggal kelulusan dari BAN-PT/PDDikti//LAM. Bagi pelamar lulusan perguruan tinggi luar negeri, wajib melampirkan surat penyetaraan ijazah dan konversi nilai IPK yang diterbitkan oleh kementerian yang membidangi pendidikan tinggi. Seluruh dokumen digabung dalam 1 (satu) dokumen (Scan berwarna).
  2. Scan berwarna Surat Lamaran dan Pernyataan yang dihasilkan dan diunduh dari laman SSCASN ditandatangani oleh pelamar menggunakan tanda tangan basah atau tanda tangan elektronik, serta dibubuhi meterai tempel atau meterai elektronik (e-meterai) Rp. 10.000,-;
- **Tambahan Syarat Resmi dari PDF Pengumuman Kemenkeu (`PENG-1/PANREK/2026`, Lampiran No. 108) & Konfirmasi Kemenkeu PRIME:**
  - **Batas usia:** Minimal 18 tahun dan maksimal **25 tahun 0 bulan 0 hari pada saat melakukan pendaftaran (*submit*) di SSCASN** *(Romawi V angka 19 huruf b; dikonfirmasi Kemenkeu PRIME: batas usia dihitung per tanggal submit di SSCASN — pendaftaran tutup 21 Desember 2026)*.
  - **IPK minimal:** **3,00** dari skala 4,00 *(Romawi V angka 18 huruf b)* dari PT dan/atau Prodi terakreditasi BAN-PT/LAM saat kelulusan.
  - **Tanpa TOEFL/IELTS** dan **tanpa syarat tinggi badan/BMI/kacamata/status pernikahan** di pendaftaran *(syarat tinggi 165/157 cm, IMT 17–29,9, toleransi kacamata 2 dioptri, EKG/kusta di Romawi V angka 20–21 hanya berlaku untuk jabatan Petugas Lalu Lintas Barang & awak kapal patroli)*.
  - **Tidak dapat dilamar penyandang disabilitas** karena penempatan di unit DJBC *(Romawi IV angka 4 huruf d)*.
  - **Ikatan dinas:** Bersedia tidak mengajukan pindah instansi minimal **5 tahun** sejak diangkat CPNS dan bersedia ditempatkan di seluruh wilayah NKRI.
  - **Tahapan SKB (Bobot SKD 40% : SKB 60%):** SKB CAT BKN (**50%**, tidak menggugurkan), **Psikotes (30%, MENGGUGURKAN)**, dan **Tes Kesehatan & Kebugaran / TKK (20%, MENGGUGURKAN)**. Nilai SKD CPNS 2024 dapat digunakan sesuai KepmenPANRB 674/2026.

**Daftar Lengkap Unit / Lokasi Penempatan (1 baris):**

| No | Unit Kerja / Lokasi Penempatan | Jenis Formasi | Kuota | Rentang Gaji |
|---:|---|---|---:|---|
| 1 | Direktorat Jenderal Bea dan Cukai (DJBC) | UMUM | **10** | Rp 6.096.900 – Rp 10.159.275 |

#### 1.2.10. Kementerian Kependudukan Dan Pembangunan Keluarga/Badan Kependudukan Dan Keluarga Berencana Nasional — Pranata Komputer Terampil (6 Kuota)

- **Rentang Penghasilan (SSCASN):** Rp 2.485.900 s.d. Rp 7.553.926
- **Batas Usia:** 18 – 35 tahun
- **Uraian Tugas (*Jobdesc*):** Melaksanakan kegiatan teknologi informasi berbasis komputer yang meliputi tata kelola dan tata laksana teknologi informasi, infrastruktur teknologi informasi, serta sistem informasi dan multimedia.
- **Seluruh Prodi Pesaing (8 prodi):** `D-III MANAJEMEN INFORMATIKA`, `D-III REKAYASA PERANGKAT LUNAK APLIKASI`, `D-III SISTEM INFORMASI`, `D-III SISTEM INFORMASI GEOGRAFIS`, `D-III TEKNIK INFORMATIKA`, `D-III TEKNIK KOMPUTER`, `D-III TEKNOLOGI INFORMASI`, `D-III TEKNOLOGI KOMPUTER GRAFIS`
- **Persyaratan Unggah Dokumen (SSCASN):**
  1. Sertifikat TOEFL (ITP atau prediction) paling rendah 450 atau skor IELTS paling rendah 5.0 yang diperoleh dalam 2 (dua) tahun terakhir, dikecualikan bagi pelamar kebutuhan khusus putra/putri Papua
  2. Transkrip nilai asli (bukan hasil legalisir) yang memuat informasi Indeks Prestasi Kumulatif (IPK) atau nilai bagi lulusan SMA/sederajat. Bagi pelamar lulusan perguruan tinggi dalam negeri, wajib melampirkan sertifikat atau tangkapan layar (screen capture) akreditasi perguruan tinggi dan/atau program studi pada saat tanggal kelulusan dari BAN-PT/PDDikti//LAM. Bagi pelamar lulusan perguruan tinggi luar negeri, wajib melampirkan surat penyetaraan ijazah dan konversi nilai IPK yang diterbitkan oleh kementerian yang membidangi pendidikan tinggi. Seluruh dokumen digabung dalam 1 (satu) dokumen (Scan berwarna).
  3. Scan berwarna Surat Lamaran dan Pernyataan yang dihasilkan dan diunduh dari laman SSCASN ditandatangani oleh pelamar menggunakan tanda tangan basah atau tanda tangan elektronik, serta dibubuhi meterai tempel atau meterai elektronik (e-meterai) Rp. 10.000,-;

**Daftar Lengkap Unit / Lokasi Penempatan (6 baris):**

| No | Unit Kerja / Lokasi Penempatan | Jenis Formasi | Kuota | Rentang Gaji |
|---:|---|---|---:|---|
| 1 | Kementerian Kependudukan dan Pembangunan Keluarga/Badan Kependudukan dan Keluarga Berencana Nasional \| Perwakilan BKKBN Provinsi Banten | UMUM | **1** | Rp 2.485.900 – Rp 7.553.926 |
| 2 | Kementerian Kependudukan dan Pembangunan Keluarga/Badan Kependudukan dan Keluarga Berencana Nasional \| Perwakilan BKKBN Provinsi Bengkulu | UMUM | **1** | Rp 2.485.900 – Rp 7.553.926 |
| 3 | Kementerian Kependudukan dan Pembangunan Keluarga/Badan Kependudukan dan Keluarga Berencana Nasional \| Perwakilan BKKBN Provinsi Sulawesi Barat | UMUM | **1** | Rp 2.485.900 – Rp 7.553.926 |
| 4 | Kementerian Kependudukan dan Pembangunan Keluarga/Badan Kependudukan dan Keluarga Berencana Nasional \| Perwakilan BKKBN Provinsi Sulawesi Selatan | UMUM | **1** | Rp 2.485.900 – Rp 7.553.926 |
| 5 | Kementerian Kependudukan dan Pembangunan Keluarga/Badan Kependudukan dan Keluarga Berencana Nasional \| Perwakilan BKKBN Provinsi Sulawesi Utara | UMUM | **1** | Rp 2.485.900 – Rp 7.553.926 |
| 6 | Kementerian Kependudukan dan Pembangunan Keluarga/Badan Kependudukan dan Keluarga Berencana Nasional \| Perwakilan BKKBN Provinsi Sumatera Utara | UMUM | **1** | Rp 2.485.900 – Rp 7.553.926 |

#### 1.2.11. Kementerian Kelautan dan Perikanan — Pranata Sumber Daya Manusia Aparatur Terampil (2 Kuota)

- **Rentang Penghasilan (SSCASN):** Rp 6.400.000 s.d. Rp 6.900.000
- **Batas Usia:** 18 – 35 tahun
- **Uraian Tugas (*Jobdesc*):** Melaksanakan kegiatan penataan administrasi pengelolaan dan pelayanan kepegawaian aparatur sipil negara
- **Seluruh Prodi Pesaing (15 prodi):** `D-III ADMINISTRASI NEGARA`, `D-III ADMINISTRASI PERKANTORAN`, `D-III ADMINISTRASI PUBLIK`, `D-III KESEKRETARIATAN`, `D-III MANAJEMEN`, `D-III MANAJEMEN ADMINISTRASI`, `D-III MANAJEMEN INFORMATIKA`, `D-III MANAJEMEN PERKANTORAN`, `D-III MANAJEMEN PERSONALIA`, `D-III MANAJEMEN SUMBER DAYA MANUSIA`, `D-III SISTEM INFORMASI`, `D-III TEKNIK INFORMATIKA`, `D-III TEKNIK KOMPUTER`, `D-III TEKNOLOGI INFORMASI`, `D-III TEKNOLOGI KOMPUTER`
- **Persyaratan Unggah Dokumen (SSCASN):**
  1. Transkrip nilai asli (bukan hasil legalisir) yang memuat informasi Indeks Prestasi Kumulatif (IPK) atau nilai bagi lulusan SMA/sederajat. Bagi pelamar lulusan perguruan tinggi dalam negeri, wajib melampirkan sertifikat atau tangkapan layar (screen capture) akreditasi perguruan tinggi dan/atau program studi pada saat tanggal kelulusan dari BAN-PT/PDDikti//LAM. Bagi pelamar lulusan perguruan tinggi luar negeri, wajib melampirkan surat penyetaraan ijazah dan konversi nilai IPK yang diterbitkan oleh kementerian yang membidangi pendidikan tinggi. Seluruh dokumen digabung dalam 1 (satu) dokumen (Scan berwarna).
  2. Scan berwarna Surat Lamaran dan Pernyataan yang dihasilkan dan diunduh dari laman SSCASN ditandatangani oleh pelamar menggunakan tanda tangan basah atau tanda tangan elektronik, serta dibubuhi meterai tempel atau meterai elektronik (e-meterai) Rp. 10.000,-;

**Daftar Lengkap Unit / Lokasi Penempatan (2 baris):**

| No | Unit Kerja / Lokasi Penempatan | Jenis Formasi | Kuota | Rentang Gaji |
|---:|---|---|---:|---|
| 1 | Kementerian Kelautan dan Perikanan \| SEKRETARIAT JENDERAL \| BIRO HUKUM \| SUBBAGIAN TATA USAHA | UMUM | **1** | Rp 6.400.000 – Rp 6.900.000 |
| 2 | Kementerian Kelautan dan Perikanan \| SEKRETARIAT JENDERAL \| BIRO SUMBER DAYA MANUSIA APARATUR DAN ORGANISASI | UMUM | **1** | Rp 6.400.000 – Rp 6.900.000 |

#### 1.2.12. Kementerian Koperasi — PENGOLAH DATA DAN INFORMASI (1 Kuota)

- **Rentang Penghasilan (SSCASN):** Rp 4.977.040 s.d. Rp 6.176.300
- **Batas Usia:** 18 – 35 tahun
- **Uraian Tugas (*Jobdesc*):** Melaksanakan pengelolaan, verifikasi, dan penyusunan terhadap data, dan laporan di lingkungan instansi pemerintah
- **Seluruh Prodi Pesaing (4 prodi):** `D-III ADMINISTRASI BISNIS`, `D-III MANAJEMEN PERKANTORAN`, `D-III SISTEM INFORMASI AKUNTANSI`, `D-III TEKNOLOGI INFORMASI`
- **Persyaratan Unggah Dokumen (SSCASN):**
  1. Transkrip nilai asli (bukan hasil legalisir) yang memuat informasi Indeks Prestasi Kumulatif (IPK) atau nilai bagi lulusan SMA/sederajat. Bagi pelamar lulusan perguruan tinggi dalam negeri, wajib melampirkan sertifikat atau tangkapan layar (screen capture) akreditasi perguruan tinggi dan/atau program studi pada saat tanggal kelulusan dari BAN-PT/PDDikti//LAM. Bagi pelamar lulusan perguruan tinggi luar negeri, wajib melampirkan surat penyetaraan ijazah dan konversi nilai IPK yang diterbitkan oleh kementerian yang membidangi pendidikan tinggi. Seluruh dokumen digabung dalam 1 (satu) dokumen (Scan berwarna).
  2. Scan berwarna Surat Lamaran dan Pernyataan yang dihasilkan dan diunduh dari laman SSCASN ditandatangani oleh pelamar menggunakan tanda tangan basah atau tanda tangan elektronik, serta dibubuhi meterai tempel atau meterai elektronik (e-meterai) Rp. 10.000,-;

**Daftar Lengkap Unit / Lokasi Penempatan (1 baris):**

| No | Unit Kerja / Lokasi Penempatan | Jenis Formasi | Kuota | Rentang Gaji |
|---:|---|---|---:|---|
| 1 | Kementerian Koperasi \| Deputi Bidang Kelembagaan dan Digitalisasi Koperasi \| Sekretariat Deputi Bidang Kelembagaan dan Digitalisasi Koperasi \| Bagian Umum dan Keuangan | UMUM | **1** | Rp 4.977.040 – Rp 6.176.300 |

#### 1.2.13. Kementerian Pertanian *(Tayang di SSCASN 30 Nov 13:00 WIB)* — PENGOLAH DATA DAN INFORMASI (9 Kuota)

- **Rentang Penghasilan (SSCASN):** Rp 2.485.900 s.d. Rp 5.996.300
- **Batas Usia:** 18 – 35 tahun
- **Uraian Tugas (*Jobdesc*):** Mengumpulkan, memeriksa, membersihkan, dan menginput data kegiatan serta informasi dari unit kerja. Mengolah data menggunakan perangkat aplikasi untuk menghasilkan rekapitulasi, tabulasi, grafik, dan bahan informasi. Memutakhirkan basis data serta memastikan konsistensi, kelengkapan, dan keterlacakan data yang dikelola. Menyiapkan bahan penyajian informasi dan laporan sesuai kebutuhan pimpinan atau unit kerja.
- **Seluruh Prodi Pesaing (15 prodi gabungan; 5–9 prodi per unit):** `D-III ADMINISTRASI PERKANTORAN`, `D-III ADMINISTRASI PUBLIK`, `D-III AGRIBISNIS`, `D-III ANALIS KIMIA`, `D-III ILMU ADMINISTRASI`, `D-III ILMU KOMPUTER`, `D-III MANAJEMEN INFORMATIKA`, `D-III MANAJEMEN KEUANGAN`, `D-III PERPUSTAKAAN`, `D-III SISTEM INFORMASI`, `D-III TEKNIK INFORMATIKA`, `D-III TEKNIK KIMIA`, `D-III TEKNIK KOMPUTER`, `D-III TEKNOLOGI HASIL PERTANIAN`, `D-III TEKNOLOGI INFORMASI`
- **Persyaratan Unggah Dokumen (SSCASN & PDF Resmi `B-3728/KP.110/A2/11/2026`):**
  1. Transkrip nilai asli (bukan hasil legalisir) dengan **IPK minimal 3,00** dari PT dan/atau prodi terakreditasi BAN-PT/PDDikti/LAM saat kelulusan, digabung sertifikat/tangkapan layar akreditasi dalam 1 PDF (scan berwarna).
  2. Scan berwarna Surat Lamaran dan Pernyataan yang diunduh dari laman SSCASN, ditandatangani (basah/elektronik), serta dibubuhi meterai tempel atau e-meterai Rp 10.000,-.
  3. *(Khusus jalur Penyandang Disabilitas — PDF Kementan)* Surat Keterangan asli dari dokter RS pemerintah/Puskesmas tentang jenis & derajat disabilitas + link video aktivitas singkat 3–5 menit.
  4. **Tanpa syarat TOEFL maupun BMI.**

**Daftar Lengkap Unit / Lokasi Penempatan (5 baris):**

| No | Unit Kerja / Lokasi Penempatan | Jenis Formasi | Kuota | Prodi Pesaing Unit | Rentang Gaji (SSCASN) |
|---:|---|---|---:|---|---|
| 1 | Kementerian Pertanian \| BADAN PERAKITAN DAN MODERNISASI PERTANIAN \| BALAI BESAR PENERAPAN MODERNISASI PERTANIAN JAWA TENGAH | UMUM | **3** | 9 prodi | Rp 2.485.900 – Rp 5.996.300 |
| 2 | Kementerian Pertanian \| DIREKTORAT JENDERAL HORTIKULTURA \| DIREKTORAT SAYURAN DAN TANAMAN OBAT | UMUM | **2** | 7 prodi | Rp 2.485.900 – Rp 5.996.300 |
| 3 | Kementerian Pertanian \| BADAN PERAKITAN DAN MODERNISASI PERTANIAN \| BALAI BESAR PERAKITAN DAN MODERNISASI PASCAPANEN PERTANIAN | UMUM | **1** | 6 prodi | Rp 2.485.900 – Rp 5.996.300 |
| 4 | Kementerian Pertanian \| BADAN PERAKITAN DAN MODERNISASI PERTANIAN \| BALAI PERAKITAN DAN PENGUJIAN RUMINANSIA BESAR | UMUM | **1** | 5 prodi | Rp 2.485.900 – Rp 5.996.300 |
| 5 | Kementerian Pertanian \| BADAN PERAKITAN DAN MODERNISASI PERTANIAN \| BALAI BESAR PENERAPAN MODERNISASI PERTANIAN JAWA TENGAH | PENYANDANG DISABILITAS | **2** | 9 prodi | Rp 2.485.900 – Rp 5.996.300 |

#### 1.2.14. Kementerian Pertanian *(Tayang di SSCASN 30 Nov 13:00 WIB)* — Pranata Komputer Terampil (6 Kuota)

- **Rentang Penghasilan (SSCASN):** Rp 2.485.900 s.d. Rp 5.996.300
- **Batas Usia:** 18 – 35 tahun
- **Uraian Tugas (*Jobdesc*):** Melaksanakan instalasi, konfigurasi, pemeliharaan, dan dukungan teknis perangkat keras serta perangkat lunak komputer. Membantu pengelolaan jaringan, akun pengguna, basis data, dan operasional aplikasi sesuai prosedur. Menangani gangguan layanan teknologi informasi tingkat operasional dan mendokumentasikan penyelesaiannya. Melakukan pencatatan aset TI serta membantu penyusunan laporan layanan dan pemeliharaan.
- **Seluruh Prodi Pesaing (6 prodi gabungan; 3–5 prodi per unit):** `D-III ILMU KOMPUTER`, `D-III MANAJEMEN INFORMATIKA`, `D-III SISTEM INFORMASI`, `D-III TEKNIK INFORMATIKA`, `D-III TEKNIK KOMPUTER`, `D-III TEKNOLOGI INFORMASI`
- **Persyaratan Unggah Dokumen (SSCASN & PDF Resmi `B-3728/KP.110/A2/11/2026`):** Standar SSCASN (Transkrip Nilai asli **IPK ≥ 3,00** + bukti akreditasi saat kelulusan, Surat Lamaran & Pernyataan SSCASN bermeterai Rp 10.000,-; **tanpa TOEFL/BMI**).

**Daftar Lengkap Unit / Lokasi Penempatan (5 baris):**

| No | Unit Kerja / Lokasi Penempatan | Jenis Formasi | Kuota | Prodi Pesaing Unit | Rentang Gaji (SSCASN) |
|---:|---|---|---:|---|---|
| 1 | Kementerian Pertanian \| SEKRETARIAT JENDERAL \| PUSAT DATA DAN SISTEM INFORMASI PERTANIAN | UMUM | **2** | 4 prodi *(Ilkom, SI, TK, TI)* | Rp 2.485.900 – Rp 5.996.300 |
| 2 | Kementerian Pertanian \| BADAN PENYULUHAN DAN PENGEMBANGAN SUMBER DAYA MANUSIA PERTANIAN \| BALAI PELATIHAN PERTANIAN LAMPUNG | UMUM | **1** | **3 prodi** *(SI, TIF, TI)* | Rp 2.485.900 – Rp 5.996.300 |
| 3 | Kementerian Pertanian \| DIREKTORAT JENDERAL PERKEBUNAN \| DIREKTORAT TANAMAN KELAPA SAWIT DAN ANEKA PALMA | UMUM | **1** | 5 prodi *(MI, SI, TIF, TK, TI)* | Rp 2.485.900 – Rp 5.996.300 |
| 4 | Kementerian Pertanian \| DIREKTORAT JENDERAL PERKEBUNAN \| DIREKTORAT TANAMAN SEMUSIM DAN TAHUNAN | UMUM | **1** | 5 prodi *(MI, SI, TIF, TK, TI)* | Rp 2.485.900 – Rp 5.996.300 |
| 5 | Kementerian Pertanian \| SEKRETARIAT JENDERAL \| PUSAT PELINDUNGAN VARIETAS TANAMAN DAN PERIZINAN PERTANIAN | UMUM | **1** | 4 prodi *(Ilkom, SI, TIF, TI)* | Rp 2.485.900 – Rp 5.996.300 |

#### 1.2.15. Kementerian Pertanian *(Tayang di SSCASN 30 Nov 13:00 WIB)* — Arsiparis Terampil (3 Kuota)

- **Rentang Penghasilan (SSCASN):** Rp 2.485.900 s.d. Rp 5.996.300
- **Batas Usia:** 18 – 35 tahun
- **Uraian Tugas (*Jobdesc*):** Menerima, memeriksa, mencatat, dan mengelompokkan arsip yang tercipta dalam kegiatan unit kerja. Melakukan pemberkasan, penataan, penyimpanan, pemeliharaan, dan layanan peminjaman arsip. Melaksanakan pemindaian atau digitalisasi arsip serta memperbarui daftar dan lokasi penyimpanan arsip. Membantu kegiatan pemindahan dan penyusutan arsip sesuai petunjuk dan ketentuan kearsipan.
- **Seluruh Prodi Pesaing (6 prodi):** `D-III ILMU INFORMASI PERPUSTAKAAN DAN KEARSIPAN`, `D-III KEARSIPAN`, `D-III KESEKRETARIATAN`, `D-III SEKRETARIS`, `D-III SISTEM INFORMASI`, `D-III TEKNOLOGI INFORMASI`
- **Persyaratan Unggah Dokumen (SSCASN & PDF Resmi `B-3728/KP.110/A2/11/2026`):** Standar SSCASN (Transkrip Nilai asli **IPK ≥ 3,00** + bukti akreditasi saat kelulusan, Surat Lamaran & Pernyataan SSCASN bermeterai Rp 10.000,-; **tanpa TOEFL/BMI**).

**Daftar Lengkap Unit / Lokasi Penempatan (1 baris):**

| No | Unit Kerja / Lokasi Penempatan | Jenis Formasi | Kuota | Prodi Pesaing Unit | Rentang Gaji (SSCASN) |
|---:|---|---|---:|---|---|
| 1 | Kementerian Pertanian \| SEKRETARIAT JENDERAL \| BIRO UMUM DAN PENGADAAN | UMUM | **3** | 6 prodi | Rp 2.485.900 – Rp 5.996.300 |

#### 1.2.16. Kementerian Pertanian *(Tayang di SSCASN 30 Nov 13:00 WIB)* — Pranata Hubungan Masyarakat Terampil (2 Kuota)

- **Rentang Penghasilan (SSCASN):** Rp 2.485.900 s.d. Rp 5.996.300
- **Batas Usia:** 18 – 35 tahun
- **Uraian Tugas (*Jobdesc*):** Mengumpulkan bahan informasi dan dokumentasi kegiatan untuk kebutuhan publikasi dan komunikasi organisasi. Menyiapkan konten berita, foto, video, materi media sosial, dan bahan informasi sesuai arahan. Membantu pelayanan informasi kepada masyarakat serta distribusi informasi melalui saluran komunikasi yang tersedia. Melakukan pemantauan publikasi dan mengadministrasikan dokumentasi serta laporan kegiatan kehumasan.
- **Seluruh Prodi Pesaing (9 prodi gabungan; 4–7 prodi per unit):** `D-III DESAIN GRAFIS`, `D-III DESAIN KOMUNIKASI VISUAL`, `D-III HUBUNGAN MASYARAKAT`, `D-III ILMU KOMUNIKASI`, `D-III JURNALISTIK`, `D-III KOMUNIKASI`, `D-III MANAJEMEN KOMUNIKASI`, `D-III MULTIMEDIA`, `D-III TEKNOLOGI INFORMASI`
- **Persyaratan Unggah Dokumen (SSCASN & PDF Resmi `B-3728/KP.110/A2/11/2026`):** Standar SSCASN (Transkrip Nilai asli **IPK ≥ 3,00** + bukti akreditasi saat kelulusan, Surat Lamaran & Pernyataan SSCASN bermeterai Rp 10.000,-; **tanpa TOEFL/BMI**).

**Daftar Lengkap Unit / Lokasi Penempatan (2 baris):**

| No | Unit Kerja / Lokasi Penempatan | Jenis Formasi | Kuota | Prodi Pesaing Unit | Rentang Gaji (SSCASN) |
|---:|---|---|---:|---|---|
| 1 | Kementerian Pertanian \| BADAN PERAKITAN DAN MODERNISASI PERTANIAN \| BALAI PERAKITAN DAN PENGUJIAN AGROKLIMAT DAN HIDROLOGI PERTANIAN | UMUM | **1** | 7 prodi | Rp 2.485.900 – Rp 5.996.300 |
| 2 | Kementerian Pertanian \| BADAN PERAKITAN DAN MODERNISASI PERTANIAN \| BALAI PERAKITAN DAN PENGUJIAN LINGKUNGAN PERTANIAN | UMUM | **1** | 4 prodi | Rp 2.485.900 – Rp 5.996.300 |

#### 1.2.17. Kementerian Pertanian *(Tayang di SSCASN 30 Nov 13:00 WIB)* — Penata Laksana Barang Terampil (1 Kuota)

- **Rentang Penghasilan (SSCASN):** Rp 2.785.700 s.d. Rp 6.701.650
- **Batas Usia:** 18 – 35 tahun
- **Uraian Tugas (*Jobdesc*):** Menerima, memeriksa, mencatat, dan mengadministrasikan barang milik negara yang berada dalam pengelolaan unit kerja. Melaksanakan penatausahaan, penyimpanan dokumen, inventarisasi, dan pencocokan data barang dengan kondisi fisik. Membantu proses pemanfaatan, pemeliharaan, pemindahtanganan, dan penghapusan barang sesuai prosedur. Menyiapkan bahan laporan serta mendukung rekonsiliasi dan pengamanan administrasi BMN.
- **Seluruh Prodi Pesaing (2 prodi):** `D-III ADMINISTRASI NEGARA`, `D-III TEKNOLOGI INFORMASI`
- **Persyaratan Unggah Dokumen (SSCASN & PDF Resmi `B-3728/KP.110/A2/11/2026`):** Standar SSCASN (Transkrip Nilai asli **IPK ≥ 3,00** + bukti akreditasi saat kelulusan, Surat Lamaran & Pernyataan SSCASN bermeterai Rp 10.000,-; **tanpa TOEFL/BMI**).

**Daftar Lengkap Unit / Lokasi Penempatan (1 baris):**

| No | Unit Kerja / Lokasi Penempatan | Jenis Formasi | Kuota | Prodi Pesaing Unit | Rentang Gaji (SSCASN) |
|---:|---|---|---:|---|---|
| 1 | Kementerian Pertanian \| SEKRETARIAT JENDERAL \| PUSAT SOSIAL EKONOMI DAN KEBIJAKAN PERTANIAN | UMUM | **1** | **2 prodi** | Rp 2.785.700 – Rp 6.701.650 |

#### 1.2.18. Kementerian Pertanian *(Tayang di SSCASN 30 Nov 13:00 WIB)* — Pranata Sumber Daya Manusia Aparatur Terampil (1 Kuota)

- **Rentang Penghasilan (SSCASN):** Rp 2.485.900 s.d. Rp 5.996.300
- **Batas Usia:** 18 – 35 tahun
- **Uraian Tugas (*Jobdesc*):** Mengelola administrasi data dan dokumen kepegawaian, termasuk data pribadi, riwayat jabatan, pangkat, pendidikan, dan kinerja ASN. Menyiapkan berkas layanan kepegawaian seperti pengangkatan, mutasi, kenaikan pangkat, cuti, dan pemberhentian sesuai penugasan. Memutakhirkan data pada aplikasi kepegawaian serta memeriksa kelengkapan dan kesesuaian dokumen. Memberikan layanan administrasi kepada pegawai dan menyusun rekapitulasi serta laporan kepegawaian.
- **Seluruh Prodi Pesaing (4 prodi):** `D-III ILMU ADMINISTRASI NEGARA`, `D-III KEBIJAKAN PUBLIK`, `D-III MANAJEMEN SUMBER DAYA MANUSIA`, `D-III TEKNOLOGI INFORMASI`
- **Persyaratan Unggah Dokumen (SSCASN & PDF Resmi `B-3728/KP.110/A2/11/2026`):** Standar SSCASN (Transkrip Nilai asli **IPK ≥ 3,00** + bukti akreditasi saat kelulusan, Surat Lamaran & Pernyataan SSCASN bermeterai Rp 10.000,-; **tanpa TOEFL/BMI**).

**Daftar Lengkap Unit / Lokasi Penempatan (1 baris):**

| No | Unit Kerja / Lokasi Penempatan | Jenis Formasi | Kuota | Prodi Pesaing Unit | Rentang Gaji (SSCASN) |
|---:|---|---|---:|---|---|
| 1 | Kementerian Pertanian \| BADAN PERAKITAN DAN MODERNISASI PERTANIAN \| BALAI PERAKITAN DAN PENGUJIAN AGROKLIMAT DAN HIDROLOGI PERTANIAN | UMUM | **1** | 4 prodi | Rp 2.485.900 – Rp 5.996.300 |

#### 1.2.19. Kementerian Pendidikan Dasar dan Menengah (Kemendikdasmen) *(Live SSCASN & PDF Resmi `26289/B/MDM.A/KP.01.01/2026`)* — PENGOLAH DATA DAN INFORMASI (37 Kuota)

- **Rentang Penghasilan (SSCASN & PDF Resmi):** Rp 5.437.600 s.d. Rp 6.644.400
- **Batas Usia:** 18 – 35 tahun (per tanggal pendaftaran daring di SSCASN)
- **Uraian Tugas (*Jobdesc*):** Melaksanakan pengelolaan, verifikasi, dan penyusunan terhadap data, dan laporan di lingkungan instansi pemerintah.
- **Seluruh Prodi Pesaing:**
  - *Unit SNT Regional I–IV (6 prodi D-III IT murni):* `D-III MANAJEMEN INFORMATIKA`, `D-III SISTEM INFORMASI`, `D-III TEKNIK INFORMATIKA`, `D-III TEKNIK KOMPUTER`, `D-III TEKNOLOGI INFORMASI`, `D-III TEKNOLOGI KOMPUTER`
  - *Balai Bahasa Prov. Aceh (4 prodi):* `D-III KESEKRETARIATAN`, `D-III MANAJEMEN`, `D-III SISTEM INFORMASI`, `D-III TEKNOLOGI INFORMASI`
- **Persyaratan Unggah Dokumen (SSCASN & PDF Resmi `26289/B/MDM.A/KP.01.01/2026`):**
  1. Scan berwarna Surat Lamaran dan Pernyataan yang diunduh dari laman SSCASN (tidak boleh diubah/dikurangi/ditambah), ditandatangani, serta dibubuhi meterai tempel atau e-meterai Rp 10.000,-.
  2. Scan berwarna Transkrip Nilai asli (bukan transkrip sementara) dengan **IPK minimal 3,00** (untuk jabatan selain JF Guru) digabung salinan/tangkapan layar akreditasi PT dan/atau prodi saat tanggal kelulusan dari BAN-PT/LAM dalam 1 file PDF.
  3. *(Kondisional — hanya bagi pelamar berstatus guru non-ASN yayasan)* Surat persetujuan tertulis dari ketua yayasan.
  4. **Tanpa syarat TOEFL maupun BMI.** Tahapan seleksi non-Guru: Administrasi → SKD (CAT BKN) → SKB murni CAT BKN *(SKB tambahan hanya untuk JF Guru)*.

**Daftar Lengkap Unit / Lokasi Penempatan (5 baris):**

| No | Unit Kerja / Lokasi Penempatan | Jenis Formasi | Kuota | Prodi Pesaing Unit | Rentang Gaji (SSCASN) |
|---:|---|---|---:|---|---|
| 1 | Sekolah Nasional Terintegrasi Regional I *(Sumatera: Kota Subulussalam, Kab. Gayo Lues, Aceh Jaya, Karo, Dharmasraya, Pasaman Barat, Indragiri Hilir, Kota Pekanbaru, Tebo, Tanjung Jabung Timur, Belitung, Bangka Tengah, Mesuji, Tulang Bawang)* | UMUM | **14** | 6 prodi D-III IT | Rp 5.437.600 – Rp 6.644.400 |
| 2 | Sekolah Nasional Terintegrasi Regional II *(Jawa & Kalimantan: Kab. Bogor, Cianjur, Tasikmalaya, Pandeglang, Banyumas, Jepara, Purbalingga, Malang, Sambas, Kota Tarakan, Otorita IKN)* | UMUM | **10** | 6 prodi D-III IT | Rp 5.437.600 – Rp 6.644.400 |
| 3 | Sekolah Nasional Terintegrasi Regional III *(Sulawesi: Kab. Gowa, Bone Bolango, Donggala, Sigi, Bolaang Mongondow, Minahasa Utara, Buton Tengah)* | UMUM | **7** | 6 prodi D-III IT | Rp 5.437.600 – Rp 6.644.400 |
| 4 | Sekolah Nasional Terintegrasi Regional IV *(Nusa Tenggara, Maluku, & Papua: Kab. Kupang, Sumba Timur, Sumba Tengah, Kota Tidore Kepulauan, Kab. Mappi)* | UMUM | **5** | 6 prodi D-III IT | Rp 5.437.600 – Rp 6.644.400 |
| 5 | Kementerian Pendidikan Dasar dan Menengah \| Badan Pengembangan dan Pembinaan Bahasa \| Balai Bahasa Provinsi Aceh \| Subbagian Umum | UMUM | **1** | 4 prodi | Rp 5.437.600 – Rp 6.644.400 |

#### 1.2.20. Kementerian Pendidikan Dasar dan Menengah (Kemendikdasmen) *(Live SSCASN & PDF Resmi)* — Pranata Komputer Terampil (3 Kuota)

- **Rentang Penghasilan (SSCASN & PDF Resmi):** Rp 5.061.450 s.d. Rp 6.824.400
- **Batas Usia:** 18 – 35 tahun
- **Uraian Tugas (*Jobdesc*):** Melaksanakan kegiatan teknologi informasi berbasis komputer yang meliputi tata kelola dan tata laksana teknologi informasi, infrastruktur teknologi informasi, serta sistem informasi dan multimedia.
- **Seluruh Prodi Pesaing (3 prodi per unit; 5 prodi gabungan):**
  - *Balai GTK Prov. Sulawesi Utara (3 prodi):* `D-III MANAJEMEN INFORMATIKA`, `D-III SISTEM INFORMASI`, `D-III TEKNOLOGI INFORMASI`
  - *Pusat Pelatihan SDM Setjen (3 prodi):* `D-III TEKNIK INFORMATIKA`, `D-III TEKNIK KOMPUTER`, `D-III TEKNOLOGI INFORMASI`
- **Persyaratan Unggah Dokumen (SSCASN & PDF Resmi `26289/B/MDM.A/KP.01.01/2026`):** Standar SSCASN (Transkrip Nilai asli **IPK ≥ 3,00** + bukti akreditasi saat kelulusan, Surat Lamaran & Pernyataan SSCASN bermeterai Rp 10.000,-; **tanpa TOEFL/BMI**, SKB murni CAT).

**Daftar Lengkap Unit / Lokasi Penempatan (2 baris):**

| No | Unit Kerja / Lokasi Penempatan | Jenis Formasi | Kuota | Prodi Pesaing Unit | Rentang Gaji (SSCASN) |
|---:|---|---|---:|---|---|
| 1 | Kementerian Pendidikan Dasar dan Menengah \| Direktorat Jenderal Guru dan Tenaga Kependidikan \| Balai Guru dan Tenaga Kependidikan Provinsi Sulawesi Utara \| Subbagian Umum | UMUM | **2** | **3 prodi** *(MI, SI, TI)* | Rp 5.061.450 – Rp 6.824.400 |
| 2 | Kementerian Pendidikan Dasar dan Menengah \| Sekretariat Jenderal \| Pusat Pelatihan Sumber Daya Manusia \| Bagian Tata Usaha | UMUM | **1** | **3 prodi** *(TIF, TK, TI)* | Rp 5.061.450 – Rp 6.824.400 |

#### 1.2.21. Kementerian Pendidikan Dasar dan Menengah (Kemendikdasmen) *(Live SSCASN & PDF Resmi)* — Arsiparis Terampil (2 Kuota)

- **Rentang Penghasilan (SSCASN & PDF Resmi):** Rp 5.061.450 s.d. Rp 6.824.400
- **Batas Usia:** 18 – 35 tahun
- **Uraian Tugas (*Jobdesc*):** Melaksanakan kegiatan pengelolaan arsip dinamis, pengelolaan arsip statis, pembinaan kearsipan, dan pengolahan serta penyajian arsip menjadi informasi.
- **Seluruh Prodi Pesaing (4–8 prodi per unit; 11 prodi gabungan):**
  - *Balai Bahasa Prov. Aceh (8 prodi):* `D-III ADMINISTRASI PERKANTORAN`, `D-III EKONOMI MANAJEMEN`, `D-III KEARSIPAN`, `D-III KESEKRETARIATAN`, `D-III MANAJEMEN`, `D-III MANAJEMEN KEARSIPAN`, `D-III SISTEM INFORMASI`, `D-III TEKNOLOGI INFORMASI`
  - *Balai GTK Prov. Sulawesi Utara (4 prodi):* `D-III ADMINISTRASI BISNIS`, `D-III AKUNTANSI`, `D-III TEKNIK KOMPUTER`, `D-III TEKNOLOGI INFORMASI`
- **Persyaratan Unggah Dokumen (SSCASN & PDF Resmi `26289/B/MDM.A/KP.01.01/2026`):** Standar SSCASN (Transkrip Nilai asli **IPK ≥ 3,00** + bukti akreditasi saat kelulusan, Surat Lamaran & Pernyataan SSCASN bermeterai Rp 10.000,-; **tanpa TOEFL/BMI**, SKB murni CAT).

**Daftar Lengkap Unit / Lokasi Penempatan (2 baris):**

| No | Unit Kerja / Lokasi Penempatan | Jenis Formasi | Kuota | Prodi Pesaing Unit | Rentang Gaji (SSCASN) |
|---:|---|---|---:|---|---|
| 1 | Kementerian Pendidikan Dasar dan Menengah \| Badan Pengembangan dan Pembinaan Bahasa \| Balai Bahasa Provinsi Aceh \| Subbagian Umum | UMUM | **1** | 8 prodi | Rp 5.061.450 – Rp 6.824.400 |
| 2 | Kementerian Pendidikan Dasar dan Menengah \| Direktorat Jenderal Guru dan Tenaga Kependidikan \| Balai Guru dan Tenaga Kependidikan Provinsi Sulawesi Utara \| Subbagian Umum | UMUM | **1** | 4 prodi | Rp 5.061.450 – Rp 6.824.400 |

#### 1.2.22. Kementerian Pendidikan Dasar dan Menengah (Kemendikdasmen) *(Live SSCASN & PDF Resmi)* — Pranata Hubungan Masyarakat Terampil (1 Kuota)

- **Rentang Penghasilan (SSCASN & PDF Resmi):** Rp 5.061.450 s.d. Rp 6.824.400
- **Batas Usia:** 18 – 35 tahun
- **Uraian Tugas (*Jobdesc*):** Melakukan kegiatan pelayanan informasi dan kehumasan, meliputi perencanaan, pelayanan informasi dan kehumasan, hubungan eksternal dan internal, audit komunikasi kehumasan serta pengembangan pelayanan informasi dan kehumasan.
- **Seluruh Prodi Pesaing (7 prodi):** `D-III DESAIN KOMUNIKASI VISUAL`, `D-III HUBUNGAN MASYARAKAT`, `D-III JURNALISTIK`, `D-III KOMUNIKASI`, `D-III KOMUNIKASI MASSA`, `D-III TEKNOLOGI INFORMASI`, `D-III TEKNOLOGI SISTEM INFORMASI`
- **Persyaratan Unggah Dokumen (SSCASN & PDF Resmi `26289/B/MDM.A/KP.01.01/2026`):** Standar SSCASN (Transkrip Nilai asli **IPK ≥ 3,00** + bukti akreditasi saat kelulusan, Surat Lamaran & Pernyataan SSCASN bermeterai Rp 10.000,-; **tanpa TOEFL/BMI**, SKB murni CAT).

**Daftar Lengkap Unit / Lokasi Penempatan (1 baris):**

| No | Unit Kerja / Lokasi Penempatan | Jenis Formasi | Kuota | Prodi Pesaing Unit | Rentang Gaji (SSCASN) |
|---:|---|---|---:|---|---|
| 1 | Kementerian Pendidikan Dasar dan Menengah \| Badan Pengembangan dan Pembinaan Bahasa \| Balai Bahasa Provinsi Aceh \| Subbagian Umum | UMUM | **1** | 7 prodi | Rp 5.061.450 – Rp 6.824.400 |

#### 1.2.23. Kementerian Imigrasi dan Pemasyarakatan (Kemenimipas) *(BARU Live SSCASN 2 Des 2026)* — Pranata Komputer Terampil (38 Kuota)

- **Rentang Penghasilan (SSCASN):** Rp 5.242.880 s.d. Rp 6.553.600
- **Batas Usia:** 18 – 35 tahun
- **Uraian Tugas (*Jobdesc*):** Melaksanakan kegiatan teknis teknologi informasi, meliputi instalasi, konfigurasi, pengoperasian, pemeliharaan perangkat keras/perangkat lunak/jaringan, dukungan pengguna, serta pengelolaan data dan dokumentasi TIK.
- **Seluruh Prodi Pesaing (HANYA 1 PRODI TUNGGAL!):** `D-III TEKNOLOGI INFORMASI` *(eksklusif 100% hanya untuk lulusan D-III Teknologi Informasi — tanpa pesaing D-III Teknik Informatika, Sistem Informasi, Manajemen Informatika, maupun Teknik Komputer!)*
- **Persyaratan Unggah Dokumen (SSCASN):**
  1. Transkrip nilai asli (bukan hasil legalisir) yang memuat informasi Indeks Prestasi Kumulatif (IPK) atau nilai bagi lulusan SMA/sederajat. Bagi pelamar lulusan perguruan tinggi dalam negeri, wajib melampirkan sertifikat atau tangkapan layar (screen capture) akreditasi perguruan tinggi dan/atau program studi pada saat tanggal kelulusan dari BAN-PT/PDDikti//LAM. Bagi pelamar lulusan perguruan tinggi luar negeri, wajib melampirkan surat penyetaraan ijazah dan konversi nilai IPK yang diterbitkan oleh kementerian yang membidangi pendidikan tinggi. Seluruh dokumen digabung dalam 1 (satu) dokumen (Scan berwarna).
  2. Scan berwarna Surat Lamaran dan Pernyataan yang dihasilkan dan diunduh dari laman SSCASN ditandatangani oleh pelamar menggunakan tanda tangan basah atau tanda tangan elektronik, serta dibubuhi meterai tempel atau meterai elektronik (e-meterai) Rp. 10.000,-;
  3. **Tanpa syarat unggah TOEFL maupun surat dokter BMI di portal SSCASN.**
- **Catatan Tambahan Pengumuman Kemenimipas (`SDM/SA.02.01/19/2026`):**
  - Cek rincian ketentuan umum jenjang Diploma/Sarjana pada dokumen PDF resmi Kemenimipas di [seleksicasn.kemenimipas.go.id](https://seleksicasn.kemenimipas.go.id) (termasuk standar IPK minimal **2,75**, syarat tinggi badan minimal **160 cm Pria / 155 cm Wanita**, serta jadwal dan komponen SKB).

**Daftar Lengkap Unit / Lokasi Penempatan (2 baris):**

| No | Unit Kerja / Lokasi Penempatan | Jenis Formasi | Kuota | Prodi Pesaing Unit | Rentang Gaji (SSCASN) |
|---:|---|---|---:|---|---|
| 1 | UPT Imigrasi dan Pemasyarakatan 1 | UMUM | **37** | **1 prodi tunggal** (`D-III TI`) | Rp 5.242.880 – Rp 6.553.600 |
| 2 | Unit Pusat 1 | UMUM | **1** | **1 prodi tunggal** (`D-III TI`) | Rp 5.242.880 – Rp 6.553.600 |

---

## 2. Formasi `D-IV Teknologi Rekayasa Perangkat Lunak (TRPL)`

> **Ringkasan 100% Live SSCASN (2 Des 2026 pukul 09.00 WIB):** **6 Instansi aktif** · **8 Jabatan** · **186 Baris Formasi** · **240 Kuota** (**229 Umum**, **11 Khusus** *[1 Cumlaude, 6 Disabilitas, 4 Putra/Putri Papua]*)  
> **Verifikasi Final 2 Des 2026:** **Kemendukbangga / BKKBN** (`1` kuota) resmi tayang kembali live di SSCASN. Sementara itu, seluruh **6 instansi pusat baru yang masuk live SSCASN** (**Kemenimipas**, **BIN**, **BPS**, **Kemendikdasmen**, **Kemenkes**, dan **Kemenag**) **terkonfirmasi final `0` formasi `D-IV TRPL`**:
> - **Kemenimipas:** 9 formasi *Pranata Komputer Ahli Pertama* hanya mencantumkan `D-IV TEKNOLOGI INFORMASI | S-1 TEKNOLOGI INFORMASI` (**tanpa `D-IV TRPL`**).
> - **BIN:** Kualifikasi D-IV IT hanya mencantumkan `D-IV Informatika`, `D-IV Sistem Informasi`, dan `D-IV Teknik Informatika` (**tanpa `D-IV TRPL`**).
> - **BPS:** Seluruh 283 formasi *Pranata Komputer Ahli Pertama* tidak mencantumkan `D-IV TEKNOLOGI REKAYASA PERANGKAT LUNAK`.
> - Sisa potensi tambahan `D-IV TRPL` kini hanya tinggal dari **2 instansi**: **Kemdiktisaintek** *(target tayang 3 Des 2026)* dan **Kemenpora**.

### 2.1 Tabel Rekapitulasi per Instansi & Jabatan

| No | Instansi | Jabatan | Total | Umum | Cumlaude | Disabilitas | Papua | Unit/Lokasi | Prodi Pesaing | Rentang Gaji (SSCASN) | Usia | Syarat Khusus (SSCASN / PDF Resmi) |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---|---|---|
| 1 | **Kementerian Kehutanan** | Arsiparis Ahli Pertama | **102** | 97 | 0 | 2 | 3 | 81 | 350 prodi | Rp 2,79 jt – 8,00 jt | 18–35 th | Akta Lahir (jalur Papua); Suket Kepala Desa/Suku (jalur Papua) |
| 2 | **Kepolisian Negara** | Pranata Komputer Ahli Pertama | **52** | 51 | 1 | 0 | 0 | 49 | 10–15 prodi | Rp 5,50 jt – 7,50 jt | 18–35 th | SKCK (berkelakuan baik); Surat Dokter Tinggi/Berat/BMI (dr. PNS/Fasyankes Pemerintah) |
| 3 | **Kementerian Kehutanan** | Pranata Hubungan Masyarakat Ahli Pertama | **41** | 40 | 0 | 0 | 1 | 29 | 101 prodi | Rp 2,79 jt – 8,00 jt | 18–35 th | Akta Lahir (jalur Papua); Suket Kepala Desa/Suku (jalur Papua) |
| 4 | **Badan Gizi Nasional** | Pranata Komputer Ahli Pertama | **26** | 26 | 0 | 0 | 0 | 3 | 9 prodi | Rp 6,90 jt – 8,73 jt | 18–35 th | Surat Pernyataan Kesediaan Penempatan |
| 5 | **Kementerian Kehutanan** | Pranata Komputer Ahli Pertama | **15** | 11 | 0 | 4 | 0 | 10 | 28 prodi | Rp 2,79 jt – 8,00 jt | 18–35 th | Standar SSCASN *(tanpa TOEFL/BMI)* |
| 6 | **Kementerian Kelautan dan Perikanan** | Perencana Ahli Pertama | **2** | 2 | 0 | 0 | 0 | 1 | 4 prodi | Rp 8,00 jt – 8,50 jt | 18–35 th | Standar SSCASN *(tanpa TOEFL/BMI)* |
| 7 | **Kemendukbangga / BKKBN** | Pranata Komputer Ahli Pertama | **1** | 1 | 0 | 0 | 0 | 1 | 24 prodi | Rp 2,79 jt – 9,02 jt | 18–35 th | TOEFL (ITP/prediction) ≥ 450 atau IELTS ≥ 5.0 (kecuali Papua) |
| 8 | **Kementerian Pertanian** | Pranata Komputer Ahli Pertama | **1** | 1 | 0 | 0 | 0 | 1 | 10 prodi | Rp 2,79 jt – 7,38 jt | 18–35 th | IPK ≥ 3,00; standar SSCASN *(tanpa TOEFL/BMI)* |

### 2.2 Rincian Detail Lengkap per Instansi, Jabatan, Syarat & Seluruh Lokasi Penempatan

#### 2.2.1. Kementerian Kehutanan — Arsiparis Ahli Pertama (102 Kuota)

- **Rentang Penghasilan (SSCASN):** Rp 2.785.700 s.d. Rp 8.000.000
- **Batas Usia:** 18 – 35 tahun
- **Uraian Tugas (*Jobdesc*):** Melaksanakan kegiatan pembuatan daftar arsip yang akan disusutkan, pembuatan inventaris arsip organisasi/perorangan sebagai anggota, penilaian senerai arsip, pengeditan hasil liputan akuisisi, penyusunan rencana penyimpanan arsip, pelayanan konsultasi aplikasi sistem kearsipan, penyusunan unjuk citra pameran kearsipan, dan supervisi kearsipan sesuai dengan peraturan yang berlaku dalam rangka mewujudkan penyelenggaraan kearsipan yang benar dan maju.
- **Seluruh Prodi Pesaing (350 prodi):** `D-IV ADMINISTRASI NEGARA`, `D-IV ADMINISTRASI PEMERINTAHAN DAERAH`, `D-IV AKUNTANSI SEKTOR PUBLIK`, `D-IV ANALISIS KEUANGAN`, `D-IV ANIMASI`, `D-IV ARSITEKTUR BANGUNAN GEDUNG`, `D-IV DESAIN MEDIA`, `D-IV DESAIN MODE`, `D-IV KEAMANAN SISTEM INFORMASI`, `D-IV KEAMANAN SISTEM INFORMASI KEIMIGRASIAN`, `D-IV KEARSIPAN`, `D-IV KEARSIPAN DAN INFORMASI DIGITAL`, `D-IV KEARSIPAN DIGITAL`, `D-IV KEBIJAKAN DAN MANAJEMEN PAJAK`, `D-IV KECERDASAN BUATAN DAN ROBOTIK`, `D-IV KESELAMATAN DAN KESEHATAN KERJA`, `D-IV KEUANGAN PUBLIK`, `D-IV KIMIA TERAPAN`, `D-IV KOMUNIKASI MASSA`, `D-IV LAYANAN PUBLIK`, `D-IV MANAJEMEN ASET SEKTOR PUBLIK`, `D-IV MANAJEMEN INFORMASI KESEHATAN`, `D-IV MANAJEMEN KEAMANAN DAN KESELAMATAN PUBLIK`, `D-IV MANAJEMEN KEUANGAN SEKTOR PUBLIK`, `D-IV MANAJEMEN KONSTRUKSI`, `D-IV MANAJEMEN KONTRAK PEMERINTAH`, `D-IV MANAJEMEN PENANGGULANGAN BENCANA DAN KEGAWATDARURATAN`, `D-IV MANAJEMEN REKOD DAN ARSIP`, `D-IV MANAJEMEN SUMBER DAYA MANUSIA SEKTOR PUBLIK`, `D-IV PEMBANGUNAN EKONOMI KEWILAYAHAN`, `D-IV PENGELOLAAN ARSIP DAN REKAMAN INFORMASI`, `D-IV PERPUSTAKAAN DIGITAL`, `D-IV PRODUKSI MEDIA`, `D-IV REKAYASA KEAMANAN SIBER`, `D-IV SAINS DATA TERAPAN`, `D-IV SISTEM INFORMASI BISNIS`, `D-IV STUDI KEBIJAKAN PUBLIK`, `D-IV STUDI KEPENDUDUKAN DAN PENCATATAN SIPIL`, `D-IV TEKNOLOGI REKAYASA KOMPUTER GRAFIS`, `D-IV TEKNOLOGI REKAYASA MULTIMEDIA`, `D-IV TEKNOLOGI REKAYASA MULTIMEDIA GRAFIS`, `D-IV TEKNOLOGI REKAYASA PERANGKAT LUNAK`, `S-1 ADMINISTRASI BISNIS`, `S-1 ADMINISTRASI KESEHATAN`, `S-1 ADMINISTRASI NEGARA`, `S-1 ADMINISTRASI PAJAK`, `S-1 ADMINISTRASI PENDIDIKAN`, `S-1 ADMINISTRASI PUBLIK`, `S-1 ADMINISTRASI RUMAH SAKIT`, `S-1 AGRIBISNIS`, `S-1 AGROEKOTEKNOLOGI`, `S-1 AGRONOMI`, `S-1 AGROTEKNOLOGI`, `S-1 AKUNTANSI`, `S-1 ANTROPOLOGI`, `S-1 ANTROPOLOGI BUDAYA`, `S-1 ANTROPOLOGI SOSIAL`, `S-1 ARKEOLOGI`, `S-1 ARSITEKTUR`, `S-1 ARSITEKTUR LANSKAP`, `S-1 ASTRONOMI`, `S-1 BAHASA ACEH`, `S-1 BAHASA ARAB`, `S-1 BAHASA BALI`, `S-1 BAHASA BATAK`, `S-1 BAHASA BELANDA`, `S-1 BAHASA BUGIS`, `S-1 BAHASA DAN KEBUDAYAAN ACEH`, `S-1 BAHASA DAN KEBUDAYAAN ARAB`, `S-1 BAHASA DAN KEBUDAYAAN BALI`, `S-1 BAHASA DAN KEBUDAYAAN BATAK`, `S-1 BAHASA DAN KEBUDAYAAN BELANDA`, `S-1 BAHASA DAN KEBUDAYAAN INDONESIA`, `S-1 BAHASA DAN KEBUDAYAAN INGGRIS`, `S-1 BAHASA DAN KEBUDAYAAN JAWA`, `S-1 BAHASA DAN KEBUDAYAAN JEPANG`, `S-1 BAHASA DAN KEBUDAYAAN JERMAN`, `S-1 BAHASA DAN KEBUDAYAAN KOREA`, `S-1 BAHASA DAN KEBUDAYAAN PERANCIS`, `S-1 BAHASA DAN KEBUDAYAAN RUSIA`, `S-1 BAHASA DAN KEBUDAYAAN SUNDA`, `S-1 BAHASA INGGRIS`, `S-1 BAHASA JAWA`, `S-1 BAHASA JEPANG`, `S-1 BAHASA JERMAN`, `S-1 BAHASA KOREA`, `S-1 BAHASA MAKASSAR`, `S-1 BAHASA MANDARIN`, `S-1 BAHASA MANDARIN DAN KEBUDAYAAN TIONGKOK`, `S-1 BAHASA PERANCIS`, `S-1 BAHASA RUSIA`, `S-1 BAHASA SUNDA`, `S-1 BIMBINGAN DAN KONSELING`, `S-1 BIOINFORMATIKA`, `S-1 BIOKIMIA`, `S-1 BIOLOGI`, `S-1 BIOLOGI TERAPAN`, `S-1 BIOTEKNOLOGI`, `S-1 DESAIN INTERIOR`, `S-1 DESAIN KOMUNIKASI VISUAL`, `S-1 DESAIN MODE`, `S-1 DESAIN PRODUK`, `S-1 DESAIN PRODUK INDUSTRI`, `S-1 EKONOMI`, `S-1 EKONOMI DAN KEUANGAN ISLAM`, `S-1 EKONOMI KOPERASI`, `S-1 EKONOMI PEMBANGUNAN`, `S-1 EKONOMI SUMBER DAYA`, `S-1 EKONOMI SYARIAH`, `S-1 EKONOMI, KEUANGAN, DAN PERBANKAN`, `S-1 FILM`, `S-1 FILM DAN TELEVISI`, `S-1 FILSAFAT`, `S-1 FISIKA`, `S-1 FOTOGRAFI`, `S-1 GEOFISIKA`, `S-1 GEOGRAFI`, `S-1 GEOGRAFI LINGKUNGAN`, `S-1 GEOLOGI`, `S-1 HUBUNGAN INTERNASIONAL`, `S-1 HUBUNGAN MASYARAKAT`, `S-1 HUKUM`, `S-1 ILMU ADMINISTRASI NEGARA`, `S-1 ILMU ADMINISTRASI NIAGA`, `S-1 ILMU BIOMEDIS`, `S-1 ILMU EKONOMI`, `S-1 ILMU HUKUM`, `S-1 ILMU INFORMASI`, `S-1 ILMU INFORMASI DAN PERPUSTAKAAN`, `S-1 ILMU INFORMATIKA`, `S-1 ILMU KELAUTAN`, `S-1 ILMU KOMPUTASI`, `S-1 ILMU KOMPUTER`, `S-1 ILMU KOMUNIKASI`, `S-1 ILMU LINGKUNGAN`, `S-1 ILMU PANGAN`, `S-1 ILMU PEMERINTAHAN`, `S-1 ILMU PERIKANAN`, `S-1 ILMU PERPUSTAKAAN`, `S-1 ILMU PERPUSTAKAAN DAN INFORMASI ISLAM`, `S-1 ILMU PERTANIAN`, `S-1 ILMU POLITIK`, `S-1 ILMU SEJARAH`, `S-1 ILMU TANAH`, `S-1 INFORMATIKA KESEHATAN`, `S-1 INFORMATIKA MEDIS`, `S-1 JURNALISTIK`, `S-1 KAJIAN FILM, TELEVISI, DAN MEDIA`, `S-1 KAJIAN SASTRA DAN BUDAYA`, `S-1 KEARSIPAN`, `S-1 KEHUTANAN`, `S-1 KESEHATAN LINGKUNGAN`, `S-1 KESEJAHTERAAN SOSIAL`, `S-1 KESELAMATAN DAN KESEHATAN KERJA`, `S-1 KEUANGAN ISLAM`, `S-1 KIMIA`, `S-1 KLIMATOLOGI`, `S-1 KOMUNIKASI PEMBANGUNAN`, `S-1 KONSERVASI BIOLOGI`, `S-1 KONSERVASI HUTAN`, `S-1 KONSERVASI SUMBER DAYA ALAM`, `S-1 KRIMINOLOGI`, `S-1 LINGUISTIK INDONESIA`, `S-1 LINGUISTIK TERAPAN BAHASA INGGRIS`, `S-1 LOGISTIK`, `S-1 MANAJEMEN`, `S-1 MANAJEMEN BENCANA`, `S-1 MANAJEMEN BISNIS INTERNASIONAL`, `S-1 MANAJEMEN HUTAN`, `S-1 MANAJEMEN KOMUNIKASI`, `S-1 MANAJEMEN OLAHRAGA`, `S-1 MANAJEMEN PAJAK`, `S-1 MANAJEMEN PENDIDIKAN`, `S-1 MANAJEMEN REKAYASA`, `S-1 MANAJEMEN SUMBER DAYA LAHAN`, `S-1 MANAJEMEN TEKNOLOGI`, `S-1 METEOROLOGI`, `S-1 OSEANOGRAFI`, `S-1 PARIWISATA`, `S-1 PEMBANGUNAN SOSIAL`, `S-1 PEMBANGUNAN WILAYAH`, `S-1 PENDIDIKAN ADMINISTRASI PERKANTORAN`, `S-1 PENDIDIKAN AGAMA ISLAM`, `S-1 PENDIDIKAN AKUNTANSI`, `S-1 PENDIDIKAN ANTROPOLOGI`, `S-1 PENDIDIKAN BAHASA ARAB`, `S-1 PENDIDIKAN BAHASA BALI`, `S-1 PENDIDIKAN BAHASA BUGIS`, `S-1 PENDIDIKAN BAHASA DAN SASTRA INDONESIA`, `S-1 PENDIDIKAN BAHASA DAN SASTRA JAWA`, `S-1 PENDIDIKAN BAHASA INDONESIA`, `S-1 PENDIDIKAN BAHASA INGGRIS`, `S-1 PENDIDIKAN BAHASA JAWA`, `S-1 PENDIDIKAN BAHASA JEPANG`, `S-1 PENDIDIKAN BAHASA JERMAN`, `S-1 PENDIDIKAN BAHASA KOREA`, `S-1 PENDIDIKAN BAHASA LAMPUNG`, `S-1 PENDIDIKAN BAHASA MAKASSAR`, `S-1 PENDIDIKAN BAHASA MANDARIN`, `S-1 PENDIDIKAN BAHASA MELAYU`, `S-1 PENDIDIKAN BAHASA PERANCIS`, `S-1 PENDIDIKAN BAHASA SUNDA`, `S-1 PENDIDIKAN BIOLOGI`, `S-1 PENDIDIKAN BISNIS`, `S-1 PENDIDIKAN BUDAYA SUNDA`, `S-1 PENDIDIKAN EKONOMI`, `S-1 PENDIDIKAN FISIKA`, `S-1 PENDIDIKAN GEOGRAFI`, `S-1 PENDIDIKAN GURU PENDIDIKAN ANAK USIA DINI`, `S-1 PENDIDIKAN GURU SEKOLAH DASAR`, `S-1 PENDIDIKAN ILMU PENGETAHUAN ALAM`, `S-1 PENDIDIKAN ILMU PENGETAHUAN SOSIAL`, `S-1 PENDIDIKAN INFORMATIKA`, `S-1 PENDIDIKAN JASMANI`, `S-1 PENDIDIKAN JASMANI SD`, `S-1 PENDIDIKAN KEAGAMAAN BUDDHA`, `S-1 PENDIDIKAN KEAGAMAAN HINDU`, `S-1 PENDIDIKAN KEAGAMAAN KATOLIK`, `S-1 PENDIDIKAN KEAGAMAAN KRISTEN`, `S-1 PENDIDIKAN KEPELATIHAN OLAHRAGA`, `S-1 PENDIDIKAN KEPERCAYAAN TERHADAP TUHAN YANG MAHA ESA`, `S-1 PENDIDIKAN KHUSUS`, `S-1 PENDIDIKAN KIMIA`, `S-1 PENDIDIKAN KOMPUTER`, `S-1 PENDIDIKAN KOPERASI`, `S-1 PENDIDIKAN KRIYA`, `S-1 PENDIDIKAN MATEMATIKA`, `S-1 PENDIDIKAN MUSIK`, `S-1 PENDIDIKAN NONFORMAL ATAU PENDIDIKAN MASYARAKAT`, `S-1 PENDIDIKAN PANCASILA DAN KEWARGANEGARAAN`, `S-1 PENDIDIKAN SASTRA INDONESIA`, `S-1 PENDIDIKAN SASTRA JAWA`, `S-1 PENDIDIKAN SEJARAH`, `S-1 PENDIDIKAN SENI PERTUNJUKAN`, `S-1 PENDIDIKAN SENI RUPA`, `S-1 PENDIDIKAN SOSIOLOGI`, `S-1 PENDIDIKAN TARI`, `S-1 PENDIDIKAN TEKNOLOGI INFORMASI`, `S-1 PENGELOLAAN HUTAN`, `S-1 PENGELOLAAN SUMBER DAYA LAHAN`, `S-1 PERDAGANGAN INTERNASIONAL`, `S-1 PERENCANAAN KOTA`, `S-1 PERENCANAAN WILAYAH`, `S-1 PERENCANAAN WILAYAH DAN KOTA`, `S-1 PERPUSTAKAAN DAN SAINS INFORMASI`, `S-1 PETERNAKAN`, `S-1 PSIKOLOGI`, `S-1 RANCANG KOTA`, `S-1 REKAYASA PERANGKAT LUNAK`, `S-1 REKAYASA SISTEM KOMPUTER`, `S-1 SAINS BIOMEDIS`, `S-1 SAINS DATA`, `S-1 SAINS DATA SPASIAL`, `S-1 SAINS INFORMASI`, `S-1 SAINS INFORMASI GEOGRAFI`, `S-1 SAINS KELAUTAN`, `S-1 SAINS KOMPUTASI`, `S-1 SAINS KOMUNIKASI`, `S-1 SAINS LINGKUNGAN`, `S-1 SAINS PANGAN`, `S-1 SAINS PERIKANAN`, `S-1 SAINS PERTANIAN`, `S-1 SAINS POLITIK`, `S-1 SAINS TANAH`, `S-1 SASTRA ACEH`, `S-1 SASTRA ARAB`, `S-1 SASTRA BALI`, `S-1 SASTRA BATAK`, `S-1 SASTRA BELANDA`, `S-1 SASTRA BUGIS`, `S-1 SASTRA INDONESIA`, `S-1 SASTRA INGGRIS`, `S-1 SASTRA JAWA`, `S-1 SASTRA JAWA KUNO`, `S-1 SASTRA JEPANG`, `S-1 SASTRA JERMAN`, `S-1 SASTRA KOREA`, `S-1 SASTRA MELAYU`, `S-1 SASTRA MINANGKABAU`, `S-1 SASTRA PERANCIS`, `S-1 SASTRA RUSIA`, `S-1 SASTRA SUNDA`, `S-1 SASTRA TIONGKOK`, `S-1 SEJARAH`, `S-1 SEJARAH SENI`, `S-1 SISTEM DAN TEKNOLOGI INFORMASI`, `S-1 SISTEM INFORMASI`, `S-1 SOSIAL EKONOMI PERTANIAN`, `S-1 SOSIOLOGI`, `S-1 STATISTIKA`, `S-1 STATISTIKA TERAPAN`, `S-1 STUDI PEMERINTAHAN`, `S-1 STUDI PERBANDINGAN LITERATUR`, `S-1 TEKNIK AERONAUTIKA`, `S-1 TEKNIK BIOENERGI DAN KEMURGI`, `S-1 TEKNIK BIOMEDIS`, `S-1 TEKNIK BIOPROSES`, `S-1 TEKNIK BIOSISTEM`, `S-1 TEKNIK DIRGANTARA`, `S-1 TEKNIK ELEKTRO`, `S-1 TEKNIK FISIKA`, `S-1 TEKNIK GEODESI`, `S-1 TEKNIK GEOFISIKA`, `S-1 TEKNIK GEOLOGI`, `S-1 TEKNIK GEOMATIKA`, `S-1 TEKNIK INDUSTRI`, `S-1 TEKNIK INDUSTRI PERTANIAN`, `S-1 TEKNIK INFRASTRUKTUR DAN LINGKUNGAN`, `S-1 TEKNIK INSTRUMENTASI DAN AUTOMASI`, `S-1 TEKNIK KELAUTAN`, `S-1 TEKNIK KESELAMATAN`, `S-1 TEKNIK KESELAMATAN KEBAKARAN`, `S-1 TEKNIK KIMIA`, `S-1 TEKNIK KOMPUTER`, `S-1 TEKNIK LINGKUNGAN`, `S-1 TEKNIK LOGISTIK`, `S-1 TEKNIK MANUFAKTUR`, `S-1 TEKNIK MATERIAL`, `S-1 TEKNIK MEKATRONIKA`, `S-1 TEKNIK MESIN`, `S-1 TEKNIK METALURGI`, `S-1 TEKNIK MINYAK DAN GAS`, `S-1 TEKNIK NUKLIR`, `S-1 TEKNIK PERKAPALAN`, `S-1 TEKNIK PERKERETAAPIAN`, `S-1 TEKNIK PERMINYAKAN`, `S-1 TEKNIK PERTAMBANGAN`, `S-1 TEKNIK PERTANIAN`, `S-1 TEKNIK PERTANIAN DAN BIOSISTEM`, `S-1 TEKNIK SIPIL`, `S-1 TEKNIK SISTEM ENERGI`, `S-1 TEKNIK SISTEM PERKAPALAN`, `S-1 TEKNIK SUMBER DAYA AIR`, `S-1 TEKNIK SUMBER DAYA PENGAIRAN`, `S-1 TEKNIK TELEKOMUNIKASI`, `S-1 TEKNIK TENAGA LISTRIK`, `S-1 TEKNIK TRANSPORTASI LAUT`, `S-1 TEKNOLOGI HASIL HUTAN`, `S-1 TEKNOLOGI HASIL PERTANIAN`, `S-1 TEKNOLOGI HASIL PETERNAKAN`, `S-1 TEKNOLOGI HAYATI`, `S-1 TEKNOLOGI INDUSTRI PERTANIAN`, `S-1 TEKNOLOGI INFORMASI`, `S-1 TEKNOLOGI PANGAN`, `S-1 TEKNOLOGI PANGAN DAN HASIL PERTANIAN`, `S-1 TEKNOLOGI PASCA PANEN`, `S-1 TEKNOLOGI PENDIDIKAN`, `S-1 TEKNOLOGI TEKSTIL`, `S-1 TRANSPORTASI`, `S-1 USAHA KOPERASI`
- **Persyaratan Unggah Dokumen (SSCASN):**
  1. Transkrip nilai asli (bukan hasil legalisir) yang memuat informasi Indeks Prestasi Kumulatif (IPK) atau nilai bagi lulusan SMA/sederajat. Bagi pelamar lulusan perguruan tinggi dalam negeri, wajib melampirkan sertifikat atau tangkapan layar (screen capture) akreditasi perguruan tinggi dan/atau program studi pada saat tanggal kelulusan dari BAN-PT/PDDikti//LAM. Bagi pelamar lulusan perguruan tinggi luar negeri, wajib melampirkan surat penyetaraan ijazah dan konversi nilai IPK yang diterbitkan oleh kementerian yang membidangi pendidikan tinggi. Seluruh dokumen digabung dalam 1 (satu) dokumen (Scan berwarna).
  2. Scan berwarna Surat Lamaran dan Pernyataan yang dihasilkan dan diunduh dari laman SSCASN ditandatangani oleh pelamar menggunakan tanda tangan basah atau tanda tangan elektronik, serta dibubuhi meterai tempel atau meterai elektronik (e-meterai) Rp. 10.000,-;
  3. Akta Kelahiran atau Surat Keterangan Lahir.
  4. Surat keterangan dari Kepala Desa/Kepala Suku yang menyatakan bahwa Pelamar asli Papua.

**Daftar Lengkap Unit / Lokasi Penempatan (86 baris):**

| No | Unit Kerja / Lokasi Penempatan | Jenis Formasi | Kuota | Rentang Gaji |
|---:|---|---|---:|---|
| 1 | Kementerian Kehutanan \| Sekretariat Jenderal \| Biro Umum \| Bagian Rumah Tangga Kementerian | UMUM | **7** | Rp 2.785.700 – Rp 8.000.000 |
| 2 | Kementerian Kehutanan \| Badan Penyuluhan dan Pengembangan Sumber Daya Manusia \| Sekretariat Badan Penyuluhan dan Pengembangan Sumber Daya Manusia \| Subbagian Tata Usaha | UMUM | **2** | Rp 2.785.700 – Rp 8.000.000 |
| 3 | Kementerian Kehutanan \| Direktorat Jenderal Konservasi Sumber Daya Alam dan Ekosistem \| Balai Besar Konservasi Sumber Daya Alam Jawa Barat \| Bagian Tata Usaha | UMUM | **2** | Rp 2.785.700 – Rp 8.000.000 |
| 4 | Kementerian Kehutanan \| Direktorat Jenderal Penegakan Hukum Kehutanan \| Balai Penegakan Hukum Kehutanan Wilayah Sumatera \| Subbagian Tata Usaha | UMUM | **2** | Rp 2.785.700 – Rp 8.000.000 |
| 5 | Kementerian Kehutanan \| Direktorat Jenderal Pengelolaan Daerah Aliran Sungai dan Rehabilitasi Hutan \| Balai Pengelolaan Daerah Aliran Sungai Barito \| Subbagian Tata Usaha | UMUM | **2** | Rp 2.785.700 – Rp 8.000.000 |
| 6 | Kementerian Kehutanan \| Direktorat Jenderal Pengelolaan Daerah Aliran Sungai dan Rehabilitasi Hutan \| Balai Pengelolaan Daerah Aliran Sungai Batanghari \| Subbagian Tata Usaha | UMUM | **2** | Rp 2.785.700 – Rp 8.000.000 |
| 7 | Kementerian Kehutanan \| Direktorat Jenderal Pengelolaan Daerah Aliran Sungai dan Rehabilitasi Hutan \| Balai Pengelolaan Daerah Aliran Sungai Bone Limboto \| Subbagian Tata Usaha | UMUM | **2** | Rp 2.785.700 – Rp 8.000.000 |
| 8 | Kementerian Kehutanan \| Direktorat Jenderal Pengelolaan Hutan Lestari \| Balai Pengelolaan Hutan Lestari Wilayah XII \| Subbagian Tata Usaha | UMUM | **2** | Rp 2.785.700 – Rp 8.000.000 |
| 9 | Kementerian Kehutanan \| Direktorat Jenderal Planologi Kehutanan \| Balai Pemantapan Kawasan Hutan Wilayah XVIII \| Subbagian Tata Usaha | UMUM | **2** | Rp 2.785.700 – Rp 8.000.000 |
| 10 | Kementerian Kehutanan \| Direktorat Jenderal Planologi Kehutanan \| Direktorat Rencana, Perubahan Kawasan Hutan dan Pembentukan Wilayah Pengelolaan Hutan \| Subdirektorat Perubahan Peruntukan dan Fungsi Kawasan Hutan | UMUM | **2** | Rp 2.785.700 – Rp 8.000.000 |
| 11 | Kementerian Kehutanan \| Pusat Pengembangan Sosial Ekonomi Masyarakat Hutan \| Subbagian Tata Usaha | UMUM | **2** | Rp 2.785.700 – Rp 8.000.000 |
| 12 | Kementerian Kehutanan \| Badan Penyuluhan dan Pengembangan Sumber Daya Manusia \| Balai Penyuluhan dan Pengembangan Sumber Daya Manusia Wilayah I \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 13 | Kementerian Kehutanan \| Badan Penyuluhan dan Pengembangan Sumber Daya Manusia \| Balai Penyuluhan dan Pengembangan Sumber Daya Manusia Wilayah VI \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 14 | Kementerian Kehutanan \| Badan Penyuluhan dan Pengembangan Sumber Daya Manusia \| Pusat Pengembangan Generasi Pelestari Hutan \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 15 | Kementerian Kehutanan \| Badan Penyuluhan dan Pengembangan Sumber Daya Manusia \| Sekolah Menengah Kejuruan Kehutanan Negeri Makassar \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 16 | Kementerian Kehutanan \| Direktorat Jenderal Konservasi Sumber Daya Alam dan Ekosistem \| Balai Besar Konservasi Sumber Daya Alam Papua Barat Daya \| Bagian Tata Usaha | UMUM | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 17 | Kementerian Kehutanan \| Direktorat Jenderal Konservasi Sumber Daya Alam dan Ekosistem \| Balai Besar Konservasi Sumber Daya Alam Papua \| Bagian Tata Usaha | UMUM | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 18 | Kementerian Kehutanan \| Direktorat Jenderal Konservasi Sumber Daya Alam dan Ekosistem \| Balai Besar Taman Nasional Kerinci Seblat \| Bagian Tata Usaha | UMUM | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 19 | Kementerian Kehutanan \| Direktorat Jenderal Konservasi Sumber Daya Alam dan Ekosistem \| Balai Konservasi Sumber Daya Alam Bengkulu \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 20 | Kementerian Kehutanan \| Direktorat Jenderal Konservasi Sumber Daya Alam dan Ekosistem \| Balai Konservasi Sumber Daya Alam Jawa Tengah \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 21 | Kementerian Kehutanan \| Direktorat Jenderal Konservasi Sumber Daya Alam dan Ekosistem \| Balai Konservasi Sumber Daya Alam Kalimantan Selatan \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 22 | Kementerian Kehutanan \| Direktorat Jenderal Konservasi Sumber Daya Alam dan Ekosistem \| Balai Konservasi Sumber Daya Alam Nusa Tenggara Barat \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 23 | Kementerian Kehutanan \| Direktorat Jenderal Konservasi Sumber Daya Alam dan Ekosistem \| Balai Konservasi Sumber Daya Alam Yogyakarta \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 24 | Kementerian Kehutanan \| Direktorat Jenderal Konservasi Sumber Daya Alam dan Ekosistem \| Balai Taman Nasional Bogani Nani Wartabone \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 25 | Kementerian Kehutanan \| Direktorat Jenderal Konservasi Sumber Daya Alam dan Ekosistem \| Balai Taman Nasional Gunung Ciremai \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 26 | Kementerian Kehutanan \| Direktorat Jenderal Konservasi Sumber Daya Alam dan Ekosistem \| Balai Taman Nasional Kayan Mentarang \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 27 | Kementerian Kehutanan \| Direktorat Jenderal Konservasi Sumber Daya Alam dan Ekosistem \| Balai Taman Nasional Kelimutu \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 28 | Kementerian Kehutanan \| Direktorat Jenderal Konservasi Sumber Daya Alam dan Ekosistem \| Balai Taman Nasional Sebangau \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 29 | Kementerian Kehutanan \| Direktorat Jenderal Konservasi Sumber Daya Alam dan Ekosistem \| Direktorat Perencanaan Konservasi \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 30 | Kementerian Kehutanan \| Direktorat Jenderal Penegakan Hukum Kehutanan \| Balai Penegakan Hukum Kehutanan Wilayah Jawa, Bali, dan Nusa Tenggara \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 31 | Kementerian Kehutanan \| Direktorat Jenderal Penegakan Hukum Kehutanan \| Balai Pengendalian Kebakaran Hutan Wilayah Kalimantan \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 32 | Kementerian Kehutanan \| Direktorat Jenderal Penegakan Hukum Kehutanan \| Balai Pengendalian Kebakaran Hutan Wilayah Sumatera \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 33 | Kementerian Kehutanan \| Direktorat Jenderal Pengelolaan Daerah Aliran Sungai dan Rehabilitasi Hutan \| Balai Pengelolaan Daerah Aliran Sungai Cimanuk Citanduy \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 34 | Kementerian Kehutanan \| Direktorat Jenderal Pengelolaan Daerah Aliran Sungai dan Rehabilitasi Hutan \| Balai Pengelolaan Daerah Aliran Sungai Citarum Ciliwung \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 35 | Kementerian Kehutanan \| Direktorat Jenderal Pengelolaan Daerah Aliran Sungai dan Rehabilitasi Hutan \| Balai Pengelolaan Daerah Aliran Sungai Dodokan Moyosari \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 36 | Kementerian Kehutanan \| Direktorat Jenderal Pengelolaan Daerah Aliran Sungai dan Rehabilitasi Hutan \| Balai Pengelolaan Daerah Aliran Sungai Kapuas \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 37 | Kementerian Kehutanan \| Direktorat Jenderal Pengelolaan Daerah Aliran Sungai dan Rehabilitasi Hutan \| Balai Pengelolaan Daerah Aliran Sungai Karama \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 38 | Kementerian Kehutanan \| Direktorat Jenderal Pengelolaan Daerah Aliran Sungai dan Rehabilitasi Hutan \| Balai Pengelolaan Daerah Aliran Sungai Konaweha \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 39 | Kementerian Kehutanan \| Direktorat Jenderal Pengelolaan Daerah Aliran Sungai dan Rehabilitasi Hutan \| Balai Pengelolaan Daerah Aliran Sungai Mahakam Berau \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 40 | Kementerian Kehutanan \| Direktorat Jenderal Pengelolaan Daerah Aliran Sungai dan Rehabilitasi Hutan \| Balai Pengelolaan Daerah Aliran Sungai Memberamo \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 41 | Kementerian Kehutanan \| Direktorat Jenderal Pengelolaan Daerah Aliran Sungai dan Rehabilitasi Hutan \| Balai Pengelolaan Daerah Aliran Sungai Musi \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 42 | Kementerian Kehutanan \| Direktorat Jenderal Pengelolaan Daerah Aliran Sungai dan Rehabilitasi Hutan \| Balai Pengelolaan Daerah Aliran Sungai Palu Poso \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 43 | Kementerian Kehutanan \| Direktorat Jenderal Pengelolaan Daerah Aliran Sungai dan Rehabilitasi Hutan \| Balai Pengelolaan Daerah Aliran Sungai Pemali Jratun \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 44 | Kementerian Kehutanan \| Direktorat Jenderal Pengelolaan Daerah Aliran Sungai dan Rehabilitasi Hutan \| Balai Pengelolaan Daerah Aliran Sungai Serayu Opak Progo \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 45 | Kementerian Kehutanan \| Direktorat Jenderal Pengelolaan Daerah Aliran Sungai dan Rehabilitasi Hutan \| Balai Pengelolaan Daerah Aliran Sungai Tondano \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 46 | Kementerian Kehutanan \| Direktorat Jenderal Pengelolaan Daerah Aliran Sungai dan Rehabilitasi Hutan \| Balai Pengelolaan Daerah Aliran Sungai Unda Anyar \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 47 | Kementerian Kehutanan \| Direktorat Jenderal Pengelolaan Daerah Aliran Sungai dan Rehabilitasi Hutan \| Balai Pengelolaan Daerah Aliran Sungai Waehapu Batu Merah \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 48 | Kementerian Kehutanan \| Direktorat Jenderal Pengelolaan Daerah Aliran Sungai dan Rehabilitasi Hutan \| Balai Perbenihan Tanaman Hutan Wilayah III \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 49 | Kementerian Kehutanan \| Direktorat Jenderal Pengelolaan Daerah Aliran Sungai dan Rehabilitasi Hutan \| Direktorat Penghijauan dan Perbenihan Tanaman Hutan \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 50 | Kementerian Kehutanan \| Direktorat Jenderal Pengelolaan Daerah Aliran Sungai dan Rehabilitasi Hutan \| Direktorat Rehabilitasi Hutan \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 51 | Kementerian Kehutanan \| Direktorat Jenderal Pengelolaan Daerah Aliran Sungai dan Rehabilitasi Hutan \| Direktorat Teknik Konservasi Tanah dan Reklamasi Hutan \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 52 | Kementerian Kehutanan \| Direktorat Jenderal Pengelolaan Hutan Lestari \| Balai Pengelolaan Hutan Lestari Wilayah II \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 53 | Kementerian Kehutanan \| Direktorat Jenderal Pengelolaan Hutan Lestari \| Balai Pengelolaan Hutan Lestari Wilayah III \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 54 | Kementerian Kehutanan \| Direktorat Jenderal Pengelolaan Hutan Lestari \| Balai Pengelolaan Hutan Lestari Wilayah IX \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 55 | Kementerian Kehutanan \| Direktorat Jenderal Pengelolaan Hutan Lestari \| Balai Pengelolaan Hutan Lestari Wilayah VII \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 56 | Kementerian Kehutanan \| Direktorat Jenderal Pengelolaan Hutan Lestari \| Balai Pengelolaan Hutan Lestari Wilayah VIII \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 57 | Kementerian Kehutanan \| Direktorat Jenderal Pengelolaan Hutan Lestari \| Balai Pengelolaan Hutan Lestari Wilayah X \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 58 | Kementerian Kehutanan \| Direktorat Jenderal Pengelolaan Hutan Lestari \| Balai Pengelolaan Hutan Lestari Wilayah XIII \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 59 | Kementerian Kehutanan \| Direktorat Jenderal Pengelolaan Hutan Lestari \| Balai Pengelolaan Hutan Lestari Wilayah XVII \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 60 | Kementerian Kehutanan \| Direktorat Jenderal Pengelolaan Hutan Lestari \| Balai Pengelolaan Hutan Lestari Wilayah XVIII \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 61 | Kementerian Kehutanan \| Direktorat Jenderal Pengelolaan Hutan Lestari \| Direktorat Bina Pengolahan dan Pemasaran Hasil Hutan \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 62 | Kementerian Kehutanan \| Direktorat Jenderal Pengelolaan Hutan Lestari \| Direktorat Bina Rencana Pemanfaatan Hutan \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 63 | Kementerian Kehutanan \| Direktorat Jenderal Pengelolaan Hutan Lestari \| Direktorat Iuran dan Penatausahaan Hasil Hutan \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 64 | Kementerian Kehutanan \| Direktorat Jenderal Pengelolaan Hutan Lestari \| Direktorat Pengendalian Usaha Pemanfaatan Hutan \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 65 | Kementerian Kehutanan \| Direktorat Jenderal Perhutanan Sosial \| Balai Perhutanan Sosial Bogor \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 66 | Kementerian Kehutanan \| Direktorat Jenderal Perhutanan Sosial \| Balai Perhutanan Sosial Denpasar \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 67 | Kementerian Kehutanan \| Direktorat Jenderal Perhutanan Sosial \| Balai Perhutanan Sosial Yogyakarta \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 68 | Kementerian Kehutanan \| Direktorat Jenderal Perhutanan Sosial \| Direktorat Pengembangan Usaha Perhutanan Sosial \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 69 | Kementerian Kehutanan \| Direktorat Jenderal Perhutanan Sosial \| Direktorat Pengendalian Perhutanan Sosial \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 70 | Kementerian Kehutanan \| Direktorat Jenderal Perhutanan Sosial \| Direktorat Penyiapan Kawasan Perhutanan Sosial \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 71 | Kementerian Kehutanan \| Direktorat Jenderal Planologi Kehutanan \| Balai Pemantapan Kawasan Hutan Wilayah X \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 72 | Kementerian Kehutanan \| Direktorat Jenderal Planologi Kehutanan \| Balai Pemantapan Kawasan Hutan Wilayah XVII \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 73 | Kementerian Kehutanan \| Direktorat Jenderal Planologi Kehutanan \| Balai Pemantapan Kawasan Hutan Wilayah XXI \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 74 | Kementerian Kehutanan \| Direktorat Jenderal Planologi Kehutanan \| Sekretariat Direktorat Jenderal Planologi Kehutanan \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 75 | Kementerian Kehutanan \| Pusat Pengembangan Mitigasi dan Adaptasi Bencana Hidrometeorologi Kehutanan \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 76 | Kementerian Kehutanan \| Sekretariat Jenderal \| Biro Hubungan Masyarakat dan Kerja Sama Luar Negeri \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 77 | Kementerian Kehutanan \| Sekretariat Jenderal \| Biro Hukum \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 78 | Kementerian Kehutanan \| Sekretariat Jenderal \| Biro Perencanaan \| Bagian Pengelolaan Kinerja | UMUM | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 79 | Kementerian Kehutanan \| Sekretariat Jenderal \| Biro Sumber Daya Manusia dan Organisasi \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 80 | Kementerian Kehutanan \| Sekretariat Jenderal \| Biro Umum \| Bagian Pengelolaan Barang Milik Negara | UMUM | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 81 | Kementerian Kehutanan \| Sekretariat Jenderal \| Biro Umum \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 82 | Kementerian Kehutanan \| Badan Penyuluhan dan Pengembangan Sumber Daya Manusia \| Sekretariat Badan Penyuluhan dan Pengembangan Sumber Daya Manusia \| Subbagian Tata Usaha | PENYANDANG DISABILITAS | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 83 | Kementerian Kehutanan \| Direktorat Jenderal Pengelolaan Daerah Aliran Sungai dan Rehabilitasi Hutan \| Balai Pengelolaan Daerah Aliran Sungai Bone Limboto \| Subbagian Tata Usaha | PUTRA/PUTRI PAPUA | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 84 | Kementerian Kehutanan \| Direktorat Jenderal Pengelolaan Daerah Aliran Sungai dan Rehabilitasi Hutan \| Balai Pengelolaan Daerah Aliran Sungai Karama \| Subbagian Tata Usaha | PUTRA/PUTRI PAPUA | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 85 | Kementerian Kehutanan \| Direktorat Jenderal Pengelolaan Daerah Aliran Sungai dan Rehabilitasi Hutan \| Balai Pengelolaan Daerah Aliran Sungai Konaweha \| Subbagian Tata Usaha | PUTRA/PUTRI PAPUA | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 86 | Kementerian Kehutanan \| Sekretariat Jenderal \| Biro Hukum \| Subbagian Tata Usaha | PENYANDANG DISABILITAS | **1** | Rp 2.785.700 – Rp 8.000.000 |

#### 2.2.2. Kepolisian Negara — Pranata Komputer Ahli Pertama (52 Kuota)

- **Rentang Penghasilan (SSCASN):** Rp 5.500.000 s.d. Rp 7.500.000
- **Batas Usia:** 18 – 35 tahun
- **Uraian Tugas (*Jobdesc*):** Menganalisis kebutuhan teknologi informasi satuan kerja Polri, merancang atau mengembangkan aplikasi, basis data, integrasi data, maupun layanan TI pendukung operasional dan administrasi. Menguji kelayakan sistem, mendokumentasikan perubahan, serta menjaga keandalan layanan TI sesuai standar keamanan informasi Polri.
- **Seluruh Prodi Pesaing (16 prodi):** `D-IV KOMPUTER`, `D-IV REKAYASA PERANGKAT LUNAK`, `D-IV SISTEM INFORMASI`, `D-IV TEKNIK INFORMATIKA`, `D-IV TEKNIK KOMPUTER`, `D-IV TEKNIK KOMPUTER DAN JARINGAN`, `D-IV TEKNOLOGI REKAYASA PERANGKAT LUNAK`, `S-1 JARINGAN`, `S-1 KOMPUTER`, `S-1 REKAYASA PERANGKAT LUNAK`, `S-1 SISTEM INFORMASI`, `S-1 TEKNIK INFORMATIKA`, `S-1 TEKNIK KOMPUTER`, `S-1 TEKNIK KOMPUTER DAN JARINGAN`, `S-1 TEKNOLOGI KOMPUTER`, `S-1 TEKNOLOGI REKAYASA PERANGKAT LUNAK`
- **Persyaratan Unggah Dokumen (SSCASN):**
  1. SURAT KETERANGAN CATATAN KEPOLISIAN (SKCK) YANG MENYATAKAN PELAMAR BERKELAKUAN BAIK
  2. Transkrip nilai asli (bukan hasil legalisir) yang memuat informasi Indeks Prestasi Kumulatif (IPK) atau nilai bagi lulusan SMA/sederajat. Bagi pelamar lulusan perguruan tinggi dalam negeri, wajib melampirkan sertifikat atau tangkapan layar (screen capture) akreditasi perguruan tinggi dan/atau program studi pada saat tanggal kelulusan dari BAN-PT/PDDikti//LAM. Bagi pelamar lulusan perguruan tinggi luar negeri, wajib melampirkan surat penyetaraan ijazah dan konversi nilai IPK yang diterbitkan oleh kementerian yang membidangi pendidikan tinggi. Seluruh dokumen digabung dalam 1 (satu) dokumen (Scan berwarna).
  3. Scan berwarna Surat Lamaran dan Pernyataan yang dihasilkan dan diunduh dari laman SSCASN ditandatangani oleh pelamar menggunakan tanda tangan basah atau tanda tangan elektronik, serta dibubuhi meterai tempel atau meterai elektronik (e-meterai) Rp. 10.000,-;
  4. <b>Bukti predikat lulusan terbaik (cum laude)</b>; dan <b>Bukti akreditasi</b> perguruan tinggi <b>dan</b> program studi masing-masing <b>A/Unggul</b> pada saat tanggal kelulusan dari PDDikti/BAN-PT/LAM. Seluruh dokumen digabung dalam 1 (satu) file pdf.

**Daftar Lengkap Unit / Lokasi Penempatan (50 baris):**

| No | Unit Kerja / Lokasi Penempatan | Jenis Formasi | Kuota | Rentang Gaji |
|---:|---|---|---:|---|
| 1 | KEPOLISIAN NEGARA REPUBLIK INDONESIA \| POLDA NTT \| BID TIK POLDA NTT | UMUM | **2** | Rp 5.500.000 – Rp 7.500.000 |
| 2 | KEPOLISIAN NEGARA REPUBLIK INDONESIA \| POLDA PAPUA TENGAH \| BIDTIK POLDA PAPUA TENGAH | UMUM | **2** | Rp 5.500.000 – Rp 7.500.000 |
| 3 | KEPOLISIAN NEGARA REPUBLIK INDONESIA \| BARESKRIM POLRI \| PUSLABFOR BARESKRIM POLRI \| BIDFISKOMFOR PUSLABFOR BARESKRIM POLRI | UMUM | **1** | Rp 5.500.000 – Rp 7.500.000 |
| 4 | KEPOLISIAN NEGARA REPUBLIK INDONESIA \| KORBRIMOB POLRI \| RORENMINOPS KORBRIMOB POLRI \| BAGREN RORENMINOPS KORBRIMOB POLRI | UMUM | **1** | Rp 5.500.000 – Rp 7.500.000 |
| 5 | KEPOLISIAN NEGARA REPUBLIK INDONESIA \| KORTASTIPIDKOR POLRI \| BAGOPS KORTASTIPIDKOR POLRI | UMUM | **1** | Rp 5.500.000 – Rp 7.500.000 |
| 6 | KEPOLISIAN NEGARA REPUBLIK INDONESIA \| KORTASTIPIDKOR POLRI \| BAGWASBANTEK KORTASTIPIDKOR POLRI | UMUM | **1** | Rp 5.500.000 – Rp 7.500.000 |
| 7 | KEPOLISIAN NEGARA REPUBLIK INDONESIA \| KORTASTIPIDKOR POLRI \| DITP2A KORTASTIPIDKOR POLRI | UMUM | **1** | Rp 5.500.000 – Rp 7.500.000 |
| 8 | KEPOLISIAN NEGARA REPUBLIK INDONESIA \| POLDA ACEH \| BIDTIK POLDA ACEH | UMUM | **1** | Rp 5.500.000 – Rp 7.500.000 |
| 9 | KEPOLISIAN NEGARA REPUBLIK INDONESIA \| POLDA BALI \| BID TIK POLDA BALI | UMUM | **1** | Rp 5.500.000 – Rp 7.500.000 |
| 10 | KEPOLISIAN NEGARA REPUBLIK INDONESIA \| POLDA BENGKULU \| BIDHUMAS POLDA BENGKULU \| SUBBIDMULMED BIDHUMAS POLDA BENGKULU | UMUM | **1** | Rp 5.500.000 – Rp 7.500.000 |
| 11 | KEPOLISIAN NEGARA REPUBLIK INDONESIA \| POLDA BENGKULU \| BIDTIK POLDA BENGKULU \| SUBBIDTEKKOM BIDTIK POLDA BENGKULU | UMUM | **1** | Rp 5.500.000 – Rp 7.500.000 |
| 12 | KEPOLISIAN NEGARA REPUBLIK INDONESIA \| POLDA GORONTALO \| BIDTIK POLDA GORONTALO | UMUM | **1** | Rp 5.500.000 – Rp 7.500.000 |
| 13 | KEPOLISIAN NEGARA REPUBLIK INDONESIA \| POLDA GORONTALO \| ROSDM POLDA GORONTALO | UMUM | **1** | Rp 5.500.000 – Rp 7.500.000 |
| 14 | KEPOLISIAN NEGARA REPUBLIK INDONESIA \| POLDA JAMBI \| BIDHUMAS POLDA JAMBI \| SUBBIDMULMED BIDHUMAS POLDA JAMBI | UMUM | **1** | Rp 5.500.000 – Rp 7.500.000 |
| 15 | KEPOLISIAN NEGARA REPUBLIK INDONESIA \| POLDA JAMBI \| BIDTIK POLDA JAMBI \| SUBBIDTEKKOM BIDTIK POLDA JAMBI | UMUM | **1** | Rp 5.500.000 – Rp 7.500.000 |
| 16 | KEPOLISIAN NEGARA REPUBLIK INDONESIA \| POLDA KALBAR \| BIDKEU POLDA KALBAR | UMUM | **1** | Rp 5.500.000 – Rp 7.500.000 |
| 17 | KEPOLISIAN NEGARA REPUBLIK INDONESIA \| POLDA KALBAR \| BIDTIK POLDA KALBAR | UMUM | **1** | Rp 5.500.000 – Rp 7.500.000 |
| 18 | KEPOLISIAN NEGARA REPUBLIK INDONESIA \| POLDA KALSEL \| DITRESKRIMUM POLDA KALSEL | UMUM | **1** | Rp 5.500.000 – Rp 7.500.000 |
| 19 | KEPOLISIAN NEGARA REPUBLIK INDONESIA \| POLDA KALSEL \| ROSDM POLDA KALSEL | UMUM | **1** | Rp 5.500.000 – Rp 7.500.000 |
| 20 | KEPOLISIAN NEGARA REPUBLIK INDONESIA \| POLDA KALTENG \| BID TIK POLDA KALTENG | UMUM | **1** | Rp 5.500.000 – Rp 7.500.000 |
| 21 | KEPOLISIAN NEGARA REPUBLIK INDONESIA \| POLDA KALTENG \| ROLOG POLDA KALTENG | UMUM | **1** | Rp 5.500.000 – Rp 7.500.000 |
| 22 | KEPOLISIAN NEGARA REPUBLIK INDONESIA \| POLDA KALTENG \| ROOPS POLDA KALTENG | UMUM | **1** | Rp 5.500.000 – Rp 7.500.000 |
| 23 | KEPOLISIAN NEGARA REPUBLIK INDONESIA \| POLDA KALTENG \| ROSDM POLDA KALTENG | UMUM | **1** | Rp 5.500.000 – Rp 7.500.000 |
| 24 | KEPOLISIAN NEGARA REPUBLIK INDONESIA \| POLDA KEP. BABEL \| BIDHUMAS POLDA KEP. BABEL \| SUBBIDMULMED BIDHUMAS POLDA KEP. BABEL | UMUM | **1** | Rp 5.500.000 – Rp 7.500.000 |
| 25 | KEPOLISIAN NEGARA REPUBLIK INDONESIA \| POLDA KEP. BABEL \| BIDTIK POLDA KEP. BABEL \| SUBBIDTEKKOM BIDTIK POLDA KEP. BABEL | UMUM | **1** | Rp 5.500.000 – Rp 7.500.000 |
| 26 | KEPOLISIAN NEGARA REPUBLIK INDONESIA \| POLDA KEPRI \| BID TIK POLDA KEPRI \| SUBBIDTEKKOM BID TIK POLDA KEPRI | UMUM | **1** | Rp 5.500.000 – Rp 7.500.000 |
| 27 | KEPOLISIAN NEGARA REPUBLIK INDONESIA \| POLDA KEPRI \| BIDHUMAS POLDA KEPRI \| SUBBIDMULMED BIDHUMAS POLDA KEPRI | UMUM | **1** | Rp 5.500.000 – Rp 7.500.000 |
| 28 | KEPOLISIAN NEGARA REPUBLIK INDONESIA \| POLDA LAMPUNG \| BIDHUMAS POLDA LAMPUNG \| SUBBAGRENMIN BIDHUMAS POLDA LAMPUNG | UMUM | **1** | Rp 5.500.000 – Rp 7.500.000 |
| 29 | KEPOLISIAN NEGARA REPUBLIK INDONESIA \| POLDA LAMPUNG \| BIDTIK POLDA LAMPUNG | UMUM | **1** | Rp 5.500.000 – Rp 7.500.000 |
| 30 | KEPOLISIAN NEGARA REPUBLIK INDONESIA \| POLDA MALUKU \| BID TIK POLDA MALUKU | UMUM | **1** | Rp 5.500.000 – Rp 7.500.000 |
| 31 | KEPOLISIAN NEGARA REPUBLIK INDONESIA \| POLDA MALUT \| BIDTIK POLDA MALUT | UMUM | **1** | Rp 5.500.000 – Rp 7.500.000 |
| 32 | KEPOLISIAN NEGARA REPUBLIK INDONESIA \| POLDA MALUT \| ROOPS POLDA MALUT | UMUM | **1** | Rp 5.500.000 – Rp 7.500.000 |
| 33 | KEPOLISIAN NEGARA REPUBLIK INDONESIA \| POLDA MALUT \| ROSDM POLDA MALUT | UMUM | **1** | Rp 5.500.000 – Rp 7.500.000 |
| 34 | KEPOLISIAN NEGARA REPUBLIK INDONESIA \| POLDA MALUT \| SPN POLDA MALUT | UMUM | **1** | Rp 5.500.000 – Rp 7.500.000 |
| 35 | KEPOLISIAN NEGARA REPUBLIK INDONESIA \| POLDA NTB \| BID TIK POLDA NTB | UMUM | **1** | Rp 5.500.000 – Rp 7.500.000 |
| 36 | KEPOLISIAN NEGARA REPUBLIK INDONESIA \| POLDA NTT \| BIDHUMAS POLDA NTT | UMUM | **1** | Rp 5.500.000 – Rp 7.500.000 |
| 37 | KEPOLISIAN NEGARA REPUBLIK INDONESIA \| POLDA NTT \| ROSDM POLDA NTT | UMUM | **1** | Rp 5.500.000 – Rp 7.500.000 |
| 38 | KEPOLISIAN NEGARA REPUBLIK INDONESIA \| POLDA RIAU \| POLRES BENGKALIS POLDA RIAU \| BAG SDM POLRES BENGKALIS POLDA RIAU | UMUM | **1** | Rp 5.500.000 – Rp 7.500.000 |
| 39 | KEPOLISIAN NEGARA REPUBLIK INDONESIA \| POLDA RIAU \| POLRES KEPULAUAN MERANTI POLDA RIAU \| BAG SDM POLRES KEPULAUAN MERANTI POLDA RIAU | UMUM | **1** | Rp 5.500.000 – Rp 7.500.000 |
| 40 | KEPOLISIAN NEGARA REPUBLIK INDONESIA \| POLDA RIAU \| POLRES ROKAN HILIR POLDA RIAU \| BAG SDM POLRES ROKAN HILIR POLDA RIAU | UMUM | **1** | Rp 5.500.000 – Rp 7.500.000 |
| 41 | KEPOLISIAN NEGARA REPUBLIK INDONESIA \| POLDA SULBAR \| BIDTIK POLDA SULBAR | UMUM | **1** | Rp 5.500.000 – Rp 7.500.000 |
| 42 | KEPOLISIAN NEGARA REPUBLIK INDONESIA \| POLDA SULSEL \| BID TIK POLDA SULSEL | UMUM | **1** | Rp 5.500.000 – Rp 7.500.000 |
| 43 | KEPOLISIAN NEGARA REPUBLIK INDONESIA \| POLDA SULUT \| BIDHUMAS POLDA SULUT | UMUM | **1** | Rp 5.500.000 – Rp 7.500.000 |
| 44 | KEPOLISIAN NEGARA REPUBLIK INDONESIA \| POLDA SULUT \| BIDTIK POLDA SULUT | UMUM | **1** | Rp 5.500.000 – Rp 7.500.000 |
| 45 | KEPOLISIAN NEGARA REPUBLIK INDONESIA \| PUSDOKKES POLRI \| RUMKIT BHAYANGKARA TK I PUSDOKKES POLRI | UMUM | **1** | Rp 5.500.000 – Rp 7.500.000 |
| 46 | KEPOLISIAN NEGARA REPUBLIK INDONESIA \| PUSJARAH POLRI \| SET PUSJARAH POLRI \| SUBBAGREN SET PUSJARAH POLRI | UMUM | **1** | Rp 5.500.000 – Rp 7.500.000 |
| 47 | KEPOLISIAN NEGARA REPUBLIK INDONESIA \| SETUM POLRI \| SUBBAGTAKAH SETUM POLRI | UMUM | **1** | Rp 5.500.000 – Rp 7.500.000 |
| 48 | KEPOLISIAN NEGARA REPUBLIK INDONESIA \| STAMAOPS POLRI \| RORENMIN STAMAOPS POLRI \| BAGREN RORENMIN STAMAOPS POLRI | UMUM | **1** | Rp 5.500.000 – Rp 7.500.000 |
| 49 | KEPOLISIAN NEGARA REPUBLIK INDONESIA \| STAMAOPS POLRI \| RORENMIN STAMAOPS POLRI \| BAGSUMDA RORENMIN STAMAOPS POLRI | UMUM | **1** | Rp 5.500.000 – Rp 7.500.000 |
| 50 | KEPOLISIAN NEGARA REPUBLIK INDONESIA \| KORBRIMOB POLRI \| RORENMINOPS KORBRIMOB POLRI \| BAGREN RORENMINOPS KORBRIMOB POLRI | LULUSAN TERBAIK | **1** | Rp 5.500.000 – Rp 7.500.000 |

#### 2.2.3. Kementerian Kehutanan — Pranata Hubungan Masyarakat Ahli Pertama (41 Kuota)

- **Rentang Penghasilan (SSCASN):** Rp 2.785.700 s.d. Rp 8.000.000
- **Batas Usia:** 18 – 35 tahun
- **Uraian Tugas (*Jobdesc*):** Melakukan kegiatan pelayanan informasi dan kehumasan, meliputi perencanaan, pelayanan informasi dan kehumasan, hubungan eksternal dan internal, audit komunikasi kehumasan serta pengembangan pelayanan informasi dan kehumasan sesuai peraturan perundangan yang berlaku untuk meningkatkan hubungan yang harmonis antar lembaga yang ada dalam masyarakat dan antara satuan kerja/unit organisasi di lingkungan instansi pemerintah.
- **Seluruh Prodi Pesaing (101 prodi):** `D-IV ADMINISTRASI PEMERINTAHAN DAERAH`, `D-IV DESAIN GRAFIS`, `D-IV DESAIN KOMUNIKASI VISUAL`, `D-IV DESAIN MEDIA`, `D-IV HUBUNGAN MASYARAKAT`, `D-IV KOMUNIKASI MASSA`, `D-IV MANAJEMEN INFORMASI DAN KOMUNIKASI`, `D-IV MANAJEMEN PRODUKSI BERITA`, `D-IV MANAJEMEN PRODUKSI SIARAN`, `D-IV NAUTIKA`, `D-IV TEKNIK INFORMATIKA`, `D-IV TEKNOLOGI REKAYASA KOMPUTER`, `D-IV TEKNOLOGI REKAYASA KOMPUTER GRAFIS`, `D-IV TEKNOLOGI REKAYASA PERANGKAT LUNAK`, `S-1 ADMINISTRASI BISNIS`, `S-1 ADMINISTRASI PUBLIK`, `S-1 AGROTEKNOLOGI`, `S-1 BAHASA ARAB`, `S-1 BAHASA DAN KEBUDAYAAN ARAB`, `S-1 BAHASA DAN KEBUDAYAAN INDONESIA`, `S-1 BAHASA DAN KEBUDAYAAN INGGRIS`, `S-1 BAHASA INGGRIS`, `S-1 BAHASA PERANCIS`, `S-1 BIMBINGAN DAN KONSELING`, `S-1 BIOLOGI`, `S-1 DESAIN KOMUNIKASI VISUAL`, `S-1 EKONOMI`, `S-1 EKONOMI PEMBANGUNAN`, `S-1 EKONOMI SYARIAH`, `S-1 FILM`, `S-1 FILM DAN TELEVISI`, `S-1 FILSAFAT`, `S-1 GEOGRAFI`, `S-1 HUBUNGAN MASYARAKAT`, `S-1 HUKUM`, `S-1 ILMU KELAUTAN`, `S-1 ILMU KOMPUTER`, `S-1 ILMU KOMUNIKASI`, `S-1 ILMU LINGKUNGAN`, `S-1 ILMU PEMERINTAHAN`, `S-1 ILMU PERTANIAN`, `S-1 ILMU POLITIK`, `S-1 ILMU TANAH`, `S-1 JURNALISTIK`, `S-1 KEHUTANAN`, `S-1 KEPERAWATAN`, `S-1 KESEHATAN MASYARAKAT`, `S-1 KIMIA`, `S-1 KOMUNIKASI DAN PENGEMBANGAN MASYARAKAT`, `S-1 KOMUNIKASI DAN PENYIARAN ISLAM`, `S-1 KOMUNIKASI MASSA`, `S-1 KOMUNIKASI PEMBANGUNAN`, `S-1 KOMUNIKASI PENYIARAN ISLAM`, `S-1 MANAJEMEN`, `S-1 MANAJEMEN HUTAN`, `S-1 MANAJEMEN KOMUNIKASI`, `S-1 MANAJEMEN PENDIDIKAN`, `S-1 MATEMATIKA`, `S-1 PENDIDIKAN AGAMA ISLAM`, `S-1 PENDIDIKAN BAHASA ARAB`, `S-1 PENDIDIKAN BAHASA DAN SASTRA INDONESIA`, `S-1 PENDIDIKAN BAHASA INDONESIA`, `S-1 PENDIDIKAN BAHASA INGGRIS`, `S-1 PENDIDIKAN BAHASA JEPANG`, `S-1 PENDIDIKAN GURU PENDIDIKAN ANAK USIA DINI`, `S-1 PENDIDIKAN GURU SEKOLAH DASAR`, `S-1 PENDIDIKAN INFORMATIKA`, `S-1 PENDIDIKAN JASMANI`, `S-1 PENDIDIKAN JASMANI SD`, `S-1 PENDIDIKAN KEAGAMAAN BUDDHA`, `S-1 PENDIDIKAN KEAGAMAAN HINDU`, `S-1 PENDIDIKAN KEAGAMAAN KATOLIK`, `S-1 PENDIDIKAN KEAGAMAAN KRISTEN`, `S-1 PENDIDIKAN KIMIA`, `S-1 PENDIDIKAN KOMPUTER`, `S-1 PENYULUHAN PERTANIAN`, `S-1 PERIKLANAN`, `S-1 PETERNAKAN`, `S-1 PSIKOLOGI`, `S-1 REKAYASA KIMIA`, `S-1 REKAYASA KOMPUTER`, `S-1 REKAYASA PERANGKAT LUNAK`, `S-1 REKAYASA PERTANIAN`, `S-1 REKAYASA SISTEM KOMPUTER`, `S-1 REKAYASA TELEKOMUNIKASI`, `S-1 SASTRA INDONESIA`, `S-1 SASTRA INGGRIS`, `S-1 SASTRA PERANCIS`, `S-1 SEJARAH`, `S-1 SISTEM DAN TEKNOLOGI INFORMASI`, `S-1 SISTEM INFORMASI`, `S-1 SOSIOLOGI`, `S-1 STATISTIKA`, `S-1 STUDI PERBANDINGAN AGAMA`, `S-1 TEKNIK ELEKTRO`, `S-1 TEKNIK INDUSTRI`, `S-1 TEKNIK LINGKUNGAN`, `S-1 TEKNIK MESIN`, `S-1 TEKNIK SIPIL`, `S-1 TEKNIK TELEKOMUNIKASI`, `S-1 TEKNOLOGI PENDIDIKAN`
- **Persyaratan Unggah Dokumen (SSCASN):**
  1. Transkrip nilai asli (bukan hasil legalisir) yang memuat informasi Indeks Prestasi Kumulatif (IPK) atau nilai bagi lulusan SMA/sederajat. Bagi pelamar lulusan perguruan tinggi dalam negeri, wajib melampirkan sertifikat atau tangkapan layar (screen capture) akreditasi perguruan tinggi dan/atau program studi pada saat tanggal kelulusan dari BAN-PT/PDDikti//LAM. Bagi pelamar lulusan perguruan tinggi luar negeri, wajib melampirkan surat penyetaraan ijazah dan konversi nilai IPK yang diterbitkan oleh kementerian yang membidangi pendidikan tinggi. Seluruh dokumen digabung dalam 1 (satu) dokumen (Scan berwarna).
  2. Scan berwarna Surat Lamaran dan Pernyataan yang dihasilkan dan diunduh dari laman SSCASN ditandatangani oleh pelamar menggunakan tanda tangan basah atau tanda tangan elektronik, serta dibubuhi meterai tempel atau meterai elektronik (e-meterai) Rp. 10.000,-;
  3. Akta Kelahiran atau Surat Keterangan Lahir.
  4. Surat keterangan dari Kepala Desa/Kepala Suku yang menyatakan bahwa Pelamar asli Papua.

**Daftar Lengkap Unit / Lokasi Penempatan (30 baris):**

| No | Unit Kerja / Lokasi Penempatan | Jenis Formasi | Kuota | Rentang Gaji |
|---:|---|---|---:|---|
| 1 | Kementerian Kehutanan \| Sekretariat Jenderal \| Biro Hubungan Masyarakat dan Kerja Sama Luar Negeri \| Bagian Pelayanan dan Penyajian Informasi Publik | UMUM | **4** | Rp 2.785.700 – Rp 8.000.000 |
| 2 | Kementerian Kehutanan \| Direktorat Jenderal Konservasi Sumber Daya Alam dan Ekosistem \| Balai Taman Nasional Gunung Palung \| Subbagian Tata Usaha | UMUM | **2** | Rp 2.785.700 – Rp 8.000.000 |
| 3 | Kementerian Kehutanan \| Direktorat Jenderal Konservasi Sumber Daya Alam dan Ekosistem \| Balai Taman Nasional Kelimutu \| Subbagian Tata Usaha | UMUM | **2** | Rp 2.785.700 – Rp 8.000.000 |
| 4 | Kementerian Kehutanan \| Direktorat Jenderal Konservasi Sumber Daya Alam dan Ekosistem \| Balai Taman Nasional Tesso Nilo \| Subbagian Tata Usaha | UMUM | **2** | Rp 2.785.700 – Rp 8.000.000 |
| 5 | Kementerian Kehutanan \| Direktorat Jenderal Konservasi Sumber Daya Alam dan Ekosistem \| Sekretariat Direktorat Jenderal Konservasi Sumber Daya Alam dan Ekosistem \| Bagian Program, Evaluasi, Hukum, dan Kerja Sama Teknik | UMUM | **2** | Rp 2.785.700 – Rp 8.000.000 |
| 6 | Kementerian Kehutanan \| Direktorat Jenderal Pengelolaan Daerah Aliran Sungai dan Rehabilitasi Hutan \| Balai Pengelolaan Daerah Aliran Sungai Bone Limboto \| Subbagian Tata Usaha | UMUM | **2** | Rp 2.785.700 – Rp 8.000.000 |
| 7 | Kementerian Kehutanan \| Direktorat Jenderal Pengelolaan Daerah Aliran Sungai dan Rehabilitasi Hutan \| Balai Pengelolaan Daerah Aliran Sungai Ketahun \| Subbagian Tata Usaha | UMUM | **2** | Rp 2.785.700 – Rp 8.000.000 |
| 8 | Kementerian Kehutanan \| Direktorat Jenderal Pengelolaan Daerah Aliran Sungai dan Rehabilitasi Hutan \| Sekretariat Direktorat Jenderal Pengelolaan Daerah Aliran Sungai dan Rehabilitasi Hutan \| Bagian Program, Evaluasi, Hukum, dan Kerja Sama Teknik | UMUM | **2** | Rp 2.785.700 – Rp 8.000.000 |
| 9 | Kementerian Kehutanan \| Sekretariat Jenderal \| Biro Umum \| Bagian Tata Usaha Pimpinan | UMUM | **2** | Rp 2.785.700 – Rp 8.000.000 |
| 10 | Kementerian Kehutanan \| Badan Penyuluhan dan Pengembangan Sumber Daya Manusia \| Sekolah Menengah Kejuruan Kehutanan Negeri Samarinda \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 11 | Kementerian Kehutanan \| Direktorat Jenderal Konservasi Sumber Daya Alam dan Ekosistem \| Balai Besar Taman Nasional Bromo Tengger Semeru \| Bagian Tata Usaha | UMUM | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 12 | Kementerian Kehutanan \| Direktorat Jenderal Konservasi Sumber Daya Alam dan Ekosistem \| Balai Besar Taman Nasional Gunung Leuser \| Bagian Tata Usaha | UMUM | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 13 | Kementerian Kehutanan \| Direktorat Jenderal Konservasi Sumber Daya Alam dan Ekosistem \| Balai Konservasi Sumber Daya Alam Bengkulu \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 14 | Kementerian Kehutanan \| Direktorat Jenderal Konservasi Sumber Daya Alam dan Ekosistem \| Balai Konservasi Sumber Daya Alam Yogyakarta \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 15 | Kementerian Kehutanan \| Direktorat Jenderal Konservasi Sumber Daya Alam dan Ekosistem \| Balai Taman Nasional Gunung Rinjani \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 16 | Kementerian Kehutanan \| Direktorat Jenderal Konservasi Sumber Daya Alam dan Ekosistem \| Balai Taman Nasional Kutai \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 17 | Kementerian Kehutanan \| Direktorat Jenderal Konservasi Sumber Daya Alam dan Ekosistem \| Balai Taman Nasional Meru Betiri \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 18 | Kementerian Kehutanan \| Direktorat Jenderal Konservasi Sumber Daya Alam dan Ekosistem \| Balai Taman Nasional Wasur \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 19 | Kementerian Kehutanan \| Direktorat Jenderal Konservasi Sumber Daya Alam dan Ekosistem \| Sekretariat Direktorat Jenderal Konservasi Sumber Daya Alam dan Ekosistem \| Bagian Keuangan, Sumber Daya Manusia, Organisasi, dan Tata Laksana | UMUM | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 20 | Kementerian Kehutanan \| Direktorat Jenderal Pengelolaan Daerah Aliran Sungai dan Rehabilitasi Hutan \| Balai Pengelolaan Daerah Aliran Sungai Barito \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 21 | Kementerian Kehutanan \| Direktorat Jenderal Pengelolaan Daerah Aliran Sungai dan Rehabilitasi Hutan \| Balai Pengelolaan Daerah Aliran Sungai Krueng Aceh \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 22 | Kementerian Kehutanan \| Direktorat Jenderal Pengelolaan Hutan Lestari \| Balai Pengelolaan Hutan Lestari Wilayah XVIII \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 23 | Kementerian Kehutanan \| Direktorat Jenderal Pengelolaan Hutan Lestari \| Sekretariat Direktorat Jenderal Pengelolaan Hutan Lestari \| Bagian Program, Evaluasi, Hukum, dan Kerja Sama Teknik | UMUM | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 24 | Kementerian Kehutanan \| Direktorat Jenderal Perhutanan Sosial \| Sekretariat Direktorat Jenderal Perhutanan Sosial \| Bagian Program, Evaluasi, Hukum, dan Kerja Sama Teknik | UMUM | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 25 | Kementerian Kehutanan \| Direktorat Jenderal Planologi Kehutanan \| Balai Pemantapan Kawasan Hutan Wilayah V \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 26 | Kementerian Kehutanan \| Inspektorat Jenderal \| Sekretariat Inspektorat Jenderal \| Bagian Umum dan Kepatuhan Internal | UMUM | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 27 | Kementerian Kehutanan \| Pusat Data dan Informasi \| Bidang Pengelolaan Data dan Informasi | UMUM | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 28 | Kementerian Kehutanan \| Sekretariat Jenderal \| Biro Hukum \| Bagian Advokasi dan Peraturan Perundang-Undangan | UMUM | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 29 | Kementerian Kehutanan \| Sekretariat Jenderal \| Biro Perencanaan \| Bagian Rencana, Program dan Anggaran | UMUM | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 30 | Kementerian Kehutanan \| Direktorat Jenderal Konservasi Sumber Daya Alam dan Ekosistem \| Balai Taman Nasional Wasur \| Subbagian Tata Usaha | PUTRA/PUTRI PAPUA | **1** | Rp 2.785.700 – Rp 8.000.000 |

#### 2.2.4. Badan Gizi Nasional — Pranata Komputer Ahli Pertama (26 Kuota)

- **Rentang Penghasilan (SSCASN):** Rp 6.903.680 s.d. Rp 8.734.850
- **Batas Usia:** 18 – 35 tahun
- **Uraian Tugas (*Jobdesc*):** Melaksanakan kegiatan teknologi informasi berbasis komputer yang meliputi tata kelola dan tata laksana teknologi informasi, infrastruktur teknologi informasi, serta sistem informasi dan multimedia di lingkungan Badan Gizi Nasional sesuai uraian kegiatan jenjang Ahli Pertama.
- **Seluruh Prodi Pesaing (9 prodi):** `D-IV INFORMATIKA`, `D-IV TEKNIK KOMPUTER`, `D-IV TEKNOLOGI INFORMASI`, `D-IV TEKNOLOGI REKAYASA PERANGKAT LUNAK`, `S-1 ILMU KOMPUTER`, `S-1 INFORMATIKA`, `S-1 SISTEM INFORMASI`, `S-1 TEKNIK KOMPUTER`, `S-1 TEKNOLOGI INFORMASI`
- **Persyaratan Unggah Dokumen (SSCASN):**
  1. Surat Pernyataan Kesediaan Penempatan
  2. Transkrip nilai asli (bukan hasil legalisir) yang memuat informasi Indeks Prestasi Kumulatif (IPK) atau nilai bagi lulusan SMA/sederajat. Bagi pelamar lulusan perguruan tinggi dalam negeri, wajib melampirkan sertifikat atau tangkapan layar (screen capture) akreditasi perguruan tinggi dan/atau program studi pada saat tanggal kelulusan dari BAN-PT/PDDikti//LAM. Bagi pelamar lulusan perguruan tinggi luar negeri, wajib melampirkan surat penyetaraan ijazah dan konversi nilai IPK yang diterbitkan oleh kementerian yang membidangi pendidikan tinggi. Seluruh dokumen digabung dalam 1 (satu) dokumen (Scan berwarna).
  3. Scan berwarna Surat Lamaran dan Pernyataan yang dihasilkan dan diunduh dari laman SSCASN ditandatangani oleh pelamar menggunakan tanda tangan basah atau tanda tangan elektronik, serta dibubuhi meterai tempel atau meterai elektronik (e-meterai) Rp. 10.000,-;

**Daftar Lengkap Unit / Lokasi Penempatan (3 baris):**

| No | Unit Kerja / Lokasi Penempatan | Jenis Formasi | Kuota | Rentang Gaji |
|---:|---|---|---:|---|
| 1 | Badan Gizi Nasional \| Pusat Data dan Sistem Informasi | UMUM | **18** | Rp 6.903.680 – Rp 8.734.850 |
| 2 | Badan Gizi Nasional \| Sekretariat Utama \| Biro Manajemen Kinerja | UMUM | **4** | Rp 6.903.680 – Rp 8.734.850 |
| 3 | Badan Gizi Nasional \| Sekretariat Utama \| Biro Sumber Daya Manusia dan Organisasi | UMUM | **4** | Rp 6.903.680 – Rp 8.734.850 |

#### 2.2.5. Kementerian Kehutanan — Pranata Komputer Ahli Pertama (15 Kuota)

- **Rentang Penghasilan (SSCASN):** Rp 2.785.700 s.d. Rp 8.000.000
- **Batas Usia:** 18 – 35 tahun
- **Uraian Tugas (*Jobdesc*):** Melaksanakan kegiatan teknologi informasi berbasis komputer yang meliputi tata kelola dan tata laksana teknologi informasi, infrastruktur teknologi informasi, serta sistem informasi dan multimedia sesuai dengan peraturan perundangan yang berlaku untuk mewujudkan ketersediaan data yang handal dan dapat dipercaya serta terinformasikan secara efektif dan efisien melalui teknologi terkini.
- **Seluruh Prodi Pesaing (28 prodi):** `D-IV KEAMANAN SISTEM INFORMASI`, `D-IV KEAMANAN SISTEM INFORMASI KEIMIGRASIAN`, `D-IV KECERDASAN BUATAN DAN ROBOTIK`, `D-IV PENGINDERAAN JAUH DAN SISTEM INFORMASI GEOGRAFIS`, `D-IV REKAYASA KEAMANAN SIBER`, `D-IV SISTEM INFORMASI INDUSTRI OTOMOTIF`, `D-IV SISTEM INFORMASI KOTA CERDAS`, `D-IV SISTEM SIBER-FISIK`, `D-IV TEKNIK INFORMATIKA`, `D-IV TEKNOLOGI PERMAINAN`, `D-IV TEKNOLOGI REKAYASA KOMPUTER GRAFIS`, `D-IV TEKNOLOGI REKAYASA MULTIMEDIA`, `D-IV TEKNOLOGI REKAYASA MULTIMEDIA GRAFIS`, `D-IV TEKNOLOGI REKAYASA PERANGKAT LUNAK`, `S-1 ILMU INFORMATIKA`, `S-1 ILMU KOMPUTASI`, `S-1 ILMU KOMPUTER`, `S-1 REKAYASA ELEKTRO`, `S-1 REKAYASA KOMPUTER`, `S-1 REKAYASA PERANGKAT LUNAK`, `S-1 REKAYASA SISTEM KOMPUTER`, `S-1 SAINS KOMPUTASI`, `S-1 SISTEM DAN TEKNOLOGI INFORMASI`, `S-1 SISTEM INFORMASI`, `S-1 TEKNIK ELEKTRO`, `S-1 TEKNIK INFORMATIKA`, `S-1 TEKNIK KOMPUTER`, `S-1 TEKNOLOGI INFORMASI`
- **Persyaratan Unggah Dokumen (SSCASN):**
  1. Transkrip nilai asli (bukan hasil legalisir) yang memuat informasi Indeks Prestasi Kumulatif (IPK) atau nilai bagi lulusan SMA/sederajat. Bagi pelamar lulusan perguruan tinggi dalam negeri, wajib melampirkan sertifikat atau tangkapan layar (screen capture) akreditasi perguruan tinggi dan/atau program studi pada saat tanggal kelulusan dari BAN-PT/PDDikti//LAM. Bagi pelamar lulusan perguruan tinggi luar negeri, wajib melampirkan surat penyetaraan ijazah dan konversi nilai IPK yang diterbitkan oleh kementerian yang membidangi pendidikan tinggi. Seluruh dokumen digabung dalam 1 (satu) dokumen (Scan berwarna).
  2. Scan berwarna Surat Lamaran dan Pernyataan yang dihasilkan dan diunduh dari laman SSCASN ditandatangani oleh pelamar menggunakan tanda tangan basah atau tanda tangan elektronik, serta dibubuhi meterai tempel atau meterai elektronik (e-meterai) Rp. 10.000,-;

**Daftar Lengkap Unit / Lokasi Penempatan (14 baris):**

| No | Unit Kerja / Lokasi Penempatan | Jenis Formasi | Kuota | Rentang Gaji |
|---:|---|---|---:|---|
| 1 | Kementerian Kehutanan \| Pusat Data dan Informasi \| Bidang Pengelolaan Teknologi Informasi dan Komunikasi | UMUM | **2** | Rp 2.785.700 – Rp 8.000.000 |
| 2 | Kementerian Kehutanan \| Badan Penyuluhan dan Pengembangan Sumber Daya Manusia \| Sekretariat Badan Penyuluhan dan Pengembangan Sumber Daya Manusia \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 3 | Kementerian Kehutanan \| Direktorat Jenderal Konservasi Sumber Daya Alam dan Ekosistem \| Sekretariat Direktorat Jenderal Konservasi Sumber Daya Alam dan Ekosistem \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 4 | Kementerian Kehutanan \| Direktorat Jenderal Penegakan Hukum Kehutanan \| Sekretariat Direktorat Jenderal Penegakan Hukum Kehutanan \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 5 | Kementerian Kehutanan \| Direktorat Jenderal Pengelolaan Daerah Aliran Sungai dan Rehabilitasi Hutan \| Sekretariat Direktorat Jenderal Pengelolaan Daerah Aliran Sungai dan Rehabilitasi Hutan \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 6 | Kementerian Kehutanan \| Direktorat Jenderal Pengelolaan Hutan Lestari \| Sekretariat Direktorat Jenderal Pengelolaan Hutan Lestari \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 7 | Kementerian Kehutanan \| Direktorat Jenderal Perhutanan Sosial \| Sekretariat Direktorat Jenderal Perhutanan Sosial \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 8 | Kementerian Kehutanan \| Direktorat Jenderal Planologi Kehutanan \| Sekretariat Direktorat Jenderal Planologi Kehutanan \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 9 | Kementerian Kehutanan \| Inspektorat Jenderal \| Sekretariat Inspektorat Jenderal \| Subbagian Tata Usaha | UMUM | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 10 | Kementerian Kehutanan \| Sekretariat Jenderal \| Biro Sumber Daya Manusia dan Organisasi \| Bagian Administrasi Sumber Daya Manusia | UMUM | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 11 | Kementerian Kehutanan \| Direktorat Jenderal Penegakan Hukum Kehutanan \| Sekretariat Direktorat Jenderal Penegakan Hukum Kehutanan \| Subbagian Tata Usaha | PENYANDANG DISABILITAS | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 12 | Kementerian Kehutanan \| Direktorat Jenderal Pengelolaan Daerah Aliran Sungai dan Rehabilitasi Hutan \| Sekretariat Direktorat Jenderal Pengelolaan Daerah Aliran Sungai dan Rehabilitasi Hutan \| Subbagian Tata Usaha | PENYANDANG DISABILITAS | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 13 | Kementerian Kehutanan \| Direktorat Jenderal Pengelolaan Hutan Lestari \| Sekretariat Direktorat Jenderal Pengelolaan Hutan Lestari \| Subbagian Tata Usaha | PENYANDANG DISABILITAS | **1** | Rp 2.785.700 – Rp 8.000.000 |
| 14 | Kementerian Kehutanan \| Inspektorat Jenderal \| Sekretariat Inspektorat Jenderal \| Subbagian Tata Usaha | PENYANDANG DISABILITAS | **1** | Rp 2.785.700 – Rp 8.000.000 |

#### 2.2.6. Kementerian Kelautan dan Perikanan — Perencana Ahli Pertama (2 Kuota)

- **Rentang Penghasilan (SSCASN):** Rp 8.000.000 s.d. Rp 8.500.000
- **Batas Usia:** 18 – 35 tahun
- **Uraian Tugas (*Jobdesc*):** Menyiapkan data dan dokumen pendukung lain untuk penyusunan dokumen dan evaluasi pelaksanaan rencana pembangunan tahunan
- **Seluruh Prodi Pesaing (4 prodi):** `D-IV TEKNOLOGI REKAYASA PERANGKAT LUNAK`, `S-1 ILMU KELAUTAN`, `S-1 PERENCANAAN WILAYAH DAN KOTA`, `S-1 TEKNIK GEODESI DAN GEOMATIKA`
- **Persyaratan Unggah Dokumen (SSCASN):**
  1. Transkrip nilai asli (bukan hasil legalisir) yang memuat informasi Indeks Prestasi Kumulatif (IPK) atau nilai bagi lulusan SMA/sederajat. Bagi pelamar lulusan perguruan tinggi dalam negeri, wajib melampirkan sertifikat atau tangkapan layar (screen capture) akreditasi perguruan tinggi dan/atau program studi pada saat tanggal kelulusan dari BAN-PT/PDDikti//LAM. Bagi pelamar lulusan perguruan tinggi luar negeri, wajib melampirkan surat penyetaraan ijazah dan konversi nilai IPK yang diterbitkan oleh kementerian yang membidangi pendidikan tinggi. Seluruh dokumen digabung dalam 1 (satu) dokumen (Scan berwarna).
  2. Scan berwarna Surat Lamaran dan Pernyataan yang dihasilkan dan diunduh dari laman SSCASN ditandatangani oleh pelamar menggunakan tanda tangan basah atau tanda tangan elektronik, serta dibubuhi meterai tempel atau meterai elektronik (e-meterai) Rp. 10.000,-;

**Daftar Lengkap Unit / Lokasi Penempatan (1 baris):**

| No | Unit Kerja / Lokasi Penempatan | Jenis Formasi | Kuota | Rentang Gaji |
|---:|---|---|---:|---|
| 1 | Kementerian Kelautan dan Perikanan \| SEKRETARIAT JENDERAL \| BIRO PERENCANAAN | UMUM | **2** | Rp 8.000.000 – Rp 8.500.000 |

#### 2.2.7. Kementerian Kependudukan Dan Pembangunan Keluarga/Badan Kependudukan Dan Keluarga Berencana Nasional — Pranata Komputer Ahli Pertama (1 Kuota)

- **Rentang Penghasilan (SSCASN):** Rp 2.785.700 s.d. Rp 9.024.448
- **Batas Usia:** 18 – 35 tahun
- **Uraian Tugas (*Jobdesc*):** Melaksanakan kegiatan teknologi informasi berbasis komputer yang meliputi tata kelola dan tata laksana teknologi informasi, infrastruktur teknologi informasi, serta sistem informasi dan multimedia.
- **Seluruh Prodi Pesaing (24 prodi):** `D-IV KEAMANAN SISTEM INFORMASI`, `D-IV KECERDASAN BUATAN DAN ROBOTIK`, `D-IV PENGINDERAAN JAUH DAN SISTEM INFORMASI GEOGRAFIS`, `D-IV REKAYASA KEAMANAN SIBER`, `D-IV SISTEM INFORMASI`, `D-IV SISTEM SIBER-FISIK`, `D-IV TEKNIK INFORMATIKA`, `D-IV TEKNIK KOMPUTER`, `D-IV TEKNOLOGI REKAYASA KOMPUTER GRAFIS`, `D-IV TEKNOLOGI REKAYASA MULTIMEDIA`, `D-IV TEKNOLOGI REKAYASA MULTIMEDIA GRAFIS`, `D-IV TEKNOLOGI REKAYASA PERANGKAT LUNAK`, `S-1 ILMU INFORMATIKA`, `S-1 ILMU KOMPUTASI`, `S-1 ILMU KOMPUTER`, `S-1 REKAYASA KOMPUTER`, `S-1 REKAYASA PERANGKAT LUNAK`, `S-1 REKAYASA SISTEM KOMPUTER`, `S-1 SAINS KOMPUTASI`, `S-1 SISTEM DAN TEKNOLOGI INFORMASI`, `S-1 SISTEM INFORMASI`, `S-1 TEKNIK INFORMATIKA`, `S-1 TEKNIK KOMPUTER`, `S-1 TEKNOLOGI INFORMASI`
- **Persyaratan Unggah Dokumen (SSCASN):**
  1. Sertifikat TOEFL (ITP atau prediction) paling rendah 450 atau skor IELTS paling rendah 5.0 yang diperoleh dalam 2 (dua) tahun terakhir, dikecualikan bagi pelamar kebutuhan khusus putra/putri Papua
  2. Transkrip nilai asli (bukan hasil legalisir) yang memuat informasi Indeks Prestasi Kumulatif (IPK) atau nilai bagi lulusan SMA/sederajat. Bagi pelamar lulusan perguruan tinggi dalam negeri, wajib melampirkan sertifikat atau tangkapan layar (screen capture) akreditasi perguruan tinggi dan/atau program studi pada saat tanggal kelulusan dari BAN-PT/PDDikti//LAM. Bagi pelamar lulusan perguruan tinggi luar negeri, wajib melampirkan surat penyetaraan ijazah dan konversi nilai IPK yang diterbitkan oleh kementerian yang membidangi pendidikan tinggi. Seluruh dokumen digabung dalam 1 (satu) dokumen (Scan berwarna).
  3. Scan berwarna Surat Lamaran dan Pernyataan yang dihasilkan dan diunduh dari laman SSCASN ditandatangani oleh pelamar menggunakan tanda tangan basah atau tanda tangan elektronik, serta dibubuhi meterai tempel atau meterai elektronik (e-meterai) Rp. 10.000,-;

**Daftar Lengkap Unit / Lokasi Penempatan (1 baris):**

| No | Unit Kerja / Lokasi Penempatan | Jenis Formasi | Kuota | Rentang Gaji |
|---:|---|---|---:|---|
| 1 | Kementerian Kependudukan dan Pembangunan Keluarga/Badan Kependudukan dan Keluarga Berencana Nasional \| Perwakilan BKKBN Provinsi Banten | UMUM | **1** | Rp 2.785.700 – Rp 9.024.448 |

#### 2.2.8. Kementerian Pertanian — Pranata Komputer Ahli Pertama (1 Kuota)

- **Rentang Penghasilan (SSCASN):** Rp 2.785.700 s.d. Rp 7.380.850
- **Batas Usia:** 18 – 35 tahun
- **Uraian Tugas (*Jobdesc*):** Menganalisis kebutuhan sistem informasi dan menyusun rancangan solusi teknologi informasi sesuai proses bisnis unit kerja. Mengembangkan, menguji, dan memelihara aplikasi, basis data, serta integrasi sistem informasi. Melaksanakan analisis kebutuhan keamanan, kualitas data, dan kinerja sistem serta menangani permasalahan teknis. Menyusun dokumentasi pengembangan, panduan pengguna, dan laporan pengelolaan sistem informasi.
- **Seluruh Prodi Pesaing (10 prodi):** `D-IV ILMU KOMPUTER`, `D-IV SISTEM INFORMASI`, `D-IV TEKNIK INFORMATIKA`, `D-IV TEKNOLOGI INFORMASI`, `D-IV TEKNOLOGI REKAYASA KOMPUTER`, `D-IV TEKNOLOGI REKAYASA PERANGKAT LUNAK`, `S-1 ILMU KOMPUTER`, `S-1 SISTEM INFORMASI`, `S-1 TEKNIK INFORMATIKA`, `S-1 TEKNOLOGI INFORMASI`
- **Persyaratan Unggah Dokumen (SSCASN & PDF Resmi `B-3728/KP.110/A2/11/2026`):**
  1. Transkrip nilai asli (bukan hasil legalisir) dengan **IPK minimal 3,00** dari PT dan/atau prodi terakreditasi BAN-PT/PDDikti/LAM saat kelulusan, digabung sertifikat/tangkapan layar akreditasi dalam 1 PDF (scan berwarna).
  2. Scan berwarna Surat Lamaran dan Pernyataan yang diunduh dari laman SSCASN, ditandatangani (basah/elektronik), serta dibubuhi meterai tempel atau e-meterai Rp 10.000,-.
  3. **Tanpa syarat TOEFL maupun BMI.**

**Daftar Lengkap Unit / Lokasi Penempatan (1 baris):**

| No | Unit Kerja / Lokasi Penempatan | Jenis Formasi | Kuota | Prodi Pesaing Unit | Rentang Gaji (SSCASN) |
|---:|---|---|---:|---|---|
| 1 | Kementerian Pertanian \| BADAN PERAKITAN DAN MODERNISASI PERTANIAN \| BALAI BESAR PERAKITAN DAN MODERNISASI SUMBER DAYA LAHAN PERTANIAN | UMUM | **1** | 10 prodi | Rp 2.785.700 – Rp 7.380.850 |

> **Verifikasi Final Live SSCASN (2 Des 2026) — BPS, Kemenimipas, BIN, Kemendikdasmen, Kemenkes & Kemenag (`0` formasi `D-IV TRPL`):**  
> - **BPS (`135` baris, `7.285` kuota):** Seluruh **283 formasi Pranata Komputer Ahli Pertama** BPS hanya membuka kualifikasi `D-IV Teknik Informatika / Manajemen Informatika / Manajemen Informasi / Matematika / Ilmu Komputer / Teknik Komputer / Teknik Elektro / DKV / Sistem Informasi / Statistika / Sains Data Terapan / Teknik Geomatika / Teknik Geodesi / Pendidikan TI / Pendidikan Komputer / Pendidikan TIF / Teknologi Informasi / Informatika / Teknik Sipil` beserta padanan S-1 — **tidak memasukkan `D-IV TEKNOLOGI REKAYASA PERANGKAT LUNAK`**.  
> - **Kemenimipas (`206` baris, `10.629` kuota):** 9 formasi *Pranata Komputer Ahli Pertama* hanya mencantumkan `D-IV TEKNOLOGI INFORMASI | S-1 TEKNOLOGI INFORMASI` (**tidak memasukkan `D-IV TRPL`**).  
> - **BIN (`202` baris, `300` kuota):** Kualifikasi D-IV IT hanya mencantumkan `D-IV Informatika`, `D-IV Sistem Informasi`, dan `D-IV Teknik Informatika` (**tidak memasukkan `D-IV TRPL`**).  
> - **Kemendikdasmen**, **Kemenkes** (100% Medis/Nakes), dan **Kemenag** (100% Dosen S-2/S-3) seluruhnya juga **`0` formasi `D-IV TRPL`**.

---

## 3. Data Pelamar Tahun Lalu (CPNS 2024 BKN) & Perbandingan Rasio Peluang CPNS 2026

> **Catatan Metodologi:** Data pelamar tahun lalu bersumber dari rekapitulasi final resmi **BKN CPNS 2024** (*Nasional: 3.572.414 pelamar submit untuk 246.390 formasi, rata-rata nasional **1 : 14,5***). Karena BKN mempublikasikan rekap final pada level **instansi** (bukan per kode prodi), tabel di bawah memadukan **rasio keketatan historis instansi CPNS 2024** dengan **struktur persaingan riil CPNS 2026** (kuota per jurusan, lonjakan kuota instansi 2024→2026, jumlah prodi pesaing, sebaran unit, dan filter awal) agar peta peluangnya akurat.

### 3.1 Tabel Perbandingan Pelamar 2024 & Rasio Peluang 2026 — Khusus `D-III Teknologi Informasi`

| Peringkat Peluang | Instansi | Formasi Instansi 2024 | Pelamar Submit 2024 (BKN) | Rasio Instansi 2024 | Total Instansi 2026 *(Perubahan)* | Kuota `D-III TI` 2026 *(Umum)* | Jabatan & Prodi Pesaing 2026 | Rentang Gaji 2026 | Filter Masuk & Rekomendasi |
|---:|---|---:|---:|---:|---|---:|---|---|---|
| **#1 (Terbaik / Kuota Jumbo IT)** | **Kejaksaan RI** | 9.694 | 80.929 | **1 : 8,3** *(Sangat Longgar)* | 1.660 *(0,17×)* | **520** *(470 Umum)* | Pranata Komputer Terampil (**4 prodi** D-III IT murni, 1 kolam besar) | Rp 7,08 – 7,64 jt | **Wajib TOEFL min. 400 + IPK ≥ 3,00 + Tinggi 160/155 cm & BMI 18,5–28.** Filter awal memangkas pesaing & prodi hanya 4 D-III IT; peluang statistik tertinggi bila memenuhi syarat fisik & TOEFL. |
| **#2 (BARU / 1 Prodi Tunggal!)** | **Kemenimipas** *(2024: Kemenkumham; BARU Live 2 Des)* | 9.070 *(gabungan)* | 491.651 *(dominan SLTA)* | **1 : 54,2** *(Ketat di SLTA)* | 10.629 *(pemekaran)* | **38** *(38 Umum)* | Pranata Komputer Terampil (**HANYA 1 PRODI TUNGGAL `D-III TI`!** 37 kursi UPT + 1 Pusat) | Rp 5,24 – 6,55 jt | **TEROBOSAN BESAR!** Satu-satunya formasi CPNS 2026 yang **eksklusif 100% hanya untuk `D-III Teknologi Informasi`** tanpa pesaing D-III TIF/SI/MI/TK; **tanpa TOEFL di SSCASN**. Kolam 37 kursi UPT sangat strategis *(cek IPK ≥ 2,75 & syarat tinggi badan 160/155 cm di Pengumuman `SDM/SA.02.01/19/2026`)*. |
| **#3 (Kuat / Tanpa TOEFL & Tinggi)** | **Kementerian Kehutanan** *(2024: KLHK)* | 3.066 | 37.976 | **1 : 12,4** *(Longgar)* | 70.000 ***(22,8× lipat!)*** | **112** *(101 Umum)* | Pranata SDM Aparatur (49; 15 prodi), Arsiparis (41; 77 prodi), Pranata Komputer (22; **8 prodi**) | Rp 2,49 – 6,50 jt | **Tanpa TOEFL/BMI/tinggi badan.** Paling strategis mengincar **Pranata Komputer Terampil (22 kursi, hanya 8 prodi pesaing)** di Balai luar Jawa/Indonesia Timur. |
| **#4 (Kuota Jumbo / Daerah)** | **Kemendukbangga / BKKBN** | 1.206 | 36.373 | **1 : 30,2** *(Menengah–Ketat)* | 1.049 *(0,87×)* | **506** *(497 Umum)* | Petugas Lapangan KB Terampil (**500**; 64 prodi, 21 provinsi / 26 baris), Pranata Komputer Terampil (**6**; **8 prodi**, 6 provinsi) | Rp 2,49 – 7,55 jt | **Resmi kembali live di SSCASN.** Wajib TOEFL ITP/Prediction ≥ 450 atau IELTS ≥ 5,0 *(kecuali Papua)*. Meski 64 prodi untuk PLKB, syarat TOEFL menyaring banyak pelamar & kuota provinsi besar (Aceh 64, Jateng 58, Jatim 57, Kalbar 46, dll.). |
| **#5 (Regional & Tanpa TOEFL/Tinggi)** | **Kemendikdasmen** *(2024: Kemendikbudristek; Live SSCASN)* | 12.843 *(gabungan)* | ±66.164 *(jelang tutup)* | **~1 : 5,2** *(Longgar; dominan dosen)* | 3.187 *(pemekaran)* | **43** *(43 Umum)* | Pengolah Data & Informasi (**37**; **6 prodi** D-III IT di SNT Reg. I–IV & 4 prodi Aceh), Pranata Komputer (**3**; **3 prodi**), Arsiparis (2), Pranata Humas (1) | Rp 5,06 – 6,82 jt | **IPK ≥ 3,00, tanpa TOEFL/BMI/tinggi badan, SKB murni CAT.** Sangat menarik bagi pelamar tanpa TOEFL! **Opsi terkuat:** *Pengolah Data & Informasi* SNT Regional I (14 kursi), Regional II (10 kursi), Regional III (7 kursi), Regional IV (5 kursi) yang **hanya 6 prodi D-III IT**, atau *Prakom Terampil* Balai GTK Sulut (**2 kursi, cuma 3 prodi**). |
| **#6 (Pusat Jakarta / Tanpa TOEFL)** | **Kementerian Koperasi** *(2024: Kemenkop UKM)* | 139 | 9.650 | **1 : 69,4** *(Sangat Ketat di 2024)* | 986 ***(7,1× lipat!)*** | **62** *(58 Umum)* | Arsiparis (48; **6 prodi**), Pranata Komputer (13; **7 prodi**), Pengolah Data (1; 4 prodi) | Rp 4,98 – 6,36 jt | **Tanpa TOEFL/BMI, 100% unit pusat Jakarta.** Kuota 2026 naik 7× lipat sehingga rasio jauh melonggar dibanding 2024. Pilih **Arsiparis Terampil pada unit berkuota 2 kursi**. |
| **#7 (Tanpa TOEFL / Banyak Pilihan Niche)** | **Kementerian Pertanian (Kementan)** | 1.212 | 34.014 | **1 : 28,1** *(Menengah–Ketat)* | 2.364 ***(1,95× lipat)*** | **22** *(20 Umum)* | Pengolah Data & Informasi (9; 5–9 prodi), Pranata Komputer (6; **3–5 prodi**), Arsiparis (3; 6 prodi), Pranata Humas (2), Penata Laksana Barang (1; **2 prodi**), Pranata SDM (1; 4 prodi) | Rp 2,49 – 6,70 jt | **IPK ≥ 3,00, tanpa TOEFL/BMI.** Kuota 2026 hampir 2× lipat dari 2024. Opsi paling efisien: **Prakom Terampil BPP Lampung (hanya 3 prodi)**, **Prakom Pusdatin Setjen (2 kursi, 4 prodi)**, atau **Penata Laksana Barang PSEKP (hanya 2 prodi, gaji s.d. 6,70 jt)**. |
| **#8 (Gaji Tertinggi / Usia ≤25)** | **Kementerian Keuangan (DJBC)** | 1.230 | ~39.069 | **1 : 31,8** *(Ketat)* | 1.915 *(1,56×)* | **10** *(10 Umum)* | Pengolah Data & Informasi — DJBC (**4 prodi** D-III IT murni) | **Rp 6,10 – 10,16 jt** | **PDF `PENG-1/PANREK/2026` terverifikasi:** Usia **≤ 25 th 0 bln 0 hr saat *submit***, **IPK ≥ 3,00**, **tanpa TOEFL & tanpa syarat tinggi badan/BMI/belum menikah**; ikatan dinas 5 th; SKB mencakup **Psikotes (30%, gugur) & TKK (20%, gugur)**. Gaji tertinggi & pesaing cuma 4 prodi, tapi kuota hanya **10 kursi**. |
| **#9 (Ketat, Gaji Tinggi)** | **BPKP** | 831 | 35.278 | **1 : 42,5** *(Ketat)* | 2.007 ***(2,4× lipat)*** | **18** *(18 Umum)* | Pengolah Data & Informasi — Pusdiklatwas (**9 prodi** lintas IT, Komunikasi, Pendidikan) | **Rp 7,70 – 9,20 jt** | **IPK ≥ 3,00, tanpa TOEFL/BMI, usia s.d. 35 th.** Gaji sangat tinggi, namun kuota kecil (18 kursi) dan bersaing lintas prodi non-IT yang gemuk (*Komunikasi*, *Adm. Pendidikan*). |
| **#10 (Sangat Sempit)** | **Kementerian Kelautan & Perikanan (KKP)** | 300 | 16.554 | **1 : 55,2** *(Sangat Ketat)* | 2.132 ***(7,1× lipat!)*** | **2** *(2 Umum)* | Pranata SDM Aparatur Terampil (**15 prodi**, 2 unit pusat @1 kursi) | Rp 6,40 – 6,90 jt | **Tanpa TOEFL/BMI.** Hanya **2 kursi** diperebutkan 15 prodi (termasuk Manajemen, Administrasi, Akuntansi/SDM). Risiko gugur sangat tinggi dibanding pilihan teratas. |

---

### 3.2 Tabel Perbandingan Pelamar 2024 & Rasio Peluang 2026 — Khusus `D-IV Teknologi Rekayasa Perangkat Lunak (TRPL)`

| Peringkat Peluang | Instansi | Formasi Instansi 2024 | Pelamar Submit 2024 (BKN) | Rasio Instansi 2024 | Total Instansi 2026 *(Perubahan)* | Kuota `D-IV TRPL` 2026 *(Umum)* | Jabatan & Prodi Pesaing 2026 | Rentang Gaji 2026 | Filter Masuk & Rekomendasi |
|---:|---|---:|---:|---:|---|---:|---|---|---|
| **#1 (Terbaik / Pusat & Gaji Tinggi)** | **Badan Gizi Nasional (BGN)** | *Lembaga baru (N/A)* | *N/A (2024)* | *N/A* | 1.618 *(Baru)* | **26** *(26 Umum)* | Pranata Komputer Ahli Pertama (3 unit pusat: Pusdatin, Biro Mankin, Biro SDMO; **9 prodi** IT) | **Rp 6,90 – 8,73 jt** | **Wajib Surat Pernyataan Kesediaan Penempatan; tanpa TOEFL.** Gaji sangat tinggi, kuota dalam 3 kolam pusat yang relatif besar (tidak terpecah @1 kursi), hanya 9 prodi IT pesaing, dan karena lembaga baru banyak pelamar belum memetakannya. |
| **#2 (Kuota Terbanyak & Luar Jawa)** | **Kementerian Kehutanan** *(2024: KLHK)* | 3.066 | 37.976 | **1 : 12,4** *(Longgar)* | 70.000 ***(22,8× lipat!)*** | **158** *(148 Umum)* | Arsiparis (102; 350 prodi), Pranata Humas (41; 101 prodi), Pranata Komputer (15; **28 prodi** IT/terkait) | Rp 2,79 – 8,00 jt | **Tanpa TOEFL.** Kuota terbesar untuk `D-IV TRPL`! Peluang sangat bagus pada **Pranata Komputer Ahli Pertama (15 kursi, 28 prodi)** atau penempatan **Balai Taman Nasional/BPHL luar Jawa** yang minim peminat. Hindari Arsiparis di Jawa jika tidak siap bersaing lintas 350 prodi. |
| **#3 (Banyak Lokasi Daerah)** | **Kepolisian Negara RI (Polri)** | *Tidak buka umum massal 2024* | *N/A (2024)* | *N/A* | 750 *(Baru 2026)* | **52** *(51 Umum + 1 Cumlaude)* | Pranata Komputer Ahli Pertama (49 unit Mabes & Polda/Polres RI; **10–15 prodi** S-1/D-IV IT) | Rp 5,50 – 7,50 jt | **Wajib SKCK; tanpa TOEFL di SSCASN.** Persaingan keras dengan S-1 TI/SI pada unit 1 kursi di Mabes/Jawa/Bali. **Strategi terbaik:** incar **Bidtik Polda NTT (2 kursi)**, **Bidtik Polda Papua Tengah (2 kursi)**, Polda/Polres luar Jawa, atau jalur **Cumlaude Korbrimob (1 kursi)**. |
| **#4 (Sangat Sempit)** | **Kementerian Kelautan & Perikanan (KKP)** | 300 | 16.554 | **1 : 55,2** *(Sangat Ketat)* | 2.132 ***(7,1× lipat!)*** | **2** *(2 Umum)* | Perencana Ahli Pertama (1 unit: Biro Perencanaan Setjen; **4 prodi**: D-IV TRPL, S-1 Ilmu Kelautan, S-1 PWK, S-1 Geodesi/Geomatika) | **Rp 8,00 – 8,50 jt** | **Tanpa TOEFL.** Gaji tinggi di pusat dan pesaing hanya 4 prodi (*niche*), namun kuota sangat kecil (**2 kursi**) di instansi yang historisnya ketat (1:55,2 di 2024). |
| **#5 (Sangat Sempit / 1 Kursi)** | **Kementerian Pertanian (Kementan)** | 1.212 | 34.014 | **1 : 28,1** *(Menengah–Ketat)* | 2.364 ***(1,95× lipat)*** | **1** *(1 Umum)* | Pranata Komputer Ahli Pertama (1 unit: Balai Besar Perakitan & Modernisasi Sumber Daya Lahan Pertanian; **10 prodi** IT) | Rp 2,79 – 7,38 jt | **IPK ≥ 3,00, tanpa TOEFL.** Hanya **1 kursi** diperebutkan 10 prodi S-1/D-IV IT (termasuk S-1 TIF/Ilkom/SI). Terlalu berisiko dibanding BGN, Kemenhut, dan Polri. |
| **#6 (Paling Sempit / 1 Kursi + TOEFL)** | **Kemendukbangga / BKKBN** | 1.206 | 36.373 | **1 : 30,2** *(Menengah–Ketat)* | 1.049 *(0,87×)* | **1** *(1 Umum)* | Pranata Komputer Ahli Pertama (1 unit: Perwakilan BKKBN Prov. Banten; **24 prodi** IT) | **Rp 2,79 – 9,02 jt** | **Resmi kembali live di SSCASN.** Wajib TOEFL ITP/Prediction ≥ 450 atau IELTS ≥ 5,0. Rentang atas gaji tinggi, namun hanya **1 kursi** di Banten diperebutkan 24 prodi S-1/D-IV IT. Sangat berisiko dibanding BGN, Kemenhut, dan Polri. |

> **Update Final Live SSCASN untuk `D-IV TRPL` (2 Des 2026):** Seluruh 6 instansi baru yang masuk live SSCASN — **Kemenimipas** *(9 Prakom hanya `D-IV/S-1 TI`)*, **BIN** *(D-IV IT tanpa TRPL)*, **BPS** *(283 Prakom tanpa TRPL)*, **Kemendikdasmen**, **Kemenkes**, dan **Kemenag** — **terkonfirmasi final `0` formasi `D-IV TRPL`**. Dengan demikian, **Badan Gizi Nasional (26 kursi)**, **Kemenhut (158 kursi, khususnya 15 Prakom)**, dan **Polri (52 kursi)** tetap menjadi tiga opsi utama `D-IV TRPL` sambil menunggu 2 instansi terakhir (**Kemdiktisaintek** & **Kemenpora**).

> **Rekomendasi Timing:** Sebanyak **22 dari 24 instansi pusat** kini sudah **100% live di SSCASN** — tinggal **2 instansi** yang belum tayang (**Kemdiktisaintek [10.456 formasi, target tayang 3 Des 2026]** & **Kemenpora**). Karena pendaftaran baru ditutup **21 Desember 2026**, sebaiknya tunggu **Kemdiktisaintek (target besok 3 Des)** dan **Kemenpora** masuk SSCASN agar seluruh 24/24 peta peluang final sebelum klik *Akhiri Pendaftaran (Submit)*.

### Tautan Resmi & Pengumuman PDF yang Sudah Diverifikasi
- **Portal Utama & Daftar Formasi SSCASN:** [https://sscasn.bkn.go.id/daftar-formasi](https://sscasn.bkn.go.id/daftar-formasi)
- **Buat Akun & Login SSCASN 2026:** [https://daftar-sscasn.bkn.go.id/akun](https://daftar-sscasn.bkn.go.id/akun)
- **Kejaksaan RI (PDF Resmi 2026):** [PENG-1_2026_Pengadaan_CPNS_2026_signed.pdf](https://rekrutmen.kejaksaan.go.id/media/pengumuman/2026/PENG-1_2026_Pengadaan_CPNS_2026_signed.pdf) *(Helpdesk WA: `08111919414`)*
- **Kemenimipas (Live SSCASN 2 Des — +38 D-III TI [1 Prodi Tunggal!] / 0 D-IV TRPL):** [seleksicasn.kemenimipas.go.id](https://seleksicasn.kemenimipas.go.id) *(Pengumuman `SDM/SA.02.01/19/2026`)*
- **BPKP (Portal & PDF Resmi 2026):** [rekrutmen.bpkp.go.id](https://rekrutmen.bpkp.go.id) | [Pengumuman Utama](https://storage-sdm.bpkp.go.id/rekrutmen/cms-public/assets/42831bd0a1570ec06f14c3985ee3d08314e11fdcf84323737e6a097634f9cd4b.pdf) | [Lampiran I](https://storage-sdm.bpkp.go.id/rekrutmen/cms-public/assets/f2565f03cc8e104f3ba99827bff10cea40adcc1c18b3dacfca94969367ee40e6.pdf)
- **Kementerian Pertanian (Portal Formasi & PDF Resmi 2026):** [casn.pertanian.go.id/2026/formasi](https://casn.pertanian.go.id/2026/formasi?jalur=CPNS) | [PDF B-3728/KP.110/A2/11/2026](https://casn.pertanian.go.id/berkas/01a229d1-adaa-7c41-9d0c-3d29e7ffad16/pengumuman-cpns-kementan-tahun-2026.pdf) *(Helpdesk: `082123443490`, email `casn@pertanian.go.id`)*
- **Kemendikdasmen (Live SSCASN & PDF Resmi 2026 — +43 D-III TI / 0 D-IV TRPL):** [casn.kemendikdasmen.go.id/cpns/cpns2026](https://casn.kemendikdasmen.go.id/cpns/cpns2026) | [PDF 26289/B/MDM.A/KP.01.01/2026 (157 hal.)](https://casn.kemendikdasmen.go.id/download/pdf/casn2026/Pengumuman%20Pengadaan%20CPNS%20TA%202026_lamp2.pdf) *(Helpdesk: `177`, email `pengaduan@kemendikdasmen.go.id`)*
- **BPS (Live SSCASN, Pengumuman & Lampiran 1 Resmi 2026 — 0 D-III TI / 0 D-IV TRPL):** [casn.bps.go.id](https://casn.bps.go.id) | [PDF B-2/02000/KP.100/2026](https://casn.bps.go.id/assets/docs/2026/20261129-Pengumuman-Lowongan-CPNS-BPS-Tahun-2026.pdf) | [Lampiran 1 Rincian Alokasi (184 hal.)](https://casn.bps.go.id/assets/docs/2026/Lampiran-Rincian-Alokasi-Kebutuhan-CPNS-BPS-TA-2026.pdf) *(Email: `casn@bps.go.id`)*
- **Kementerian Keuangan (PDF Resmi `PENG-1/PANREK/2026`):** [Halaman Pengumuman Resmi](https://rekrutmen.kemenkeu.go.id/pengumuman/fc64ddd7-7a0d-40a1-9f47-07e5f11396ef) | [PDF Langsung](https://rekrutmen.kemenkeu.go.id/api/Pengumuman/DokumenPengumuman/fc64ddd7-7a0d-40a1-9f47-07e5f11396ef) *(Kemenkeu PRIME: `134` / WA `+62 813-1000-4134`)*
- **Kemendukbangga / BKKBN (Live SSCASN — Pengumuman `7608/KP.02.02/B4/2026`):** [kemendukbangga.go.id](https://kemendukbangga.go.id) / [bkkbn.go.id](https://www.bkkbn.go.id)
- **Kemenkes (Live SSCASN & PDF Resmi `KP.01.02/A/19423/2026` — 0 D-III TI / 0 D-IV TRPL):** [casn.kemkes.go.id](https://casn.kemkes.go.id) | [PDF Pengumuman CPNS 2026](https://casn.kemkes.go.id/documents26/cpns/Pengumuman_Pengadaan_CPNS_2026.pdf)
- **Kemenag (Live SSCASN — Pengumuman `1/SJ/KP.00.1/Peng/11/2026`, 100% Dosen S-2/S-3, 0 D-III TI / 0 D-IV TRPL):** [kemenag.go.id](https://kemenag.go.id)
- **BIN (Live SSCASN 2 Des — Pengumuman `PENG-01/PANSEL CPNS/XI/2026`, 0 D-III TI / 0 D-IV TRPL):** [bin.go.id](https://www.bin.go.id)
- **BPK (PDF Resmi 2026 — tidak ada D-III TI/D-IV TRPL):** [1-S.Peng CPNS BPK TA 2026](https://rekrutmen-asn.bpk.go.id/wp-content/uploads/2026/11/1-S.Peng-Pengumuman-Tentang-Pengadaan-Calon-Pegawai-Negeri-Sipil-Pada-Pelaksana-Badan-Pemeriksa-Keuangan-TA-2026.pdf)
- **Kementerian Hukum (PDF Resmi 2026 — tidak ada D-III TI/D-IV TRPL):** [casn.kemenkum.go.id](https://casn.kemenkum.go.id/pengumuman/pengumuman-seleksi-pengadaan-cpns-kementerian-hukum-t-a-2026)
- **Kementerian Luar Negeri (Portal Resmi 2026 — tidak ada D-III TI/D-IV TRPL):** [e-casn.kemlu.go.id](https://e-casn.kemlu.go.id/pengumuman/detail/343243399)
- **BSSN (PDF Resmi 2026 — khusus SMA/SMK):** [PUM-Seleksi-Pengadaan-CPNS-BSSN-TA-2026_revisi-BKN.pdf](https://www.bssn.go.id/media/uploads/2026/11/PUM-Seleksi-Pengadaan-CPNS-BSSN-TA-2026_revisi-BKN.pdf)

### Checklist Penyederhanaan Berkas CPNS 2026 (BKN)
- [ ] Akun SSCASN 2026 aktif ([daftar-sscasn.bkn.go.id](https://daftar-sscasn.bkn.go.id/akun))
- [ ] **Surat Lamaran & Pernyataan** digabung 1 dokumen (diunduh otomatis dari SSCASN, tanda tangan + meterai tempel/e-meterai Rp 10.000)
- [ ] **Transkrip Nilai Asli** (scan berwarna, bukan legalisir) digabung **sertifikat/screenshot akreditasi PT & Prodi saat kelulusan** (BAN-PT/LAM/PDDikti) dalam 1 PDF
- [ ] Pasfoto **tidak wajib diunggah** di tahap awal sesuai penyederhanaan BKN 2026 (tetap wajib swafoto saat buat akun)
- [ ] *(Opsional jika memenuhi syarat)* Cek opsi penggunaan **nilai SKD CPNS 2024** sesuai KepmenPANRB No. 674 Tahun 2026
- [ ] *(Khusus Kejaksaan RI)* Siapkan **TOEFL/IELTS/TOEIC asli** (D-III min. TOEFL 400) & **Surat Dokter Tinggi/Berat/BMI**
- [ ] *(Khusus Kemenimipas — D-III TI)* Tanpa unggah TOEFL/BMI di SSCASN; verifikasi syarat IPK ≥ 2,75, tinggi badan 160/155 cm, & ketentuan SKB di Pengumuman `SDM/SA.02.01/19/2026`
- [ ] *(Khusus Kemendukbangga / BKKBN)* Siapkan **TOEFL ITP/Prediction ≥ 450 atau IELTS ≥ 5,0** (2 tahun terakhir; dikecualikan Putra/Putri Papua)
- [ ] *(Khusus Polri)* Siapkan **SKCK** asli yang masih berlaku
- [ ] *(Khusus BGN)* Siapkan **Surat Pernyataan Kesediaan Penempatan**
- [ ] *(Khusus Kementan)* Pastikan **IPK ≥ 3,00** (D-III/D-IV/S-1); jalur Disabilitas wajib Surat Dokter RS Pemerintah/Puskesmas + tautan video aktivitas 3–5 menit
- [ ] *(Khusus Kemendikdasmen — D-III TI)* Pastikan **IPK ≥ 3,00** (non-Guru), transkrip asli (bukan transkrip sementara), tanpa TOEFL/BMI, SKB murni CAT
- [ ] *(Khusus Kemenkeu DJBC — D-III TI)* Pastikan **IPK ≥ 3,00**, usia **maks. 25 th 0 bln 0 hr saat *submit*** (pendaftaran tutup 21 Des 2026), tanpa TOEFL/tinggi badan, siap **Psikotes & TKK (sistem gugur)**

---

## 4. Log Pembaruan (Changelog)

| Waktu (WIB) | Instansi Tayang | Total Kuota SSCASN | Kuota `D-III TI` | Kuota `D-IV TRPL` | Ringkasan Perubahan |
|---|---|---:|---:|---:|---|
| **29 Nov 2026, 18:45** | 12 / 24 | 87.032 | 714 | 238 | Baseline awal: 12 instansi pusat tayang + verifikasi portal Kemlu (0 formasi) + tabel perbandingan CPNS 2024 BKN. |
| **30 Nov 2026, 08:10** | **15 / 24** *(+3)* | **90.281** *(+3.249)* | **1.230** *(+516)* | **239** *(+1)* | **+3 instansi masuk SSCASN:** **Kemenkeu** (1.915 kuota → `+10` D-III TI DJBC usia maks. 25 th, gaji s.d. 10,16 jt), **Kemendukbangga/BKKBN** (1.049 kuota → `+500` PLKB Terampil & `+6` Prakom Terampil D-III TI, `+1` Prakom Ahli Pertama Banten D-IV TRPL; wajib TOEFL ITP/Prediction ≥ 450), **Kemlu** (285 kuota → 0 D-III TI / 0 D-IV TRPL). Portal `casn.bps.go.id` & `casn.kemkes.go.id` mulai aktif menayangkan halaman CPNS 2026. |
| **30 Nov 2026, 09:00** | **15 / 24 SSCASN** *(+2 rilis resmi portal: 17/24)* | **90.281** *(+9.649 portal = 99.930)* | **1.252** *(+22 Kementan; 1.230 SSCASN)* | **240** *(+1 Kementan; 239 SSCASN)* | API SSCASN tetap 15/24, namun **+2 pengumuman PDF resmi baru** ditemukan di portal instansi: **(1) Kementan** (`B-3728/KP.110/A2/11/2026` & `casn.pertanian.go.id/2026/formasi`, 2.364 kuota → **`+22` D-III TI** di 6 jabatan/15 baris & **`+1` D-IV TRPL** Prakom Ahli Pertama; IPK ≥ 3,00, tanpa TOEFL); **(2) BPS** (`B-2/02000/KP.100/2026` di `casn.bps.go.id`, 7.285 kuota → terkonfirmasi **0 D-III** & **283 Prakom Ahli Pertama** gaji Rp 6,79–9,41 jt, IPK ≥ 2,75, tanpa TOEFL, menunggu Lampiran 1 untuk konfirmasi kode prodi `D-IV TRPL`). **Kemdiktisaintek** mengonfirmasi total 10.456 formasi (menunggu rincian prodi). |
| **30 Nov 2026, 13:00** | **15 / 24 CPNS Live SSCASN** *(+1 BKKBN ditarik sementara + 1 portal BPS = 17/24)* | **91.596** *(CPNS live; +8.511 PPPK Kemensos non-CPNS)* | **746 live** *(1.252 termasuk cache BKKBN)* | **239 live** *(240 termasuk cache BKKBN)* | **(1) Kementerian Pertanian resmi tayang live di SSCASN** (`1.013` baris, `2.364` kuota → **`22` D-III TI** gaji Rp 2,49–6,70 jt & **`1` D-IV TRPL** gaji Rp 2,79–7,38 jt; rincian unit & kuota identik dengan portal Kementan); **(2) Kemendukbangga/BKKBN** (`173` baris, `1.049` kuota; `506` D-III TI & `1` D-IV TRPL) **sedang ditarik sementara (*unpublished*)** dari API live SSCASN; **(3) Kemensos** masuk API `spf` (`2.012` baris, `8.511` kuota), terverifikasi **100% PPPK Sekolah Rakyat** (*bukan CPNS 2026*); **(4)** Lampiran 1 BPS & 7 instansi pusat lainnya belum rilis. |
| **30 Nov 2026, 14:25** | 15 / 24 CPNS Live SSCASN *(17/24 termasuk BKKBN & BPS)* | 91.596 | 746 live *(1.252 incl. BKKBN)* | 239 live *(240 incl. BKKBN)* | **Verifikasi penuh PDF Resmi Kemenkeu `PENG-1/PANREK/2026` (20 hal.) + konfirmasi tertulis Kemenkeu PRIME:** Lampiran No. 108 (`Pengolah Data & Informasi` DJBC, 10 kursi D-III TI) mensyaratkan **IPK ≥ 3,00**, **usia maks. 25 th 0 bln 0 hr saat *submit*** (pendaftaran tutup 21 Des 2026), **tanpa TOEFL & tanpa syarat tinggi badan/BMI/belum menikah**, ikatan dinas 5 tahun, dan SKB meliputi **CAT 50% + Psikotes 30% (gugur) + TKK 20% (gugur)**. |
| **1 Des 2026, 09:00** | **15 / 24 SSCASN** *(API 502; +7 portal/PDF resmi = **22 / 24**)* | **91.596 live** *(132.498 total 22 instansi)* | **1.295** *(+43 Kemendikdasmen; 746 live + 506 BKKBN + 43 PDF)* | **240** *(239 live + 1 BKKBN)* | API live SSCASN sedang **HTTP 502 Bad Gateway**, namun **+5 instansi & Lampiran 1 BPS terverifikasi dari portal resmi:** **(1) Kemendikdasmen** (`26289/B/MDM.A/KP.01.01/2026`, 3.187 kuota → **`+43` D-III TI** 100% Umum: 37 *Pengolah Data & Informasi* [36 di SNT Reg. I–IV, 6 prodi IT; 1 Aceh], 3 *Prakom Terampil* [3 prodi], 2 *Arsiparis*, 1 *Pranata Humas*; IPK ≥ 3,00, tanpa TOEFL/BMI, SKB CAT; **`0` D-IV TRPL**); **(2) Lampiran 1 BPS (184 hal.)** terkonfirmasi final **`0` D-III TI & `0` D-IV TRPL** (283 Prakom tanpa `D-IV TRPL`); **(3) Kemenkes** (`KP.01.02/A/19423/2026`, 12.612 kuota, 100% Medis/Nakes → **`0`/`0`**); **(4) Kemenag** (`1/SJ/KP.00.1/Peng/11/2026`, 5.840 kuota, 100% Dosen S-2/S-3 → **`0`/`0`**); **(5) Kemenimipas** (`SDM/SA.02.01/19/2026`, 10.629 kuota) & **BIN** (`PENG-01/PANSEL CPNS/XI/2026`, 300 kuota) resmi rilis pengumuman (menunggu verifikasi kode prodi eksak saat API SSCASN pulih). Sisa belum rilis: **Kemdiktisaintek** (target SSCASN 3 Des) & **Kemenpora**. |
| **2 Des 2026, 09:00** | **22 / 24 CPNS Live SSCASN** *(+7 live; API pulih via endpoint event)* | **132.498** *(21.429 baris live; PPPK Kemensos dipisah ke event Sekolah Rakyat)* | **1.333** *(+38 Kemenimipas; 100% live di 10 instansi)* | **240** *(tetap; 100% live di 6 instansi)* | **API SSCASN pulih penuh** (`/portal/api/event` + `/portal/api/spf/01a1f6d0-b9de-7098-8ffc-ea929f5ad285`), **22/24 instansi CPNS 100% live:** **(1) Kemenimipas BARU LIVE** (`10.629` kuota) → membuka **`+38` D-III TI** (*Pranata Komputer Terampil*, 100% Umum: 37 UPT + 1 Pusat, gaji Rp 5,24–6,55 jt, **eksklusif 1 prodi tunggal `D-III TEKNOLOGI INFORMASI` tanpa pesaing prodi lain!**) & terkonfirmasi **`0` D-IV TRPL** (9 Prakom Ahli Pertama hanya `D-IV/S-1 TI`); **(2) Kemendukbangga/BKKBN kembali live** (`506` D-III TI & `1` D-IV TRPL); **(3) Kemendikdasmen resmi live** (`43` D-III TI, 100% identik dengan PDF; `0` D-IV TRPL); **(4) BIN (`300`), BPS (`7.285`), Kemenkes (`12.612`), & Kemenag (`5.840`) resmi live** dan seluruhnya terkonfirmasi final **`0` D-III TI & `0` D-IV TRPL**. Sisa 2 instansi belum rilis/tayang: **Kemdiktisaintek** *(10.456 formasi, target 3 Des)* & **Kemenpora**. |
