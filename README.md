# Platform Etalase Digital Himar Coffee Garut

**Capstone A26-CS133 · Faujan Alamsyah (2406121) · 6 Desember 2026**

Folder ini adalah proyek analisis dan desain untuk capstone Himar Coffee Garut. Struktur foldernya mengikuti contoh praktikum ADBO, tetapi isinya dipadatkan: seluruh skenario berada dalam satu berkas dan model analisis dibatasi pada tiga diagram inti yang saling terhubung.

Proyek ini **berdiri sendiri**, terpisah dari folder `IFRWP5149_2406121_LabAlat`.

## 1. Isi Singkat

| Aspek | Keterangan |
| :--- | :--- |
| Judul use case | Pengembangan Platform Etalase Digital dengan Asisten Virtual Cerdas untuk Optimalisasi Pelayanan dan Informasi Himar Coffee Garut |
| Aktor | Pelanggan; Admin / Manajer Operasional |
| Use case | UC-01 sampai UC-08 (delapan use case) |
| Alur yang dimodelkan | Checkout pesanan (UC-03) dengan `<<include>>` UC-04 |
| Diagram | Use case, activity checkout, sequence checkout |
| Scope model | Mengikuti Project Plan resmi; tanpa payment gateway |
| Status | Artefak selesai; gap implementasi dicatat di laporan |

## 2. Struktur Proyek

```text
IFRWP5149_2406121_HimarCoffee/
├── README.md
├── 00_administrasi/
│   └── A26_2406121_logbook_v01.md
├── 01_skenario/
│   └── A26_2406121_skenario_v01.md
├── 02_template/
│   └── A26_2406121_metadata_artefak_v01.md
├── 03_latihan_tools/
│   └── A26_2406121_catatan_tools_v01.md
├── 04_model_analisis/
│   ├── A26_2406121_model_analisis_v01.md
│   ├── A26_2406121_usecase_v01.drawio
│   ├── A26_2406121_usecase_v01.png
│   ├── A26_2406121_activity_checkout_v01.drawio
│   ├── A26_2406121_activity_checkout_v01.png
│   ├── A26_2406121_sequence_checkout_v01.drawio
│   └── A26_2406121_sequence_checkout_v01.png
└── 06_laporan/
    └── A26_2406121_laporan_akhir_v01.md
```

## 3. Mulai dari Mana

| Jika kamu ingin... | Buka... |
| :--- | :--- |
| Melihat ringkasan proyek | `README.md` ini |
| Melihat tahapan, keputusan, dan checklist | [`00_administrasi/A26_2406121_logbook_v01.md`](00_administrasi/A26_2406121_logbook_v01.md) |
| Melihat sumber, asumsi, dan metadata | [`02_template/A26_2406121_metadata_artefak_v01.md`](02_template/A26_2406121_metadata_artefak_v01.md) |
| Membaca seluruh skenario | [`01_skenario/A26_2406121_skenario_v01.md`](01_skenario/A26_2406121_skenario_v01.md) |
| Memahami model dan keterlacakan | [`04_model_analisis/A26_2406121_model_analisis_v01.md`](04_model_analisis/A26_2406121_model_analisis_v01.md) |
| Melihat diagram use case | [`04_model_analisis/A26_2406121_usecase_v01.png`](04_model_analisis/A26_2406121_usecase_v01.png) |
| Melihat alur checkout | [`04_model_analisis/A26_2406121_activity_checkout_v01.png`](04_model_analisis/A26_2406121_activity_checkout_v01.png) |
| Melihat interaksi objek checkout | [`04_model_analisis/A26_2406121_sequence_checkout_v01.png`](04_model_analisis/A26_2406121_sequence_checkout_v01.png) |
| Membaca laporan lengkap | [`06_laporan/A26_2406121_laporan_akhir_v01.md`](06_laporan/A26_2406121_laporan_akhir_v01.md) |
| Melihat panduan alat dan validasi | [`03_latihan_tools/A26_2406121_catatan_tools_v01.md`](03_latihan_tools/A26_2406121_catatan_tools_v01.md) |

## 4. Aktor dan Use Case

### Aktor

- **Pelanggan** — melihat katalog/event, bertanya ke chatbot, dan melakukan checkout.
- **Admin / Manajer Operasional** — login, mengelola katalog/event, mengelola pesanan, dan melihat dasbor. Peran staf kasir/operasional dan manajer digabung karena build belum memisahkan hak akses secara rinci.
- **Chatbot AI bukan aktor.** Ia adalah layanan internal yang mendukung UC-02.
- **Midtrans tidak digambar.** Payment gateway berada di luar scope Project Plan.

### Use case

