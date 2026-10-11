# Data Mesh DTSEN — Panduan Sistem

Selamat datang di panduan **API Arsitektur Data Mesh DTSEN BPS RI**. Sistem ini terdiri dari beberapa microservice (Golang/GoFiber) dengan pola Domain-Driven Design, masing-masing domain memiliki basis data PostgreSQL sendiri.

| Komponen | Keterangan |
|---|---|
| Nama sistem | API Arsitektur Data Mesh DTSEN BPS RI |
| Pengembang | Fadila Prima Rahayu |
| Arsitektur | Microservices (Golang/GoFiber), Domain-Driven Design |

## Daftar Halaman

1. [[Instalasi dan Deployment]]: menjalankan sistem di server baru
2. [[Konfigurasi]]: kredensial dan port
3. [[Panduan API]]: endpoint dan contoh pemakaian
4. [[Tata Kelola Data]]: kode Wali Data, skor kepercayaan, resolusi konflik
5. [[Pengujian]]: koleksi Postman dan hasil uji
6. [[Troubleshooting]]: masalah umum
7. [[Menambah Domain Baru]]

## Aset Pendukung

- Kode sumber: repositori utama (berisi kode backend, struktur database PostgreSQL, dan skrip deployment)
- [Koleksi pengujian API (Postman)](https://drive.google.com/file/d/1zUlEW0QeigT1rPuEYflty_drYkCvnTNt/view?usp=drive_link)
- [Kontrak API (OpenAPI)](https://drive.google.com/file/d/168GjPOHvbwSzdcuhsqiHRYnPaZIgUWhD/view?usp=drive_link)
- Konfigurasi database: dibagikan terpisah oleh pengembang kepada administrator