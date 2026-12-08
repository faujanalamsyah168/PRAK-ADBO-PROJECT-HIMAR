# Laporan Akhir — Platform Etalase Digital Himar Coffee Garut

**Capstone Project A26-CS133**

| Atribut | Keterangan |
| :--- | :--- |
| Judul use case | Pengembangan Platform Etalase Digital dengan Asisten Virtual Cerdas untuk Optimalisasi Pelayanan dan Informasi Himar Coffee Garut |
| UMKM | Himar Coffee Garut, Tarogong Kidul, Garut |
| Narasumber | Rifaldi Nurrahmatuloh — Manager Operasional |
| Tim | Faujan Alamsyah, Rezha Achmad Muharam, Mochamad Vicryandre Nurdin, Lulu Putri Aprilia, Zildan Wahyu Shandika, Ainun Nazza Apriliani |
| Penyusun laporan | Faujan Alamsyah (2406121) |
| Versi dan tanggal | v01 / 6 Desember 2026 |

---

## 1. Ringkasan Eksekutif

Himar Coffee Garut menghadapi dua masalah yang saling terkait: informasi menu dan event belum terpusat, serta proses pemesanan dan rekapitulasi penjualan masih banyak dilakukan manual. Dampaknya adalah pertanyaan pelanggan yang berulang, risiko salah catat pesanan, dan keterbatasan visibilitas performa bisnis.

Laporan ini merangkum model analisis MVP platform etalase digital yang menyatukan katalog menu, informasi event, chatbot AI, checkout, pengelolaan katalog, pengelolaan pesanan, dan dasbor penjualan. Model mengikuti dokumen resmi **Use Case, Interview, dan Project Plan A26-CS133**. Project Plan menambahkan cart/checkout dan dasbor pesanan admin di atas alur Use Case awal; model ini mengikuti penambahan tersebut. **Payment gateway tetap berada di luar scope**, sehingga Midtrans tidak digambar pada diagram.

Model terdiri atas dua aktor, delapan use case, satu use case diagram, satu activity diagram checkout, satu sequence diagram checkout, dan satu berkas skenario. Implementasi build yang diperiksa memiliki beberapa fitur yang sudah berjalan, tetapi juga memiliki gap yang dicatat terbuka: pengelolaan pesanan admin belum tersedia, kolom stok belum ada, dan dasbor analitik masih bergantung pada konfigurasi layanan Streamlit.

## 2. Konteks UMKM dan Masalah Prioritas

### 2.1 Kondisi saat ini

Pelanggan menemukan produk melalui Instagram, TikTok, Google Maps, GoFood, ShopeeFood, dan WhatsApp. Pemesanan dilakukan di tempat atau melalui chat; kasir mencatat pesanan dan meneruskannya ke bar/dapur. Pembayaran dilakukan tunai atau QRIS. Rekapitulasi penjualan ditarik dari aplikasi kasir, tetapi pengolahan dan penyusunan laporan masih memakai spreadsheet dan catatan fisik.

Event komunitas menjadi titik beban tambahan. Registrasi dan tiket event masih manual melalui pembelian langsung, sehingga konfirmasi dan pencatatan peserta menambah pekerjaan staf.

### 2.2 Masalah prioritas

Masalah yang dipilih adalah **keterbatasan akses informasi produk dan belum tersedianya etalase digital terpusat** bagi pelanggan. Staf harus menjawab pertanyaan tentang menu, harga, varian, jadwal event, dan cara pemesanan secara berulang. Pada periode sibuk, pertanyaan tersebut bersamaan dengan aktivitas pencatatan pesanan.

### 2.3 Dampak

- Waktu pelayanan bertambah dan berpotensi menimbulkan antrean.
- Pesanan berisiko tidak tercatat atau salah varian/harga.
- Staf mengalami lembur pada akhir pekan atau saat event komunitas.
- Promosi dan keputusan stok belum sepenuhnya berbasis data.
- Pelanggan baru sulit menilai pilihan menu dan jadwal event secara mandiri.