| ID | Use case | Aktor | Relasi |
| :--- | :--- | :--- | :--- |
| UC-01 | Melihat Katalog Menu dan Informasi Event | Pelanggan | — |
| UC-02 | Berkonsultasi dengan Chatbot AI | Pelanggan | `<<extend>>` UC-01 |
| UC-03 | Melakukan Checkout Pesanan | Pelanggan | `<<include>>` UC-04 |
| UC-04 | Memeriksa Ketersediaan dan Stok Menu | Sistem (internal) | di-`<<include>>` UC-03 |
| UC-05 | Login Admin | Admin / Manajer Operasional | — |
| UC-06 | Mengelola Katalog Menu dan Event | Admin / Manajer Operasional | — |
| UC-07 | Mengelola Pesanan | Admin / Manajer Operasional | — |
| UC-08 | Melihat Dasbor Analisis Penjualan | Admin / Manajer Operasional | — |

## 5. Alur yang Dimodelkan

Alur utama yang dipilih adalah **checkout pesanan** karena menjadi titik pertemuan pelanggan, katalog, validasi stok, dan pesanan admin. Ringkasnya:

1. Pelanggan membuka keranjang dan mengisi nama serta tipe pesanan (Dine-in/Takeaway).
2. Sistem memvalidasi data dan menjalankan UC-04 untuk memeriksa item, varian, harga server-side, dan stok.
3. Sistem membuat kode pesanan unik `HIMAR-XXXXXXXX`, menyimpan pesanan berstatus `pending`, dan mengurangi stok.
4. Sistem menampilkan kode pesanan dan ringkasan; pembayaran dilakukan di kasir.
5. Admin memproses status pesanan Pending → Proses → Selesai (target rancangan UC-07).

Activity diagram memakai swimlane **Pelanggan/Sistem** dan berhenti pada kode pesanan. Sequence diagram memakai lifeline `Pelanggan`, `:Halaman Checkout`, `:OrderController`, `:OrderService`, `:Menu`, dan `:Pesanan`, dengan fragmen `ref` UC-04 dan `alt` stok tersedia/tidak.

## 6. Batas Scope

| Lapis | Isi | Perlakuan |
| :--- | :--- | :--- |
| Use Case awal | Katalog, event, chatbot, konfirmasi via WhatsApp; payment gateway dan inventory ERP di luar scope. | Dasar masalah dan aktor. |
| Project Plan | Menambah cart/checkout, kode pesanan unik, pemotongan stok produk, dasbor pesanan admin, dan dasbor analitik. | **Diikuti oleh model.** |
| Build spec v2.1 | Menambah Midtrans dan Himar Delivery; tipe pesanan pickup/delivery. | Amandemen implementasi, tidak digambar. |

Karena itu, diagram memakai tipe pesanan **Dine-in/Takeaway**, bukan pickup/delivery. Perbedaan dengan build dijelaskan di laporan, bukan disembunyikan.

## 7. Cara Membuka Artefak

### Diagram draw.io

1. Buka [app.diagrams.net](https://app.diagrams.net) atau draw.io Desktop.
2. Pilih **Open Existing Diagram**, lalu buka berkas `.drawio` dari `04_model_analisis`.
3. Berkas `.png` disediakan untuk lampiran, presentasi, dan pratinjau GitHub.

### Dokumen Markdown

- Buka langsung di VS Code, GitHub, atau penampil Markdown.
- Gambar di laporan memakai path relatif; tampilan tetap benar selama struktur folder tidak diubah.

## 8. Status Implementasi

| Fitur | Status | Catatan |
| :--- | :--- | :--- |
| Katalog dan event | Tersedia | Halaman menu, detail, dan event. |
| Chatbot AI | Tersedia | Intent, fallback, dan log percakapan. |
| Checkout dan kode pesanan | Sebagian | Pesanan dan kode unik tersedia; build menambahkan Midtrans di luar model. |
| Pemeriksaan stok | Sebagian | Validasi ketersediaan dan varian ada; kolom stok belum ada. |
| Login admin | Tersedia | Supabase Auth dan allowlist admin. |
| CRUD katalog/event | Tersedia | Termasuk unggah gambar dan reindex AI. |
| Pengelolaan pesanan admin | Belum | Route/halaman admin pesanan belum tersedia. |
| Dasbor analisis | Sebagian | Iframe Streamlit; bergantung `VITE_DASHBOARD_URL`. |

Rincian status, pengujian, dan rekomendasi ada di [`06_laporan/A26_2406121_laporan_akhir_v01.md`](06_laporan/A26_2406121_laporan_akhir_v01.md).

## 9. Validasi

- Tiga berkas `.drawio` berhasil di-parse sebagai XML.
- Tiga berkas `.png` terbaca: use case `2640 × 1700`, activity `1840 × 2400`, sequence `2680 × 2106`.
- Tidak ada elemen Midtrans, Himar Delivery, atau pickup/delivery pada diagram.
- ID UC-01 sampai UC-08 konsisten pada skenario, model, dan laporan.
- Tautan Markdown diperiksa terhadap berkas yang ada.

## 10. Sumber

1. `[Asah 2026] Use Case - A26-CS133.pdf`
2. `Asah 2026] Interview - [A26-CS133.pdf`
3. `[Asah 2026] Project Plan - A26-CS133.pdf`
4. `himar_build_spec.md` v2/v2.1 — konteks implementasi
5. Repositori `Himar-Coffee` — backend, frontend, `docs/schema.sql`
