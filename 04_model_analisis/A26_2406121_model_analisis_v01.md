# Model Analisis — Platform Etalase Digital Himar Coffee Garut

**Tim A26-CS133 · Faujan Alamsyah (2406121) · 6 Desember 2026**

## 1. Sumber dan Batas Model

Model ini disusun dari tiga dokumen resmi capstone:

1. `[Asah 2026] Use Case - A26-CS133.pdf` — masalah prioritas, aktor, scope MVP, indikator keberhasilan.
2. `Asah 2026] Interview - [A26-CS133.pdf` — hasil wawancara dengan Manager Operasional Himar Coffee.
3. `[Asah 2026] Project Plan - A26-CS133.pdf` — alur pelanggan/admin, fitur wajib, jadwal, dan pengujian.

Build spec v2/v2.1 dan repositori `Himar-Coffee` dipakai sebagai **konteks implementasi**, bukan sebagai pengganti scope dokumen resmi. Project Plan menetapkan payment gateway di luar scope, sehingga **Midtrans tidak digambar** pada model ini. Perbedaan dengan build aktual dicatat di laporan akhir, bukan disembunyikan.

## 2. Aktor dan Use Case

| Aktor | Kepentingan utama |
| :--- | :--- |
| Pelanggan | Mendapat informasi menu/event dan menyelesaikan checkout tanpa bertanya manual. |
| Admin / Manajer Operasional | Mengelola katalog, pesanan, dan memantau performa penjualan. Mencakup staf kasir/operasional. |

| ID | Use case | Aktor | Sumber |
| :--- | :--- | :--- | :--- |
| UC-01 | Melihat Katalog Menu dan Informasi Event | Pelanggan | Project Plan B; Use Case I |
| UC-02 | Berkonsultasi dengan Chatbot AI | Pelanggan | Project Plan B; Use Case I |
| UC-03 | Melakukan Checkout Pesanan | Pelanggan | Project Plan B |
| UC-04 | Memeriksa Ketersediaan dan Stok Menu | Sistem (internal) | Project Plan B |
| UC-05 | Login Admin | Admin / Manajer Operasional | Project Plan B |
| UC-06 | Mengelola Katalog Menu dan Event | Admin / Manajer Operasional | Project Plan B |
| UC-07 | Mengelola Pesanan | Admin / Manajer Operasional | Project Plan B |
| UC-08 | Melihat Dasbor Analisis Penjualan | Admin / Manajer Operasional | Project Plan B |

### 2.1 Relasi

| Sumber | Relasi | Target | Penjelasan |
| :--- | :--- | :--- | :--- |
| UC-02 | `<<extend>>` | UC-01 | Chatbot adalah jalur alternatif opsional; extension point “Pilih Bantuan Chatbot”. |
| UC-03 | `<<include>>` | UC-04 | Setiap checkout wajib memeriksa ketersediaan, varian, harga, dan stok. |

Tidak ada relasi `<<extend>>` lain. Pembelian tiket event diperlakukan sebagai isi keranjang pada UC-03 karena Project Plan menyebut menu F&B dan tiket event dibeli melalui keranjang yang sama.

## 3. Artefak Diagram

| Artefak | Berkas | Isi |
| :--- | :--- | :--- |
| Use case diagram | `A26_2406121_usecase_v01.drawio` / `.png` | Dua aktor, delapan use case, satu `<<extend>>`, satu `<<include>>`. |
| Activity diagram | `A26_2406121_activity_checkout_v01.drawio` / `.png` | Alur checkout UC-03 dengan swimlane Pelanggan/Sistem, termasuk cabang keranjang kosong, data tidak valid, dan stok tidak tersedia. |
| Sequence diagram | `A26_2406121_sequence_checkout_v01.drawio` / `.png` | Interaksi Pelanggan, Halaman Checkout, OrderController, OrderService, Menu, dan Pesanan; fragmen `ref` UC-04 dan `alt` stok tersedia/tidak. |

## 4. Penjelasan Diagram

### 4.1 Use Case Diagram

