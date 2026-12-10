# Proyek Akhir Semester — Pemrograman Dart

Selamat datang di **Proyek Akhir Semester** mata pelajaran **Pemrograman Dart**!

Proyek ini berisi latihan pemrograman terstruktur untuk menguji pemahaman kalian terhadap konsep dasar bahasa Dart yang sudah dipelajari selama satu semester.

## Tujuan Pengerjaan

Melalui proyek ini, kalian diharapkan mampu:

1. Memahami deklarasi variabel, tipe data, fungsi, dan penanganan error dasar di Dart.
2. Menerapkan percabangan (`if-else`) dan perulangan (`for` / `while`) untuk menyelesaikan masalah logika sederhana.
3. Membiasakan diri membaca instruksi teknis serta menguji program menggunakan **Visual Studio Code**.

## Persiapan Environment (Visual Studio Code)

Proyek ini adalah aplikasi Dart berbasis *command line* (tidak memerlukan Flutter SDK). Sebelum mulai mengerjakan, ikuti langkah persiapan berikut:

1. Instal **Visual Studio Code** pada komputer kalian.
2. Pastikan **Dart SDK** sudah terpasang dan dapat diakses melalui terminal.
3. Pasang ekstensi **Dart** pada Visual Studio Code.
4. Buka folder root proyek ini melalui Visual Studio Code (**File > Open Folder...**).
5. Buka **Integrated Terminal VS Code** (**Terminal > New Terminal**).
6. Jalankan perintah berikut untuk memastikan Dart SDK sudah terbaca:

   ```bash
   dart --version
   ```

7. Jalankan perintah berikut untuk menyiapkan *dependency* proyek:

   ```bash
   dart pub get
   ```

## Daftar Materi (Exam)

Proyek ini terdiri dari **2 Exam**. Setiap Exam memiliki **3 tugas (TODO)** yang harus diselesaikan (total **6 TODO**).

| No | Materi | File Tugas | Panduan Lengkap |
|---|---|---|---|
| 1 | Exam 1 — Dart Fundamental | [exam1.dart](bin/exam1/exam1.dart) | [Baca Panduan Exam 1](bin/exam1/README%20-%20Exam%201.md) |
| 2 | Exam 2 — Control Flow | [exam2.dart](bin/exam2/exam2.dart) | [Baca Panduan Exam 2](bin/exam2/README%20-%20Exam%202.md) |

Silakan buka panduan masing-masing Exam di atas sebelum mulai menulis kode.

## Sistem Penilaian (Skala 0–100)

Penilaian proyek menggunakan skala formal **0–100** dengan pembobotan sebagai berikut:

| Exam | Komponen Penilaian | Bobot |
|---|---|---|
| Exam 1 — Dart Fundamental | TODO 1 (Deklarasi Variabel) | 15 |
| Exam 1 — Dart Fundamental | TODO 2 (Menghitung Luas Lingkaran) | 15 |
| Exam 1 — Dart Fundamental | TODO 3 (Konversi String ke Integer) | 20 |
| Exam 2 — Control Flow | TODO 1 (Ganjil dan Genap) | 15 |
| Exam 2 — Control Flow | TODO 2 (Membuat List) | 15 |
| Exam 2 — Control Flow | TODO 3 (Pola Segitiga Bintang) | 20 |
| | **Total Bobot** | **100** |

### Ketentuan Penilaian

- Setiap TODO dinilai berdasarkan ketepatan hasil keluaran, pemenuhan seluruh syarat pada instruksi, serta keberhasilan program dijalankan tanpa error.
- **Nilai parsial** diberikan apabila pengerjaan pada suatu TODO sudah benar sebagian (misalnya tipe data benar, tetapi ada kasus uji tertentu yang belum terpenuhi).
- TODO yang tidak dikerjakan mendapatkan nilai **0**.
- Kesalahan pada satu TODO tidak menghapus nilai TODO lainnya yang sudah benar.
- **Rumus Nilai Akhir:**

```text
Nilai Akhir = Skor Exam 1 + Skor Exam 2
            = (Skor E1.TODO1 + Skor E1.TODO2 + Skor E1.TODO3)
            + (Skor E2.TODO1 + Skor E2.TODO2 + Skor E2.TODO3)
```

*(Maksimal skor Exam 1 adalah 50 dan maksimal skor Exam 2 adalah 50, sehingga total nilai maksimal adalah 100.)*

## Ketentuan Pengerjaan

Agar proyek dapat dijalankan dan dinilai dengan baik, ikuti aturan berikut:

1. **Jangan mengubah fungsi `main()`** pada file `exam1_main.dart` dan `exam2_main.dart`, karena file tersebut digunakan untuk menjalankan dan memeriksa output program.
2. **Jangan mengubah nama fungsi, variabel, parameter, maupun struktur fungsi** yang sudah disediakan, karena sistem test memanggil nama-nama tersebut secara langsung.
3. **Jangan membuat fungsi tambahan** di luar instruksi tugas yang diminta.
4. **Jangan mengubah, menghapus, atau memindahkan struktur folder dan package** di dalam repository ini.
5. **Kerjakan TODO hanya pada file yang telah ditentukan**, yaitu [exam1.dart](bin/exam1/exam1.dart) dan [exam2.dart](bin/exam2/exam2.dart).

## Alur Pengerjaan dan Pengujian

1. Buka folder proyek ini menggunakan **Visual Studio Code**.
2. Baca panduan pada [README Exam 1](bin/exam1/README%20-%20Exam%201.md) dan kerjakan seluruh TODO di [exam1.dart](bin/exam1/exam1.dart).
3. Jalankan dan uji **Exam 1** melalui **Integrated Terminal VS Code** atau menu **Run and Debug** menggunakan konfigurasi pada [launch.json](.vscode/launch.json) (`Exam 1` dan `Test Exam 1`).
4. Lanjutkan dengan membaca panduan pada [README Exam 2](bin/exam2/README%20-%20Exam%202.md) dan kerjakan seluruh TODO di [exam2.dart](bin/exam2/exam2.dart).
5. Jalankan dan uji **Exam 2** melalui **Integrated Terminal VS Code** atau menu **Run and Debug** (`Exam 2` dan `Test Exam 2`).

## Ketentuan Pengumpulan Tugas (Submission)

- Gunakan bahasa pemrograman **Dart** dan **Visual Studio Code** sebagai editor utama sesuai konfigurasi proyek.
- Pastikan seluruh kode pada Exam 1 dan Exam 2 sudah disimpan sebelum dikumpulkan.
- Kompres **seluruh folder proyek** ke dalam satu file berformat **ZIP** dan berikan nama lengkap anda pada file (ontoh: RidwanWiranata_dart-semester1.zip).
- Pastikan seluruh file sumber (`bin/`, `test/`), file konfigurasi (`.vscode/`, `pubspec.yaml`, `pubspec.lock`), serta file pendukung lainnya tetap ada dan **tidak dihapus** agar proyek dapat langsung dibuka dan dijalankan oleh guru saat penilaian.
- Kumpulkan file ZIP melalui **Google Classroom**.

Selamat mengerjakan!
