# REST API Daftar Barang Cuci Sepatu

## Deskripsi Umum

Proyek ini merupakan tugas responsi untuk modul Pembuatan API dengan JavaScript. API ini dibuat menggunakan Node.js dan Express.js, berfungsi untuk mengelola data sepatu yang sedang dicuci pada sebuah layanan jasa cuci sepatu.
Tujuan utama proyek ini adalah untuk mempermudah proses pencatatan, pemantauan, dan pembaruan status cucian sepatu secara digital melalui REST API sederhana.

## Tujuan dan Fitur Utama

### Tujuan
* Mengimplementasikan konsep CRUD (Create, Read, Update, Delete) dalam REST API.
* Meningkatkan pemahaman penggunaan Express.js sebagai framework backend.
* Mengelola data menggunakan database cloud (Supabase).
* Membangun sistem pencatatan yang relevan dengan kebutuhan bisnis nyata.

### Fitur Utama API

| Metode | Endpoint | Deskripsi |
| :--- | :--- | :--- |
| `GET` | `/items` | Menampilkan seluruh daftar sepatu (mendukung filter status). |
| `POST` | `/items` | Menambahkan data sepatu baru ke dalam daftar. |
| `PUT` | `/items/:id` | Memperbarui status dan tanggal selesai sepatu. |
| `DELETE` | `/items/:id` | Menghapus data sepatu yang sudah selesai dicuci. |

---

## Struktur Data

Data disimpan dalam tabel `items` di Supabase dengan struktur berikut:

* `id` (bigint, PK): Nomor unik sepatu
* `nama` (text): Nama sepatu atau merek pelanggan
* `status` (text): Status proses cuci (misal: "Sedang Dicuci", "Selesai")
* `tanggalMasuk` (date): Tanggal sepatu diterima untuk dicuci
* `tanggalSelesai` (date, nullable): Tanggal sepatu selesai dicuci

**Contoh Objek JSON:**
```json
{
  "id": 1,
  "nama": "Nike Air Force 1",
  "status": "Sedang Dicuci",
  "tanggalMasuk": "2025-10-08",
  "tanggalSelesai": null
}

Langkah Instalasi dan Cara Menjalankan API (Lokal)
Clone Repository: Unduh proyek ini ke komputer Anda menggunakan perintah git clone [URL_GITHUB_ANDA] dan masuk ke direktori proyek.

Install Dependencies: Jalankan npm install di terminal Anda untuk menginstal semua paket yang diperlukan (seperti Express, Supabase, dll.).

Setup Database Supabase:

Buat akun di Supabase.io dan buat proyek baru.

Buat tabel baru dengan nama items dan sesuaikan kolomnya (lihat bagian "Struktur Data").

PENTING: Nonaktifkan Row Level Security (RLS) pada tabel items agar API dapat mengakses data. Anda dapat menemukannya di pengaturan tabel (Tab "Policies" -> Disable RLS).

Setup Environment Variable:

Buat file baru di folder utama proyek dengan nama .env.

Salin Project URL dan Kunci anon public dari halaman "API Settings" proyek Supabase Anda.

Tempelkan ke dalam file .env dengan format:

SUPABASE_URL=[https://...supabase.co](https://...supabase.co)
SUPABASE_KEY=ey...
Jalankan Server: Ketik npm start di terminal Anda. API kini berjalan secara lokal di http://localhost:3000.

Link Deploy (Vercel)
API ini telah di-deploy ke Vercel dan dapat diakses publik melalui:

Langkah Instalasi dan Cara Menjalankan API (Lokal)
Clone Repository: Unduh proyek ini ke komputer Anda menggunakan perintah git clone [URL_GITHUB_ANDA] dan masuk ke direktori proyek.

Install Dependencies: Jalankan npm install di terminal Anda untuk menginstal semua paket yang diperlukan (seperti Express, Supabase, dll.).

Setup Database Supabase:

Buat akun di Supabase.io dan buat proyek baru.

Buat tabel baru dengan nama items dan sesuaikan kolomnya (lihat bagian "Struktur Data").

PENTING: Nonaktifkan Row Level Security (RLS) pada tabel items agar API dapat mengakses data. Anda dapat menemukannya di pengaturan tabel (Tab "Policies" -> Disable RLS).

Setup Environment Variable:

Buat file baru di folder utama proyek dengan nama .env.

Salin Project URL dan Kunci anon public dari halaman "API Settings" proyek Supabase Anda.

Tempelkan ke dalam file .env dengan format:

SUPABASE_URL=[https://...supabase.co](https://...supabase.co)
SUPABASE_KEY=ey...
Jalankan Server: Ketik npm start di terminal Anda. API kini berjalan secara lokal di http://localhost:3000.

Link Deploy (Vercel)
API ini telah di-deploy ke Vercel dan dapat diakses publik melalui:
https://vercel.com/vandatamvans-projects/responsi-prak-ppb-api-laundry-sepatu 
https://responsi-prak-ppb-api-laundry-sepat.vercel.app/
