<div align="right">

[English](README.md) · **Bahasa Indonesia**

</div>

# Jodohin: antarmuka aplikasi kencan

[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)](#tech-stack)
[![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)](#tech-stack)

Jodohin adalah antarmuka aplikasi kencan dengan empat layar, yaitu dasbor profil dengan statistik, halaman Super Likes Me, kisi kecocokan, dan daftar pesan.

**Bentuk produk:** aplikasi seluler Android dan iOS. Ini kit UI dengan profil contoh, bukan layanan kencan.

## Daftar isi

- [Latar belakang](#latar-belakang)
- [Fitur](#fitur)
- [Arsitektur](#arsitektur)
- [Tech stack](#tech-stack)
- [Pengujian](#pengujian)
- [Status](#status)
- [Memulai](#memulai)
- [Penulis](#penulis)

## Latar belakang

Aplikasi kencan mengandalkan foto besar, avatar bulat, dan cincin progres. Proyek ini membuatnya sebagai widget yang bisa dipakai ulang, seperti gambar buram, progres radial, dan kartu profil, dengan panduan gaya kecil untuk warna dan teks.

## Fitur

**Layar**
- Dasbor profil dengan progres radial dan kartu info.
- Halaman Super Likes Me.
- Kisi kecocokan.
- Daftar pesan.

**Komponen**
- Widget yang bisa dipakai ulang seperti gambar bulat dan buram, app bar sempit, dan item dua baris.
- Panduan gaya untuk warna dan gaya teks.

## Arsitektur

```mermaid
flowchart LR
    U["Pengguna"] --> S["Layar Flutter"]
    S --> W["Widget dan tema bersama"]
    S --> D["Data contoh di Dart<br/>tanpa back end"]
```

## Tech stack

| Lapisan | Teknologi |
| --- | --- |
| Bahasa dan framework | Flutter, Dart (SDK `>=2.18.6 <3.0.0`) |

## Pengujian

Belum ada tes proyek. Satu-satunya tes adalah tes counter bawaan `flutter create`, dan tidak sesuai dengan aplikasi ini.

## Status

Proyek slicing UI untuk latihan dan portofolio. Layar memakai data contoh statis: tidak ada back end, login sungguhan, atau pembayaran, dan kodenya belum siap produksi.

## Memulai

### Prasyarat

- Flutter 3.3 (Dart SDK `>=2.18.6 <3.0.0`). Flutter 3.10 ke atas memakai Dart 3, jadi naikkan batas SDK di `pubspec.yaml` dulu bila memakai Flutter terbaru.

### Menjalankan

```bash
git clone https://github.com/Rizky28eka/jodohin.git
cd jodohin
flutter pub get
flutter run
```

## Penulis

**Rizky Eka Haryadi**  
[GitHub](https://github.com/Rizky28eka) · [LinkedIn](https://www.linkedin.com/in/rizky28eka/) · [Portfolio](https://heyeka.io)
