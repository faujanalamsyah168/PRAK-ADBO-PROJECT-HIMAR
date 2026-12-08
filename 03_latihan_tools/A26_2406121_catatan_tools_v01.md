# Catatan Alat dan Validasi Artefak

**Tim A26-CS133 · Faujan Alamsyah (2406121) · 6 Desember 2026**

Folder ini mencatat alat, aturan penggambaran, dan cara memeriksa artefak. Tujuannya agar diagram tetap konsisten ketika diedit ulang, tanpa menambah berkas latihan terpisah.

## 1. Alat yang Dipakai

| Alat | Fungsi | Berkas terkait |
| :--- | :--- | :--- |
| draw.io / diagrams.net | Membuat dan mengedit diagram UML | Tiga berkas `.drawio` |
| VS Code | Menulis Markdown, membaca skenario, dan memeriksa tautan | Semua berkas `.md` |
| Python 3 | Validasi XML, ukuran PNG, dan pencarian istilah | Skrip pemeriksaan di luar folder proyek |
| Git | Mencatat riwayat perubahan proyek | Repositori proyek |

## 2. Aturan Penggambaran

### Use case diagram

- Aktor digambar sebagai stick figure dan dihubungkan ke use case dengan garis asosiasi tanpa panah.
- Use case digambar sebagai elips dan diberi ID `UC-01` sampai `UC-08`.
- `<<include>>` dan `<<extend>>` memakai garis putus-putus dengan panah terbuka dan label relasi.
- `<<include>>` dipakai untuk perilaku wajib; `<<extend>>` dipakai untuk perilaku opsional.
- Aktor internal seperti “Sistem” tidak digambar sebagai aktor eksternal.

### Activity diagram

- Swimlane dipisahkan berdasarkan pelaku: `Pelanggan` dan `Sistem`.
- Start node berupa bulatan penuh; end node berupa bulatan dengan cincin.
- Aksi digambar sebagai rounded rectangle; keputusan sebagai diamond.
- Setiap cabang keputusan diberi guard `[ya]` atau `[tidak]` dan bertemu kembali pada alur utama.
- Alur berhenti pada hasil yang dapat diverifikasi, bukan pada proses di luar scope.

### Sequence diagram

- Setiap lifeline diberi nama objek dengan titik dua, misalnya `:OrderController`.
- Pesan panggilan memakai garis solid dengan panah tertutup; pesan balasan memakai garis putus-putus dengan panah terbuka.
- Activation bar menunjukkan periode objek aktif.
- Fragmen `ref` dipakai untuk merujuk use case lain tanpa menyalin langkahnya.
- Fragmen `alt` dipakai untuk cabang kondisi dengan guard dalam kurung siku.

## 3. Membuka dan Mengedit Diagram

1. Buka [app.diagrams.net](https://app.diagrams.net) atau draw.io Desktop.
2. Pilih **Open Existing Diagram**, lalu buka berkas `.drawio` dari `04_model_analisis`.
3. Edit teks atau posisi elemen sesuai kebutuhan.
4. Ekspor ulang ke PNG melalui **File → Export as → PNG** dengan latar putih.
5. Simpan kembali berkas `.drawio` dan `.png` dengan nama yang sama.

Berkas PNG disediakan untuk lampiran dan pratinjau GitHub. Berkas `.drawio` adalah sumber yang dapat diedit.

## 4. Pemeriksaan Berkas

Jalankan dari root proyek:

```powershell
python -c "import xml.etree.ElementTree as ET, glob; [ET.parse(f) for f in glob.glob('04_model_analisis/*.drawio')]; print('XML valid')"
python -c "from PIL import Image; import glob; [print(f, Image.open(f).size) for f in glob.glob('04_model_analisis/*.png')]"
```

Pemeriksaan manual:

- Semua tautan Markdown menunjuk ke berkas yang benar-benar ada.
- Tidak ada kata `Midtrans` pada isi diagram.
- ID `UC-01` sampai `UC-08` sama pada diagram, skenario, model analisis, dan laporan.
- Nama aktor pada diagram sama dengan nama aktor pada tabel skenario.
- Tidak ada lifeline atau lane yang tidak dijelaskan di dokumen model analisis.

## 5. Checklist Sebelum Menyerahkan

- [ ] Tiga berkas `.drawio` dapat dibuka tanpa error.
- [ ] Tiga berkas `.png` tampil utuh dan tidak terpotong.
- [ ] Use case diagram hanya memuat dua aktor: Pelanggan dan Admin/Manajer Operasional.
- [ ] Activity diagram memuat swimlane Pelanggan/Sistem dan berakhir pada kode pesanan.
- [ ] Sequence diagram memuat `ref` UC-04 dan `alt` stok cukup/tidak cukup.
- [ ] Seluruh skenario berada dalam satu berkas `01_skenario`.
- [ ] README dan laporan memakai path relatif yang benar.
