# Metadata Artefak — Capstone A26-CS133

**Platform Etalase Digital Himar Coffee Garut**

Dokumen ini menggabungkan metadata seluruh artefak ke dalam satu berkas agar tidak ada satu berkas metadata per pertemuan. Isinya mengikuti gaya `P07_metadata_artefak_v01.md` pada contoh praktikum ADBO, lalu disesuaikan dengan konteks capstone.

## 1. Identitas Proyek

| Atribut | Keterangan |
| :--- | :--- |
| Tim | A26-CS133 |
| Judul use case | Pengembangan Platform Etalase Digital dengan Asisten Virtual Cerdas untuk Optimalisasi Pelayanan dan Informasi Himar Coffee Garut |
| UMKM | Himar Coffee Garut, Tarogong Kidul, Garut |
| Narasumber | Rifaldi Nurrahmatuloh — Manager Operasional |
| Penyusun artefak | Faujan Alamsyah (2406121) |
| Versi dan tanggal | v01 / 6 Desember 2026 |
| Kakas | VS Code, draw.io, Python (validasi dan render bantu) |
| Collaboration | Tim A26-CS133 — FS, DS, dan AE |
| Sumber utama | Use Case, Interview, dan Project Plan A26-CS133 |

## 2. Daftar Artefak

| ID | Artefak | Berkas | Jenis | Status |
| :--- | :--- | :--- | :--- | :--- |
| A26-MD-01 | Logbook proyek | `00_administrasi/A26_2406121_logbook_v01.md` | Administrasi | Final |
| A26-MD-02 | Skenario use case | `01_skenario/A26_2406121_skenario_v01.md` | Skenario | Final |
| A26-MD-03 | Use case diagram | `04_model_analisis/A26_2406121_usecase_v01.drawio` / `.png` | Diagram | Final |
| A26-MD-04 | Activity diagram checkout | `04_model_analisis/A26_2406121_activity_checkout_v01.drawio` / `.png` | Diagram | Final |
| A26-MD-05 | Sequence diagram checkout | `04_model_analisis/A26_2406121_sequence_checkout_v01.drawio` / `.png` | Diagram | Final |
| A26-MD-06 | Dokumen model analisis | `04_model_analisis/A26_2406121_model_analisis_v01.md` | Analisis | Final |
| A26-MD-07 | Laporan akhir | `06_laporan/A26_2406121_laporan_akhir_v01.md` | Laporan | Final |

## 3. Metadata Ringkas per Artefak

### A26-MD-01 — Logbook Proyek

```text
ID artefak        : A26-MD-01
Judul             : Logbook Proyek Platform Etalase Digital Himar Coffee
Sumber kebutuhan  : Project Plan bagian B–C; Use Case bagian F–I
Jenis/status      : Administrasi / final
Kakas             : VS Code
Pembuat           : Faujan Alamsyah (2406121)
Versi dan tanggal : v01 / 6 Desember 2026
Asumsi            : Seluruh tahap dikerjakan dalam satu siklus capstone empat minggu
Collaboration     : Tim A26-CS133
Pemeriksaan       : Checklist kelengkapan dan validasi berkas
Riwayat revisi    : v01 — penyusunan ulang struktur project mengikuti contoh ADBO
```

### A26-MD-02 — Skenario Use Case

```text
ID artefak        : A26-MD-02
Judul             : Skenario Use Case Platform Etalase Digital Himar Coffee
Sumber kebutuhan  : Use Case bagian G–I; Project Plan bagian B; Interview
Jenis/status      : Skenario / final
Kakas             : VS Code
Pembuat           : Faujan Alamsyah (2406121)
Versi dan tanggal : v01 / 6 Desember 2026
Asumsi            : Pembayaran dilakukan di kasir; payment gateway di luar scope
Collaboration     : Skenario UC-03 dan UC-04 dirujuk oleh activity dan sequence diagram
Pemeriksaan       : ID UC-01…UC-08 konsisten dengan diagram dan laporan
Riwayat revisi    : v01 — delapan skenario digabung dalam satu berkas
```

### A26-MD-03 — Use Case Diagram

```text
ID artefak        : A26-MD-03
Judul             : Use Case Diagram Platform Etalase Digital Himar Coffee
Sumber kebutuhan  : Use Case bagian G; Project Plan bagian B
Jenis/status      : Diagram / final
Kakas             : draw.io
Pembuat           : Faujan Alamsyah (2406121)
Versi dan tanggal : v01 / 6 Desember 2026
Asumsi            : Aktor admin menggabungkan staf kasir/operasional dan manajer
Collaboration     : Delapan use case dirujuk oleh skenario UC-01…UC-08
Pemeriksaan       : Dua aktor, delapan use case, satu <<extend>>, satu <<include>>
Riwayat revisi    : v01 — Midtrans dihapus dari model; chatbot bukan aktor
```

### A26-MD-04 — Activity Diagram Checkout