## 3. Tujuan, Outcome, dan Indikator

### 3.1 Tujuan

Menyediakan etalase digital yang memudahkan pelanggan mengakses informasi dan melakukan pemesanan, serta memberi admin kendali atas katalog, pesanan, dan pemantauan performa operasional.

### 3.2 Outcome yang diharapkan

1. Katalog menu dan informasi event tersedia dalam satu halaman web yang responsif.
2. Pelanggan dapat bertanya melalui chatbot dan memperoleh jawaban tentang menu, harga, atau jadwal.
3. Pelanggan dapat menyelesaikan checkout dan memperoleh kode pesanan unik.
4. Admin dapat mengelola katalog/event dan memantau pesanan.
5. Manajer dapat melihat ringkasan penjualan melalui dasbor analitik.

### 3.3 Indikator keberhasilan

Indikator yang dapat dinilai selama capstone:

- Alur pencarian produk dan informasi event dapat dilakukan tanpa error.
- Informasi produk unggulan **The Lost Sheep** dan **Merry Gloss** tampil lengkap.
- Admin dapat menambah atau mengubah menu melalui halaman admin, dan perubahan langsung terlihat di halaman pelanggan.
- Pesanan berhasil dibuat dengan kode unik dan tampil di sistem.
- PIC UMKM dapat mencoba antarmuka dan memberikan penilaian pada sesi demonstrasi.

Indikator bisnis seperti peningkatan penjualan atau pengurangan waktu layanan **tidak diklaim telah tercapai** karena solusi masih berupa prototipe/MVP.

## 4. Scope MVP dan Batas

### 4.1 Fitur wajib

| Fitur | Indikator keberhasilan | Use case |
| :--- | :--- | :--- |
| Katalog menu dan info event interaktif | Menu unggulan, foto, harga, varian, dan event tampil tanpa error. | UC-01 |
| Chatbot AI berbasis klasifikasi intent | Chatbot merespons pertanyaan menu/harga/event dengan benar. | UC-02 |
| Sistem checkout | Pesanan tersimpan, kode unik dibuat, dan stok produk berkurang. | UC-03, UC-04 |
| Dasbor manajemen pesanan admin | Admin melihat detail pesanan dan mengubah status Pending → Proses → Selesai. | UC-07 |
| Halaman manajemen admin | Admin menambah, mengubah, dan menghapus menu/event. | UC-06 |
| Dasbor analisis penjualan | Visualisasi tren, produk terlaris, filter, dan peringatan stok menipis. | UC-08 |
| Login admin | Fitur pengelolaan hanya dapat diakses admin. | UC-05 |

### 4.2 Di luar scope

- Direct payment gateway dan auto-settlement bank.
- Integrasi POS/perangkat kasir fisik secara real-time.
- Manajemen inventaris bahan baku otomatis (inventory ERP).
- Pemrosesan data keuangan internal yang sensitif dan data pribadi pelanggan.
- Pembuatan model AI dengan AutoML.

### 4.3 Dua lapis perubahan yang perlu dibedakan

| Lapis | Isi | Perlakuan pada artefak |
| :--- | :--- | :--- |
| Dokumen Use Case awal | Katalog, event, chatbot, konfirmasi pemesanan via WhatsApp; payment gateway dan inventory ERP di luar scope. | Menjadi dasar masalah, aktor, dan scope. |
| Project Plan | Menambahkan cart/checkout, kode pesanan unik, pemotongan stok produk, dasbor pesanan admin, dan dasbor analitik. | **Diikuti oleh model** karena merupakan rencana resmi terbaru. |
| Build spec v2.1 | Menambahkan Midtrans dan Himar Delivery, serta memakai tipe pesanan pickup/delivery. | **Amandemen implementasi**, tidak digambar pada model. |

