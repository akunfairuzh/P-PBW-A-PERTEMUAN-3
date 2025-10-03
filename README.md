LaraPress adalah aplikasi blog sederhaana yang dibuat dengan Laravel 12 Proyek ini dibuat untuk tujuan pembelajaran dan pengembangan keterampilan
<img width="1365" height="631" alt="Screenshot 2025-10-03 155501 1" src="https://github.com/user-attachments/assets/c51a190c-27da-4b46-a516-e4f905804c3e" />
Halaman Utama LaraPress
<img width="1365" height="629" alt="Screenshot 2025-10-03 155541 1" src="https://github.com/user-attachments/assets/4ba44ebc-bfc0-4d12-8e24-01c43666553c" />
Halaman Tentang Kami
<img width="1365" height="629" alt="Screenshot 2025-10-03 155635 1" src="https://github.com/user-attachments/assets/4e6b3938-61ee-4791-a60a-0743d606b4ed" />
Halaman Kontak Kami
Tujuan

    Memahami alur kerja Laravel (request → routing → controller → view → response)

    Menginstal Laravel dengan benar

    Membuat routing, controller, dan view sederhana

    Berinteraksi dengan database (CRUD dasar)

    Mengenal struktur direktori Laravel dan fungsinya

Fitur yang sudah diimplementasikan

    Halaman Utama
        Mengubah tampilan default Laravel menjadi halaman sederhana
        Menampilkan judul "Selamat Datang di LaraPress"
        Struktur HTML yang bersih dan minimal

    Halaman Tentang Kami

    Route: /tentang-kami
    Menampilkan informasi tentang LaraPress
    Menjelaskan tujuan proyek sebagai pembelajaran Laravel 12

    Halaman Kontak Kami
        Route : /Kontak-kami
        Menampilkan informasi berupa no. telp, email dan alamat

Struktur File Yang dibuat dan Modifikasi

    resources/views/welcome.blade.php
        Mengubah tampilan default Laravel yang kompleks menjadi struktur HTML sederhana
        Menampilkan pesan sambutan untuk pengunjung blog

    resources/views/about.blade.php (BARU)
        File view baru untuk halaman "Tentang Kami"
        Berisi informasi tentang LaraPress sebagai proyek pembelajaran

    routes/web.php
        Menambahkan route baru /tentang-kami yang mengarah ke view about.blade.php

    resources/views/contact.blade.php
        file view baru untuk halaman "Kontak kami"
        berisi informasi alamat, no.telp dan email

Langkah - Langkah Implementasi:

1. Modifikasi Halaman Utama
   <!DOCTYPE html>
<html>
<head>
    <title>Selamat Datang di LaraPress</title>
    <style>body {
            text-align: center;
            font-family: 'Times New Roman', Times, serif;
            background: linear-gradient(90deg, #5ffaffff, #5ffaffff);
            color: white;
            margin: 0;
            padding: 0;
        }

        h1 {
            margin-top: 100px;
            font-size: 36px;
        }

        p {
            margin-top: 10px;
            font-size: 18px;
        }

        .button-container {
            margin-top: 20px;
        }

        .btn-link {
            display: inline-block;
            padding: 12px 20px;
            margin: 10px;
            border-radius: 8px;
            text-decoration: none;
            background-color: #fdfce8;
            color: black;
            font-weight: bold;
            transition: all 0.3s ease;
        }

        .btn-link:hover {
            background-color: #2563eb;
      }
    </style>
</head>
<body>
    <h1>Selamat Datang di Blog LaraPress</h1>
    <p>Ini adalah halaman utama dari aplikasi blog kita.</p>
    <a href="/tentang-kami">Lihat Halaman Tentang Kami</a>
    <a href="/contact-kami">Kontak Kami</a>
</body>
</html>

2. Membuat Route Baru
   <?php

use Illuminate\Support\Facades\Route;

Route::get('/', function () {
    return view('welcome');
});


Route::get('/tentang-kami', function () {
    return view('about'); // Kita akan menampilkan view bernama 'about'
});


Route::get('/contact-kami', function () {
    return view('contact'); // Kita akan menampilkan view bernama 'kontak'
});

3. Membuat View About
    h1 {
            margin-top: 100px;
            font-size: 36px;
        }

        p {
            margin-top: 10px;
            font-size: 18px;
        }

        .button-container {
            margin-top: 20px;
        }

        .btn-link {
            display: inline-block;
            padding: 12px 20px;
            margin: 10px;
            border-radius: 8px;
            text-decoration: none;
            background-color: #fdfce8;
            color: black;
            font-weight: bold;
            transition: all 0.3s ease;
        }

        .btn-link:hover {
            background-color: #2563eb;
      }
    </style>

    4. Membuat View Welcome
         h1 {
            margin-top: 100px;
            font-size: 36px;
        }

        p {
            margin-top: 10px;
            font-size: 18px;
        }

        .button-container {
            margin-top: 20px;
        }

        .btn-link {
            display: inline-block;
            padding: 12px 20px;
            margin: 10px;
            border-radius: 8px;
            text-decoration: none;
            background-color: #fdfce8;
            color: black;
            font-weight: bold;
            transition: all 0.3s ease;
        }

        .btn-link:hover {
            background-color: #2563eb;
      }
    </style>

    5.  h1 {
            margin-top: 100px;
            font-size: 36px;
        }

        p {
            margin-top: 10px;
            font-size: 18px;
        }

        .contact-info {
            margin-top: 20px;
            font-size: 18px;
            line-height: 1.6;
        }

        .button-container {
            margin-top: 30px;
        }

        .btn-link {
            display: inline-block;
            padding: 12px 20px;
            margin: 10px;
            border-radius: 8px;
            text-decoration: none;
            background-color: #fdfce8;
            color: black;
            font-weight: bold;
            transition: all 0.3s ease;
        }

        .btn-link:hover {
            background-color: #2563eb;
            color: white;
        }
    </style>

   Kontak Kami
     <p>Silakan hubungi kami melalui informasi di bawah ini:</p>

    <div class="contact-info">
        <p>📧 Email: powepuff@larapress.com</p>
        <p>📞 Telepon: +62 812-3456-7890</p>
        <p>📍 Alamat: Jl. Budi Krama No.10, Jakarta</p>
    </div>

    <div class="button-container">
        <a href="/" class="btn-link">Kembali ke Beranda</a>
    </div>
</body>
