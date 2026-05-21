# Piranti Bergerak 5 - Sensor Accelerometer

Aplikasi Android sederhana ini dibuat untuk memenuhi tugas mata kuliah Pemrograman Piranti Bergerak. Aplikasi ini membaca dan menampilkan data dari **Sensor Accelerometer** pada perangkat Android secara *real-time*.

## Fitur Utama
- Mengambil data sensor Accelerometer menggunakan `SensorManager` dan `SensorEventListener`.
- Menampilkan nilai percepatan (dalam satuan m/s²) pada sumbu X, Y, dan Z.

## Cara Kerja Sensor
Aplikasi ini akan menampilkan perubahan nilai X, Y, dan Z saat perangkat digerakkan:
- **Sumbu Y (~9.8 m/s²)**: Saat perangkat diletakkan berdiri tegak (portrait). Angka ini menunjukkan gaya gravitasi bumi.
- **Sumbu X (~9.8 m/s²)**: Saat perangkat diletakkan menyamping (landscape).
- **Sumbu Z (~9.8 m/s²)**: Saat perangkat diletakkan mendatar di atas meja (layar menghadap ke atas).

## Teknologi yang Digunakan
- Java
- Android SDK (Native Android)
- Android Hardware Sensor API

## Hasil Layar (Screenshot)
<img width="597" height="1392" alt="Screenshot 2026-05-22 000404" src="https://github.com/user-attachments/assets/15573569-eecb-4a39-a370-adf444b88b90" />

Saat dijalankan di emulator atau perangkat fisik dengan posisi portrait tegak lurus, aplikasi akan menampilkan angka berikut:
- **X**: `0.0`
- **Y**: `9.776321` (Gaya gravitasi)
- **Z**: `0.812345`

---
*Dibuat untuk tugas mata kuliah Pemrograman Piranti Bergerak.*