Tipe pesanan pada model adalah **Dine-in/Takeaway** sesuai Project Plan. Build saat ini memakai **pickup/delivery**; perbedaan ini dicatat sebagai drift implementasi, bukan sebagai perubahan model.

## 5. Aktor dan Use Case

### 5.1 Aktor

| Aktor | Peran | Catatan |
| :--- | :--- | :--- |
| Pelanggan | Melihat katalog/event, bertanya ke chatbot, dan melakukan checkout. | Pengguna utama MVP. |
| Admin / Manajer Operasional | Login, mengelola katalog/event, mengelola pesanan, dan melihat dasbor. | Menggabungkan staf kasir/operasional dan manajer karena build belum memisahkan hak akses secara rinci. |

**Chatbot AI bukan aktor.** Chatbot adalah layanan internal yang mendukung UC-02; aktornya tetap Pelanggan. **Midtrans tidak digambar** karena payment gateway berada di luar scope Project Plan.

### 5.2 Daftar use case

| ID | Use case | Aktor | Relasi | Sumber |
| :--- | :--- | :--- | :--- | :--- |
| UC-01 | Melihat Katalog Menu dan Informasi Event | Pelanggan | — | Project Plan B; Use Case I |
| UC-02 | Berkonsultasi dengan Chatbot AI | Pelanggan | `<<extend>>` UC-01 | Project Plan B; Use Case I |
| UC-03 | Melakukan Checkout Pesanan | Pelanggan | `<<include>>` UC-04 | Project Plan B |
| UC-04 | Memeriksa Ketersediaan dan Stok Menu | Sistem (internal) | di-`<<include>>` UC-03 | Project Plan B |
| UC-05 | Login Admin | Admin / Manajer Operasional | — | Project Plan B |
| UC-06 | Mengelola Katalog Menu dan Event | Admin / Manajer Operasional | — | Project Plan B |
| UC-07 | Mengelola Pesanan | Admin / Manajer Operasional | — | Project Plan B |
| UC-08 | Melihat Dasbor Analisis Penjualan | Admin / Manajer Operasional | — | Project Plan B |

### 5.3 Alasan relasi

- **UC-02 `<<extend>>` UC-01.** Chatbot adalah jalur alternatif opsional saat pelanggan memilih bertanya. Extension point: “Pilih Bantuan Chatbot”. Jika chatbot tidak dibuka, alur katalog tetap berjalan.
- **UC-03 `<<include>>` UC-04.** Setiap checkout wajib memeriksa ketersediaan, varian, harga server-side, dan stok agar pesanan tidak dibuat dari data klien yang tidak valid.
- **Tidak ada relasi lain.** Pembelian tiket event diperlakukan sebagai item keranjang pada UC-03, bukan use case terpisah, karena Project Plan menyebut menu F&B dan tiket event dibeli melalui keranjang yang sama.

## 6. Skenario Use Case

Seluruh tabel skenario berada dalam satu berkas: [`A26_2406121_skenario_v01.md`](../01_skenario/A26_2406121_skenario_v01.md). Setiap use case memuat atribut, skenario normal, skenario alternatif, dan skenario akhir. Skenario memisahkan kegiatan aktor dari respons sistem, lalu memakai ID yang sama dengan diagram.

Poin penting:

- UC-03 memuat langkah validasi, pemeriksaan stok, pembuatan kode unik, penyimpanan pesanan, dan pengurangan stok.
- UC-04 tidak menyalin langkah UC-03; ia menjelaskan pemeriksaan item dan snapshot harga yang dipakai UC-03.
- UC-07 mencatat status **rancangan** karena build belum memiliki halaman admin pesanan.
- UC-02 memakai aksi menu/event/WhatsApp; pelanggan dapat melanjutkan ke keranjang secara mandiri sesuai alur Project Plan.

## 7. Model Analisis

### 7.1 Use Case Diagram

![Use case diagram](../04_model_analisis/A26_2406121_usecase_v01.png)

