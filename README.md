# UMY Digital Signage Display System

> Tugas Akhir S1 Teknik Informatika — Universitas Muhammadiyah Yogyakarta

![Skripsi](https://img.shields.io/badge/Tugas_Akhir-S1_TI_UMY-brightgreen)
![Versi](https://img.shields.io/badge/versi-1.0.0-blue)
![Framework](https://img.shields.io/badge/framework-Laravel-red?logo=laravel&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-8.x-777BB4?logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)
![License](https://img.shields.io/badge/license-Academic-lightgrey)

UMY Digital Signage Display System adalah aplikasi sisi **display** yang berjalan di layar LCD seluruh lingkungan **Universitas Muhammadiyah Yogyakarta**. Aplikasi ini terhubung ke sistem Admin untuk mengambil dan menampilkan konten terjadwal secara otomatis, dan sesuai dengan admin departemen yang login. 

Hasil uji kegunaan: Efektivitas 92%, Efisiensi 89%, Kepuasan Pengguna 95%

> [!NOTE]
> Repositori ini adalah sisi **Display** (aplikasi layar LCD). Untuk aplikasi manajemen konten oleh Admin, lihat repositori [TugasAkhirProject-Admin](https://github.com/Raraeva24/TugasAkhirProject-Admin.git).

---

## Daftar Isi

- [Screenshot](#screenshot)
- [Fitur](#fitur)
- [Tech Stack](#tech-stack)
- [Arsitektur Sistem](#arsitektur-sistem)
- [API yang Digunakan](#api-yang-digunakan)
- [Struktur Folder](#struktur-folder)
- [Kontak](#kontak)

---

## Screenshot

- Tampilan Login Apllikasi

![alt text](image.png)

- Tampilan konten yang sedang tayang di layar LCD

![alt text](image-1.png)

---

## Fitur

- Login terhubung langsung ke sistem Admin via REST API
- Sinkronisasi konten otomatis dari database Admin ke database lokal
- Menampilkan konten (gambar & video) sesuai jadwal tayang
- Pengecekan perubahan konten via checksum otomatis
- Hierarki departemen — menampilkan konten milik sendiri dan konten dari departemen anak yang disetujui

---

## Tech Stack

**Frontend**

![Blade](https://img.shields.io/badge/Blade-FF2D20?logo=laravel&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?logo=bootstrap&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)

**Backend**

![Laravel](https://img.shields.io/badge/Laravel-FF2D20?logo=laravel&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?logo=php&logoColor=white)
![REST API](https://img.shields.io/badge/REST_API-FF6C37?logo=postman&logoColor=white)

**Database**

![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)

---

## Arsitektur Sistem

Sistem ini terdiri dari dua aplikasi Laravel yang terpisah dan saling berkomunikasi:
![alt text](image-2.png)

**Alur autentikasi:**

1. User membuka aplikasi Display dan mengisi form login
2. Web 2 memvalidasi input lokal (format email, panjang password)
3. Web 2 meneruskan kredensial ke `POST /api/login` milik Web 1
4. Web 1 memverifikasi dan mengembalikan **Sanctum Bearer Token**
5. Web 2 menyimpan token di **session server-side** — tidak terekspos ke browser
6. Token dipakai sebagai tanda sesi aktif selama aplikasi digunakan

**Alur sinkronisasi konten:**

1. Web 2 memanggil `SyncService` untuk menarik data konten terbaru dari Web 1
2. Data disimpan ke database lokal Web 2 sebagai salinan/cache
3. File media (gambar/video) diambil via endpoint `/sync-file/{uuid}` di Web 1
4. Web 2 menyajikan konten ke layar LCD dari database lokalnya sendiri
5. Checksum digunakan untuk mendeteksi perubahan konten tanpa harus menarik semua data

---

## API yang Digunakan

Web 2 mengonsumsi API dari [TugasAkhirProject-Admin](https://github.com/Raraeva24/TugasAkhirProject-Admin.git).

**Base URL** (dikonfigurasi di `.env`)
WEB1_URL=http://127.0.0.1:8000

### Endpoint yang Dipakai Web 2

| Method | Endpoint | Auth | Keterangan |
|--------|----------|------|------------|
| `POST` | `/api/login` | ❌ Tidak | Login dan mendapatkan Bearer token |
| `POST` | `/api/logout` | ✅ Sanctum | Logout dan hapus token aktif |
| `GET` | `/sync-file/{uuid}` | ❌ Tidak | Ambil file media berdasarkan UUID (revision unfinished) |
| `GET` | `/contents.json` | ❌ Tidak | Ambil ringkasan konten format JSON (revision unfinished) |

### Endpoint Internal Web 2

| Method | Endpoint | Auth | Keterangan |
|--------|----------|------|------------|
| `GET` | `/contents` | ✅ Session | Halaman utama tampilan konten |
| `POST` | `/sync-all` | ✅ Session | Sinkronisasi manual konten dari Web 1 |
| `GET` | `/api/contents` | ✅ sw_token | Ambil konten untuk service worker |
| `POST` | `/log-frontend` | ❌ Tidak | Simpan log dari frontend ke server |
| `GET` | `/contents.json` | ❌ Tidak | Ringkasan konten lokal format JSON |

### Contoh Response Login

```json
{
    "token": "1|abc123xyz...",
    "user": {
        "id": 1,
        "name": "Admin Fakultas",
        "email": "admin@umy.ac.id",
        "id_departments": 3
    }
}
```

---

## Struktur Folder

```
├── App/
│   ├── Http/
        ├── Controller/ 
        ├── Models/
├── Database/
    ├── Migrations/
├── public/
├── resource/
    ├── css/
    ├── js/
    ├── views/
├── routes/
    ├── api.php/
    ├── web.php/
├── .env
└── README.md
```

---

## Kontak

**Rara Eva Maharani** — raraevamaharani@gmail.com

> Repositori ini dibuat sebagai bagian dari penyelesaian Tugas Akhir S1 Teknik Informatika UMY — 2025.