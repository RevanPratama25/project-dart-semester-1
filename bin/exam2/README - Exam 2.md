# Exam 2 — Control Flow

[← Kembali ke Halaman Utama](../../README.md)

Pada Exam 2, kalian akan melatih penerapan *control flow* di Dart menggunakan percabangan (`if-else`) dan perulangan (`for` / `while`) untuk mengolah angka, `List`, dan pola teks.

## Ketentuan Pengerjaan

Agar kode dapat dijalankan dan dinilai dengan benar, perhatikan aturan berikut:

1. **Jangan mengubah fungsi `main()`** di dalam file [exam2_main.dart](./exam2_main.dart).
2. **Jangan mengubah nama fungsi, nama variabel, parameter, atau struktur fungsi** yang sudah tersedia di [exam2.dart](./exam2.dart).
3. **Jangan membuat fungsi tambahan** di luar tugas yang diminta.
4. **Jangan mengubah, menghapus, atau memindahkan** struktur folder maupun file konfigurasi proyek.
5. **Kerjakan seluruh TODO di dalam file [exam2.dart](./exam2.dart)** pada area antara komentar `// TODO ...` dan `// End of TODO ...`.

---

## Instruksi Tugas

Buka file [exam2.dart](./exam2.dart) dan lengkapi ketiga TODO berikut.

### TODO 1 — Ganjil dan Genap (Bobot: 15)

Lengkapi fungsi `oddOrEven(int number)` untuk menentukan apakah sebuah bilangan bulat merupakan bilangan ganjil atau genap.

Ketentuan:

- Jika `number` adalah bilangan ganjil, kembalikan String **`'Ganjil'`**.
- Jika `number` adalah bilangan genap, kembalikan String **`'Genap'`**.
- Aturan ini berlaku untuk **bilangan positif, bilangan negatif, maupun angka nol (`0`)** (`0` termasuk `'Genap'`).

*(Petunjuk: Kalian dapat memanfaatkan operator sisa bagi `%` untuk memeriksa apakah suatu bilangan habis dibagi `2`.)*

#### Contoh Input dan Output

| Contoh | Masukan (`number`) | Keluaran |
|---|---|---|
| Contoh 1 | `6` | `'Genap'` |
| Contoh 2 | `7` | `'Ganjil'` |
| Contoh 3 | `0` | `'Genap'` |
| Contoh 4 | `-2` | `'Genap'` |
| Contoh 5 | `-1` | `'Ganjil'` |

---

### TODO 2 — Membuat List (Bobot: 15)

Lengkapi fungsi `createListOneToX(int x)` untuk mengisi `list` dengan deretan angka dari **`1` hingga `x`**.

Ketentuan:

- Fungsi mengembalikan `List<int>` berisi angka berurutan mulai dari `1` sampai `x`.
- Jika `x` kurang dari `1` (misalnya `0` atau bilangan negatif), fungsi tetap mengembalikan **List kosong `[]`**.

#### Contoh Input dan Output

| Contoh | Masukan (`x`) | Keluaran |
|---|---|---|
| Contoh 1 | `10` | `[1, 2, 3, 4, 5, 6, 7, 8, 9, 10]` |
| Contoh 2 | `1` | `[1]` |
| Contoh 3 | `0` | `[]` |
| Contoh 4 | `-1` | `[]` |

---

### TODO 3 — Pola Segitiga Bintang (Bobot: 20)

Lengkapi fungsi `getStars(int n)` untuk membentuk pola segitiga terbalik menggunakan karakter `*` dan menyimpannya ke dalam variabel `result`.

Ketentuan:

- Baris pertama dimulai dengan **`n` buah karakter `*`**.
- Setiap baris berikutnya jumlah bintang berkurang **1** hingga baris terakhir berisi **1** bintang.
- Setiap baris diakhiri dengan karakter baris baru (`\n`).
- Jika `n` kurang dari atau sama dengan nol (`n <= 0`), kembalikan **String kosong `''`**.