Berkas sumber: `04_model_analisis/A26_2406121_usecase_v01.drawio`.

Diagram memuat:

- Dua aktor: **Pelanggan** dan **Admin / Manajer Operasional**.
- Delapan use case dengan ID UC-01 sampai UC-08.
- Satu relasi `<<extend>>`: UC-02 → UC-01.
- Satu relasi `<<include>>`: UC-03 → UC-04.

UC-04 tidak dihubungkan langsung ke aktor karena merupakan use case internal yang dipanggil oleh UC-03. Chatbot AI dan Midtrans tidak digambar sebagai aktor.

### 7.2 Activity Diagram — Checkout

![Activity diagram checkout](../04_model_analisis/A26_2406121_activity_checkout_v01.png)

Berkas sumber: `04_model_analisis/A26_2406121_activity_checkout_v01.drawio`.

Swimlane dibagi menjadi **Pelanggan** dan **Sistem**. Alur utama:

1. Pelanggan membuka keranjang.
2. Sistem menampilkan item dan total sementara.
3. Pelanggan mengisi nama dan tipe pesanan (Dine-in/Takeaway).
4. Sistem memvalidasi data checkout.
5. Sistem memeriksa ketersediaan dan stok menu.
6. Sistem menghitung total dan membuat kode pesanan unik.
7. Sistem menyimpan pesanan dan mengurangi stok.
8. Sistem menampilkan kode pesanan dan ringkasan.
9. Pelanggan menerima kode pesanan.

Cabang alternatif:

| Kondisi | Penanganan |
| :--- | :--- |
| Keranjang kosong | Sistem menampilkan pesan; pelanggan kembali ke katalog/keranjang. |
| Data checkout tidak valid | Sistem menampilkan pesan validasi; pelanggan memperbaiki data. |
| Menu tidak tersedia atau stok kurang | Sistem menolak item; pelanggan memperbarui keranjang. |

Activity diagram berhenti pada **kode pesanan**. Pembayaran dilakukan di kasir; tidak ada lane atau aksi payment gateway.

### 7.3 Sequence Diagram — Checkout

![Sequence diagram checkout](../04_model_analisis/A26_2406121_sequence_checkout_v01.png)

Berkas sumber: `04_model_analisis/A26_2406121_sequence_checkout_v01.drawio`.

Lifeline:

| Lifeline | Peran |
| :--- | :--- |
| `Pelanggan` | Aktor yang mengisi data dan menerima kode pesanan. |
| `:Halaman Checkout` | Antarmuka yang mengirim `POST /orders`. |
| `:OrderController` | Menerima request dan meneruskan payload. |
| `:OrderService` | Memvalidasi item, membuat kode, menyimpan pesanan, dan memperbarui stok. |
| `:Menu` | Entitas katalog: harga, varian, ketersediaan, dan stok. |
| `:Pesanan` | Entitas pesanan yang menyimpan status dan kode. |

Fragmen:

- **`ref` UC-04 Memeriksa Ketersediaan dan Stok Menu** — menunjukkan relasi `<<include>>` tanpa menyalin seluruh langkah UC-04.
- **`alt` [menu tersedia dan stok cukup] / [menu tidak tersedia atau stok kurang]** — operand valid melanjutkan pembuatan pesanan; operand tidak valid mengembalikan 409 dan pelanggan memperbarui keranjang.

Pesan panggilan memakai garis solid dengan panah tertutup; pesan balasan memakai garis putus-putus dengan panah terbuka. Nomor pesan mengikuti urutan skenario UC-03, dengan cabang alternatif memakai penomoran `4a`, `4b`, `4c`.

### 7.4 Konsistensi antardiagram