- **Pelanggan** berhubungan dengan UC-01, UC-02, dan UC-03.
- **Admin / Manajer Operasional** berhubungan dengan UC-05 sampai UC-08.
- **UC-04** tidak berasosiasi langsung dengan aktor karena merupakan use case internal yang di-`<<include>>` oleh UC-03.
- **Chatbot AI** tidak digambar sebagai aktor karena merupakan layanan internal, bukan pengguna. Pelanggan tetap menjadi aktor UC-02.
- **Midtrans** tidak digambar karena payment gateway berada di luar scope Project Plan.

### 4.2 Activity Diagram Checkout

Swimlane dibagi menjadi **Pelanggan** dan **Sistem**. Alur utama:

1. Pelanggan membuka keranjang.
2. Sistem menampilkan item dan total sementara.
3. Pelanggan mengisi nama dan tipe pesanan (Dine-in/Takeaway).
4. Sistem memvalidasi data checkout.
5. Sistem memeriksa ketersediaan dan stok menu.
6. Sistem menghitung total dan membuat kode pesanan unik.
7. Sistem menyimpan pesanan dan mengurangi stok.
8. Sistem menampilkan kode pesanan; pelanggan menerima bukti pesanan.

Cabang alternatif menangani keranjang kosong, data tidak valid, dan stok tidak tersedia. Pembayaran dilakukan di kasir; activity diagram tidak memuat payment gateway.

### 4.3 Sequence Diagram Checkout

Lifeline yang dipakai:

- `Pelanggan` — aktor.
- `:Halaman Checkout` — antarmuka checkout.
- `:OrderController` — penerima request `POST /orders`.
- `:OrderService` — logika validasi, pembuatan kode, penyimpanan, dan pengurangan stok.
- `:Menu` — entitas katalog yang menyimpan harga, varian, ketersediaan, dan stok.
- `:Pesanan` — entitas pesanan.

Fragmen:

- **`ref` UC-04 Memeriksa Ketersediaan dan Stok Menu** — menunjukkan relasi `<<include>>` tanpa menyalin seluruh langkah UC-04.
- **`alt` [menu tersedia dan stok cukup] / [menu tidak tersedia atau stok kurang]** — dua operand dengan guard dalam kurung siku; operand valid melanjutkan pembuatan pesanan, operand tidak valid menolak dengan 409.

Pesan balasan digambar putus-putus dengan mata panah terbuka. Pesan panggilan digambar solid. Nomor pesan mengikuti urutan langkah skenario UC-03; cabang alternatif memakai penomoran `4a`, `4b`, `4c`.

## 5. Keterlacakan Kebutuhan ke Artefak

| Kebutuhan / masalah | Use case | Artefak | Status di dokumen |
| :--- | :--- | :--- | :--- |
| Informasi menu dan event tersebar | UC-01 | Use case, skenario | Fitur wajib MVP |
| Pertanyaan pelanggan berulang | UC-02 | Use case, skenario | Fitur wajib MVP (chatbot AI) |
| Pemesanan manual dan rawan salah catat | UC-03, UC-04 | Use case, activity, sequence, skenario | Fitur wajib (cart & checkout) |
| Admin perlu mengelola katalog | UC-06 | Use case, skenario | Fitur wajib (CRUD) |
| Admin perlu memantau pesanan | UC-07 | Use case, skenario | Fitur wajib (order management) |
| Manajer perlu melihat performa | UC-08 | Use case, skenario | Fitur wajib (dashboard) |
| Fitur admin harus aman | UC-05 | Use case, skenario | Fitur wajib (login admin) |

## 6. Catatan Konsistensi

- ID use case pada diagram, skenario, activity, sequence, dan laporan menggunakan penomoran yang sama.
- Nama aktor pada diagram sama dengan baris **Aktor** pada tabel skenario: Pelanggan dan Admin/Manajer Operasional. UC-04 memakai aktor internal “Sistem” dan tidak digambar sebagai aktor.
- Nama lifeline `:OrderController`, `:OrderService`, `:Menu`, dan `:Pesanan` mengacu pada struktur backend/entitas aplikasi Himar Coffee.
- Activity dan sequence memakai skenario UC-03 yang sama; urutan langkah dan cabang alternatifnya konsisten.
- Model ini sengaja tidak memuat Midtrans, Himar Delivery, atau tipe pesanan pickup/delivery karena ketiganya berasal dari amandemen build v2, bukan dari Project Plan resmi. Perbedaannya dibahas di laporan akhir.