#### Contoh 1

- Masukan: `n = 4`
- Keluaran:

```text
****
***
**
*
```

#### Contoh 2

- Masukan: `n = 1`
- Keluaran:

```text
*
```

#### Contoh 3

- Masukan: `n = 0` atau `n = -3`
- Keluaran: `''` (String kosong)

---

## Indikator Penilaian Exam 2

Total bobot untuk Exam 2 adalah **50** dari total 100 nilai proyek:

| Komponen | Bobot | Indikator Penilaian |
|---|---|---|
| TODO 1 | 15 | Fungsi `oddOrEven` mengembalikan `'Ganjil'` atau `'Genap'` dengan tepat untuk bilangan positif, bilangan negatif, dan nol (`0`). |
| TODO 2 | 15 | Fungsi `createListOneToX` menghasilkan `List<int>` berisi angka `1` hingga `x`, dan mengembalikan `[]` jika `x < 1`. |
| TODO 3 | 20 | Fungsi `getStars` menghasilkan pola segitiga bintang terbalik dari `n` sampai `1` dengan baris baru `\n` di tiap baris, dan mengembalikan `''` jika `n <= 0`. |

*Catatan: Nilai parsial diberikan jika fungsi sudah benar pada sebagian kasus uji. TODO yang tidak dikerjakan mendapat nilai 0.*

---

## Cara Menjalankan dan Menguji Exam 2 (Visual Studio Code)

Seperti pada Exam 1, ada dua jenis eksekusi yang berbeda: menjalankan **Program Utama** untuk melihat output langsung di terminal, dan menjalankan **Test Otomatis** untuk memeriksa apakah kode sudah memenuhi seluruh ketentuan tugas. Exam 2 tidak memerlukan argumen maupun *environment variable* tambahan.

| Konfigurasi | File yang Dijalankan | Fungsi |
|---|---|---|
| **Exam 2** | [exam2_main.dart](./exam2_main.dart) | Melihat hasil output program di terminal/console |
| **Test Exam 2** | [exam2_test.dart](../../test/exam2_test.dart) | Memeriksa apakah kode memenuhi ketentuan tugas |

### Pilihan 1 — Menggunakan Integrated Terminal VS Code

Buka **Integrated Terminal VS Code** (**Terminal > New Terminal**), lalu jalankan perintah berikut:

1. **Menjalankan Program Utama (`Exam 2`):**

   ```bash
   dart run bin/exam2/exam2_main.dart
   ```

   Jika seluruh TODO pada `exam2.dart` sudah benar, terminal akan menampilkan keluaran berikut:

   ```text
   Dua adalah bilangan Genap
   Tiga adalah bilangan Ganjil
   10 -> [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
   1 -> [1]
   0 -> []
   -1 -> []
   true
   ****
   ***
   **
   *
   ```

2. **Menjalankan Test Otomatis (`Test Exam 2`):**

   ```bash
   dart test test/exam2_test.dart
   ```

   Pastikan ketiga test (`Exam 2 - TODO 1`, `Exam 2 - TODO 2`, dan `Exam 2 - TODO 3`) berstatus lulus.

### Pilihan 2 — Menggunakan Menu Run and Debug di Visual Studio Code

Proyek ini sudah menyediakan konfigurasi di file [launch.json](../../.vscode/launch.json).

1. **Menjalankan Program Utama (`Exam 2`):**
   - Buka menu **Run and Debug** di sidebar Visual Studio Code (`Ctrl+Shift+D`).
   - Pilih konfigurasi **`Exam 2`** pada dropdown.
   - Klik tombol **Run** (ikon segitiga hijau) atau tekan `F5`.
2. **Menjalankan Test Otomatis (`Test Exam 2`):**
   - Pada menu **Run and Debug**, pilih konfigurasi **`Test Exam 2`**.
   - Klik tombol **Run** (`F5`).
   - Pastikan ketiga pengujian berstatus lulus (*passed*).