| Elemen | Use case | Activity | Sequence |
| :--- | :--- | :--- | :--- |
| Aktor checkout | Pelanggan | Lane Pelanggan | Lifeline Pelanggan |
| Pemeriksaan stok | UC-04 `<<include>>` | Aksi “Memeriksa ketersediaan dan stok menu” | Fragmen `ref` UC-04 |
| Kode pesanan | Hasil UC-03 | Aksi “Membuat kode pesanan unik” | Pesan `order_code` |
| Status awal | Pending | Pesanan disimpan | Pesanan dibuat dengan status pending |
| Akhir alur | Kode pesanan diterima | Pelanggan menerima kode | Halaman menampilkan kode |

## 8. Keterlacakan Kebutuhan ke Artefak

| Kebutuhan / masalah | Use case | Artefak | Status di build |
| :--- | :--- | :--- | :--- |
| Informasi menu dan event tersebar | UC-01 | Use case, skenario | Tersedia: katalog, detail menu, halaman event. |
| Pertanyaan pelanggan berulang | UC-02 | Use case, skenario | Tersedia: widget chat, intent AI, fallback, log chat. |
| Pemesanan manual dan rawan salah catat | UC-03, UC-04 | Use case, activity, sequence, skenario | Sebagian: checkout dan kode pesanan tersedia; stok belum berkurang otomatis. |
| Admin perlu mengelola katalog | UC-06 | Use case, skenario | Tersedia: CRUD menu/event, unggah gambar, reindex AI. |
| Admin perlu memantau pesanan | UC-07 | Use case, skenario | **Belum**: route/halaman admin pesanan belum tersedia. |
| Manajer perlu melihat performa | UC-08 | Use case, skenario | Sebagian: iframe dasbor, bergantung `VITE_DASHBOARD_URL`. |
| Fitur admin harus aman | UC-05 | Use case, skenario | Tersedia: Supabase Auth dan allowlist admin. |

## 9. Status Implementasi Build

Pemeriksaan dilakukan pada repositori `Himar-Coffee` per 6 Desember 2026.

| ID | Fitur | Status | Bukti / catatan |
| :--- | :--- | :--- | :--- |
| UC-01 | Katalog dan event | Sesuai | Halaman `Menu.jsx` dan `Events.jsx`; data dari `menuService` dan `eventService`. |
| UC-02 | Chatbot AI | Sesuai | `chatController` memetakan intent `tanya_menu`, `tanya_event`, `pemesanan`, dan `keluhan`; log disimpan ke `chat_logs`. |
| UC-03 | Checkout | Sebagian | `Checkout.jsx` dan `orders.js` membuat pesanan dengan kode `HIMAR-…`; harga/varian divalidasi di server. Build menambahkan Midtrans di luar model. |
| UC-04 | Ketersediaan dan stok | Sebagian | Validasi `is_available`, varian, dan harga ada; schema belum memiliki kolom stok dan belum ada pengurangan stok. |
| UC-05 | Login admin | Sesuai | Supabase Auth, `requireAdmin`, dan allowlist `ADMIN_EMAILS` bila dikonfigurasi. |
| UC-06 | Katalog dan event admin | Sesuai | `admin.js` menyediakan CRUD menu/event, unggah gambar maksimal 2 MB, dan `triggerReindex`. |
| UC-07 | Pengelolaan pesanan | Belum | Tidak ada route/halaman admin pesanan; yang tersedia hanya halaman publik `/order/:code`. Status build: `pending/paid/failed/expired/cancelled`, bukan Pending/Proses/Selesai. |
| UC-08 | Dasbor penjualan | Sebagian | `AdminDashboard.jsx` memuat iframe Streamlit; tampil jika `VITE_DASHBOARD_URL` diatur. |

### 9.1 Catatan drift implementasi

- **Midtrans dan Himar Delivery** berasal dari build spec v2.1 dan tidak termasuk model resmi. Keduanya tidak boleh dipakai untuk mengklaim scope Project Plan.
- **Tipe pesanan** build adalah pickup/delivery, sedangkan model memakai Dine-in/Takeaway.
- **Stok** disebut di Project Plan sebagai pemotongan stok produk otomatis; build baru memiliki status ketersediaan menu.
- **Status pesanan** build belum memiliki alur Pending → Proses → Selesai dan belum ada antarmuka admin untuk mengubahnya.
- **Dasbor analitik** adalah iframe; kualitas dan ketersediaan datanya bergantung pada tim Data Science dan konfigurasi lingkungan.