```text
ID artefak        : A26-MD-04
Judul             : Activity Diagram Checkout Pesanan
Sumber kebutuhan  : Project Plan bagian B dan F; skenario UC-03/UC-04
Jenis/status      : Diagram / final
Kakas             : draw.io
Pembuat           : Faujan Alamsyah (2406121)
Versi dan tanggal : v01 / 6 Desember 2026
Asumsi            : Pembayaran dilakukan di kasir; stok produk tersedia di basis data
Collaboration     : Skenario UC-03; use case UC-04 sebagai pemeriksaan stok
Pemeriksaan       : Swimlane Pelanggan/Sistem, tiga cabang alternatif, satu akhir
Riwayat revisi    : v01 — alur dihentikan pada kode pesanan, tanpa payment gateway
```

### A26-MD-05 — Sequence Diagram Checkout

```text
ID artefak        : A26-MD-05
Judul             : Sequence Diagram Checkout Pesanan
Sumber kebutuhan  : Project Plan bagian B dan F; skenario UC-03/UC-04
Jenis/status      : Diagram / final
Kakas             : draw.io
Pembuat           : Faujan Alamsyah (2406121)
Versi dan tanggal : v01 / 6 Desember 2026
Asumsi            : Objek mengikuti pemisahan controller/service/entity pada build
Collaboration     : Lifeline :OrderController, :OrderService, :Menu, :Pesanan
Pemeriksaan       : Fragmen ref UC-04 dan alt stok cukup/tidak cukup
Riwayat revisi    : v01 — Midtrans dihapus; validasi dan stok menjadi fokus interaksi
```

### A26-MD-06 — Dokumen Model Analisis

```text
ID artefak        : A26-MD-06
Judul             : Model Analisis Platform Etalase Digital Himar Coffee
Sumber kebutuhan  : Tiga dokumen resmi A26-CS133; build spec sebagai konteks
Jenis/status      : Analisis / final
Kakas             : VS Code
Pembuat           : Faujan Alamsyah (2406121)
Versi dan tanggal : v01 / 6 Desember 2026
Asumsi            : Scope model mengikuti Project Plan, bukan amandemen build
Collaboration     : Menjelaskan use case, activity, dan sequence diagram
Pemeriksaan       : Tidak ada kata “Midtrans” pada diagram; hanya catatan implementasi
Riwayat revisi    : v01 — batas model dan keterlacakan kebutuhan ditulis eksplisit
```

### A26-MD-07 — Laporan Akhir

```text
ID artefak        : A26-MD-07
Judul             : Laporan Akhir Capstone Platform Etalase Digital Himar Coffee
Sumber kebutuhan  : Seluruh artefak A26-MD-01…A26-MD-06
Jenis/status      : Laporan / final
Kakas             : VS Code
Pembuat           : Faujan Alamsyah (2406121)
Versi dan tanggal : v01 / 6 Desember 2026
Asumsi            : Status implementasi mengacu repositori Himar-Coffee per 6 Desember 2026
Collaboration     : Laporan merangkum kontribusi FS, DS, dan AE
Pemeriksaan       : Keterlacakan kebutuhan, status build, dan rekomendasi
Riwayat revisi    : v01 — laporan ditulis ulang mengikuti scope Project Plan
```

## 4. Sumber

1. `[Asah 2026] Use Case - A26-CS133.pdf` — masalah prioritas, aktor, scope MVP, indikator keberhasilan.
2. `Asah 2026] Interview - [A26-CS133.pdf` — kondisi operasional, kendala, dan kebutuhan UMKM.
3. `[Asah 2026] Project Plan - A26-CS133.pdf` — alur pelanggan/admin, fitur wajib, jadwal, pengujian.
4. `himar_build_spec.md` v2/v2.1 — amandemen implementasi (Midtrans, Himar Delivery).
5. Repositori `Himar-Coffee` — routes, controllers, services, schema, halaman frontend.

## 5. Asumsi dan Batasan

- Model analisis mengikuti **Project Plan** sebagai dokumen resmi terbaru. Project Plan menambahkan cart/checkout dan dasbor pesanan admin di atas alur Use Case awal.
- **Payment gateway berada di luar scope.** Midtrans yang ada pada build v2.1 tidak digambar pada diagram.
- **Himar Delivery tidak dimodelkan.** Tipe pesanan pada model adalah Dine-in/Takeaway; build memakai pickup/delivery.
- **Chatbot AI bukan aktor.** Chatbot adalah layanan internal yang mendukung UC-02.
- **UC-07 masih berupa rancangan.** Build belum memiliki route/halaman admin pesanan; statusnya dibahas di laporan.
- **Stok belum menjadi kolom basis data.** Schema build hanya memiliki `is_available`; pemotongan stok adalah target desain dari Project Plan.

## 6. Pemeriksaan dan Riwayat

| Pemeriksaan | Cara | Hasil |
| :--- | :--- | :--- |
| XML draw.io | Parsing `xml.etree.ElementTree` | Tiga berkas valid |
| PNG | `PIL.Image.open(...).size` | Tiga berkas terbaca |
| Tautan Markdown | Pemeriksaan path relatif | Semua tautan valid |
| Konsistensi ID | Pencocokan UC-01…UC-08 | Konsisten |
| Scope diagram | Pencarian kata “Midtrans” pada `.drawio` | Tidak ditemukan |

Riwayat revisi proyek: v01 (6 Desember 2026) — struktur folder diselaraskan dengan contoh ADBO, skenario dipadatkan menjadi satu berkas, diagram digambar ulang tanpa Midtrans, dan laporan ditulis berdasarkan scope resmi.