## 10. Rencana Pengujian

### 10.1 Pengujian sesuai Project Plan

| Fitur | Cara menguji | Hasil yang diharapkan | Status kesiapan |
| :--- | :--- | :--- | :--- |
| Katalog, event, detail menu | Buka halaman katalog, pilih kategori/event, buka detail The Lost Sheep dan Merry Gloss. | Nama, deskripsi, harga, varian, dan gambar tampil lengkap tanpa error. | Siap diuji |
| Chatbot AI | Kirim pertanyaan bervariasi tentang jam buka, menu terlaris, dan jadwal event. | Jawaban sesuai intent dan informatif. | Siap diuji dengan AI asli atau mock |
| Checkout valid | Tambah item, isi nama dan tipe pesanan, kirim. | Pesanan tersimpan dan kode unik tampil. | Siap diuji untuk pembuatan pesanan |
| Checkout tidak valid | Kosongkan field wajib lalu kirim. | Validasi menolak submit dan menampilkan pesan error. | Siap diuji |
| Pemotongan stok | Checkout item lalu cek stok di halaman admin. | Stok berkurang otomatis. | Belum dapat diuji; kolom stok belum ada |
| Dasbor pesanan admin | Login, lihat pesanan, ubah status Pending → Proses → Selesai. | Pesanan tampil dan status berubah dinamis. | Belum tersedia |
| CRUD katalog | Login, tambah menu/event, cek halaman pelanggan, kosongkan input wajib. | Perubahan langsung tampil; input kosong ditolak. | Siap diuji |
| Dasbor analisis | Buka dasbor, ubah filter tanggal, klik grafik produk terlaris. | Grafik dan metrik berubah sesuai filter. | Bergantung konfigurasi dasbor |

### 10.2 Pengujian tambahan yang disarankan

| Kasus | Tujuan |
| :--- | :--- |
| Item tidak ditemukan atau tidak tersedia | Memastikan server menolak item lama/tidak aktif. |
| Varian tidak dikenal | Memastikan harga dan varian selalu berasal dari server. |
| Stok kurang | Memastikan pesanan ditolak dengan jumlah stok yang tersedia. |
| Double submit | Memastikan idempotensi mencegah pesanan ganda. |
| Gagal simpan atau gagal potong stok | Memastikan rollback dan tidak ada pesanan yatim. |
| Akses admin tanpa sesi | Memastikan respons 401/403 dan redirect login. |
| Tampilan mobile | Memastikan katalog, keranjang, dan checkout tetap usable. |

## 11. Risiko dan Mitigasi

| Risiko | Dampak | Mitigasi | Penanggung jawab |
| :--- | :--- | :--- | :--- |
| Data katalog/event dari UMKM terlambat | Pengembangan dan demo tertunda | Koordinasi sejak minggu 1; memakai data dummy yang ditandai | Tim DS dan FS |
| API chatbot lambat atau CORS bermasalah | Chatbot tidak responsif | Uji Postman bertahap; mode mock di frontend; fallback WhatsApp | Tim AE dan FS |
| Jadwal demo UMKM berubah | Umpan balik tidak diperoleh | Konfirmasi akhir minggu 3; opsi demo online | Team lead |
| Scope drift ke payment gateway/delivery | Model dan laporan tidak sesuai dokumen | Pisahkan amandemen build; jangan masukkan ke diagram resmi | Seluruh tim |
| Stok tidak konsisten | Pesanan melebihi ketersediaan | Desain transaksi/rollback dan uji stok kurang sebelum demo | Tim FS |
| Dasbor belum terhubung data aktual | Manajer tidak memperoleh insight | Kontrak data dengan DS; sediakan empty state yang jelas | Tim DS dan FS |

## 12. Kesimpulan dan Rekomendasi

### 12.1 Kesimpulan

1. Model analisis sudah konsisten dengan dokumen resmi: dua aktor, delapan use case, satu `<<extend>>`, dan satu `<<include>>`.
2. Alur checkout pada activity dan sequence diagram mengikuti Project Plan: data pelanggan, pemeriksaan item/stok, kode pesanan unik, penyimpanan pesanan, dan pengurangan stok.
3. Payment gateway, Himar Delivery, dan tipe pickup/delivery tidak dimasukkan ke model karena merupakan amandemen implementasi, bukan scope Project Plan.
4. Build memiliki kekuatan pada katalog, chatbot, autentikasi admin, CRUD katalog/event, dan pembuatan pesanan. Gap utama adalah pengelolaan pesanan admin, stok, dan integrasi data dasbor.
5. Prototipe ini belum layak diklaim sebagai sistem produksi atau bukti pencapaian indikator bisnis.

### 12.2 Rekomendasi

1. **Prioritas pertama:** implementasikan route dan halaman admin pesanan agar UC-07 dapat didemonstrasikan dengan status Pending → Proses → Selesai.
2. **Prioritas kedua:** tambahkan kolom stok, pengurangan stok transaksional, dan rollback saat penyimpanan pesanan gagal.
3. **Prioritas ketiga:** sambungkan dasbor Streamlit dengan data penjualan aktual dan sediakan empty state yang jelas.
4. Tambahkan pengujian checkout untuk item tidak valid, stok kurang, double submit, dan kegagalan parsial.
5. Catat Midtrans dan Himar Delivery sebagai fitur tambahan build; jangan menggunakannya untuk mengklaim scope MVP resmi.
6. Lakukan demonstrasi ke PIC UMKM, kumpulkan feedback, lalu perbarui laporan evaluasi.

## 13. Referensi

1. `[Asah 2026] Use Case - A26-CS133.pdf` — masalah prioritas, aktor, scope MVP, indikator keberhasilan.
2. `Asah 2026] Interview - [A26-CS133.pdf` — kondisi operasional dan kebutuhan UMKM.
3. `[Asah 2026] Project Plan - A26-CS133.pdf` — alur pelanggan/admin, fitur wajib, jadwal, dan rencana pengujian.
4. `himar_build_spec.md` v2/v2.1, 26 November 2026 — amandemen implementasi.
5. Repositori `Himar-Coffee` — routes, controllers, services, `docs/schema.sql`, dan halaman frontend.

## 14. Lampiran

| Berkas | Fungsi |
| :--- | :--- |
| `README.md` | Panduan struktur dan cara membuka artefak. |
| `00_administrasi/A26_2406121_logbook_v01.md` | Tahapan kerja, keputusan, checklist, dan validasi. |
| `01_skenario/A26_2406121_skenario_v01.md` | Delapan tabel skenario dalam satu berkas. |
| `02_template/A26_2406121_metadata_artefak_v01.md` | Identitas, sumber, asumsi, dan metadata artefak. |
| `03_latihan_tools/A26_2406121_catatan_tools_v01.md` | Aturan penggambaran dan pemeriksaan berkas. |
| `04_model_analisis/A26_2406121_usecase_v01.drawio` / `.png` | Use case diagram. |
| `04_model_analisis/A26_2406121_activity_checkout_v01.drawio` / `.png` | Activity diagram checkout. |
| `04_model_analisis/A26_2406121_sequence_checkout_v01.drawio` / `.png` | Sequence diagram checkout. |
| `04_model_analisis/A26_2406121_model_analisis_v01.md` | Penjelasan model dan keterlacakan. |
| `06_laporan/A26_2406121_laporan_akhir_v01.md` | Laporan ini. |
