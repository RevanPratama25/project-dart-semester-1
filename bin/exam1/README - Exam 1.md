# Exam 1 — Dart Fundamental

[← Kembali ke Halaman Utama](../../README.md)

Pada Exam 1, kalian akan melatih pemahaman dasar Dart: deklarasi variabel dan tipe data, operasi aritmetika pada fungsi, serta konversi tipe data dan penanganan error (*exception*).

## Ketentuan Pengerjaan

Agar kode dapat dijalankan dan dinilai dengan benar, perhatikan aturan berikut:

1. **Jangan mengubah fungsi `main()`** di dalam file [exam1_main.dart](./exam1_main.dart).
2. **Jangan mengubah nama fungsi, nama variabel, parameter, atau struktur fungsi** yang sudah tersedia di [exam1.dart](./exam1.dart).
3. **Jangan membuat fungsi tambahan** di luar tugas yang diminta.
4. **Jangan mengubah, menghapus, atau memindahkan** struktur folder maupun file konfigurasi proyek.
5. **Kerjakan seluruh TODO di dalam file [exam1.dart](./exam1.dart)** pada area antara komentar `// TODO ...` dan `// End of TODO ...`.

---

## Instruksi Tugas

Buka file [exam1.dart](./exam1.dart) dan lengkapi ketiga TODO berikut.

### TODO 1 — Deklarasi Variabel (Bobot: 15)

Di dalam fungsi `studentInfo()`, inisialisasi tiga variabel yang sudah disediakan dengan ketentuan:

- `name` (`String`): isi dengan **nama lengkap Anda sesuai data peserta didik di sekolah**.
- `favNumber` (`int`): isi dengan angka favorit Anda dalam rentang **1 sampai 10**.
- `isRabbaaniiStudent` (`bool`): isi dengan nilai **`true`**.

> [!IMPORTANT]
> Pastikan penulisan nilai `name` di file `exam1.dart` sama persis (termasuk huruf besar/kecil dan spasi) dengan nama yang Anda masukkan saat menjalankan konfigurasi atau perintah **Exam 1** dan **Test Exam 1**.

#### Contoh 1

- Nilai variabel:
  - `name` = `'Abdullah Fikri'`
  - `favNumber` = `10`
  - `isRabbaaniiStudent` = `true`
- Keluaran pengecekan pada `exam1_main.dart`: `true`

---

### TODO 2 — Menghitung Luas Lingkaran (Bobot: 15)

Perbaiki fungsi `circleArea(num r)` agar dapat menghitung luas lingkaran berdasarkan jari-jari `r` dan mengembalikan hasilnya dalam tipe data **`double`**.

Rumus luas lingkaran:

$$\text{Luas} = \pi \times r \times r$$

Gunakan konstanta `pi` yang sudah disediakan di dalam fungsi `circleArea`.

Ketentuan tambahan:

- Jika `r < 0` (jari-jari bernilai negatif), fungsi harus mengembalikan **`0.0`** (bertipe `double`).
- Jika `r == 0`, hasil luasnya adalah **`0.0`** (bertipe `double`).

#### Contoh Input dan Output

| Contoh | Masukan (`r`) | Keluaran |
|---|---|---|
| Contoh 1 | `7` | `153.93804002589985` |
| Contoh 2 | `20` | `1256.6370614359173` |
| Contoh 3 | `0` | `0.0` |
| Contoh 4 | `-10` | `0.0` |

---

### TODO 3 — Konversi String ke Integer (Bobot: 20)

Perbaiki fungsi `parseAndAddOne(String? input)` agar memproses input bertipe `String?` (bisa bernilai teks atau `null`) dengan aturan berikut:

1. Jika `input` bernilai `null`, langsung kembalikan **`null`**.
2. Jika `input` tidak `null`, ubah nilai `String` menjadi `int` menggunakan `int.parse()`.
3. Jika konversi berhasil, tambahkan angka **`1`** ke hasil konversi tersebut lalu kembalikan nilainya.
4. Jika `input` tidak dapat diubah menjadi angka (misalnya huruf `'a'`, `'abc'`, atau teks kosong `''`), tangani error-nya dan lempar `Exception` dengan pesan persis: **`Input harus berupa angka`**.

#### Contoh Input dan Output

| Contoh | Masukan (`input`) | Keluaran |
|---|---|---|
| Contoh 1 | `'1'` | `2` |
| Contoh 2 | `'10'` | `11` |
| Contoh 3 | `'-5'` | `-4` |
| Contoh 4 | `null` | `null` |
| Contoh 5 | `'a'` | Melempar `Exception: Input harus berupa angka` |
| Contoh 6 | `''` (string kosong) | Melempar `Exception: Input harus berupa angka` |

---

## Indikator Penilaian Exam 1

Total bobot untuk Exam 1 adalah **50** dari total 100 nilai proyek:

| Komponen | Bobot | Indikator Penilaian |
|---|---|---|
| TODO 1 | 15 | Ketiga variabel memiliki tipe data tepat (`String`, `int`, `bool`), `favNumber` bernilai 1–10, `isRabbaaniiStudent` bernilai `true`, dan `name` sesuai identitas peserta didik. |
| TODO 2 | 15 | Fungsi `circleArea` mengembalikan tipe `double`, menghitung luas lingkaran dengan rumus $\pi \times r \times r$, dan mengembalikan `0.0` jika `r < 0`. |
| TODO 3 | 20 | Fungsi `parseAndAddOne` mengembalikan `null` jika input `null`, mengonversi string angka dan menambah `1`, serta melempar `Exception('Input harus berupa angka')` untuk input non-angka atau string kosong. |

*Catatan: Nilai parsial diberikan jika fungsi sudah benar pada sebagian kasus uji. TODO yang tidak dikerjakan mendapat nilai 0.*

---

## Cara Menjalankan dan Menguji Exam 1 (Visual Studio Code)

Terdapat **dua jenis eksekusi** dengan tujuan berbeda:

| Aspek | Menjalankan Program Utama (`Exam 1`) | Menjalankan Test Otomatis (`Test Exam 1`) |
|---|---|---|
| File yang dijalankan | [exam1_main.dart](./exam1_main.dart) | [exam1_test.dart](../../test/exam1_test.dart) |
| Tujuan | Melihat hasil output program langsung di terminal/console | Memeriksa apakah kode memenuhi seluruh ketentuan tugas |
| Cara mengirim nama Anda | Melalui **Arguments pada konfigurasi VS Code** (atau argumen CLI) | Melalui **Environment Variables pada konfigurasi VS Code** (`NAME`) |

> [!WARNING]
> Nilai nama yang Anda masukkan pada **Arguments** (`Exam 1`), **Environment Variable `NAME`** (`Test Exam 1`), dan variabel **`name`** di `exam1.dart` **harus sama persis**.

### Pilihan 1 — Menggunakan Integrated Terminal VS Code

Buka **Integrated Terminal VS Code** (**Terminal > New Terminal**), lalu jalankan perintah berikut sesuai kebutuhan:

1. **Menjalankan Program Utama (`Exam 1`):**

   ```bash
   dart run bin/exam1/exam1_main.dart "Nama Lengkap"
   ```

   *(Ganti `"Nama Lengkap"` dengan nama lengkap Anda sesuai nilai variabel `name` di `exam1.dart`.)*

   Jika seluruh TODO pada `exam1.dart` sudah benar, terminal akan menampilkan keluaran berikut:

   ```text
   true
   153.93804002589985
   1256.6370614359173
   0.0
   0.0
   2
   null
   Exception: Input harus berupa angka
   ```

2. **Menjalankan Test Otomatis (`Test Exam 1` — PowerShell):**

   Environment variable `NAME` diperlukan agar file test dapat memeriksa kesesuaian variabel `name` milik peserta didik pada TODO 1.

   ```powershell
   $env:NAME = "Nama Lengkap"
   dart test test/exam1_test.dart
   ```

   *(Ganti `"Nama Lengkap"` dengan nama lengkap Anda. Pastikan ketiga test — `Exam 1 - TODO 1`, `Exam 1 - TODO 2`, dan `Exam 1 - TODO 3` — lulus.)*

### Pilihan 2 — Menggunakan Menu Run and Debug di Visual Studio Code

Proyek ini sudah menyediakan konfigurasi siap pakai dengan dialog input nama di dalam file [launch.json](../../.vscode/launch.json).

1. **Menjalankan Program Utama (`Exam 1`):**
   - Buka menu **Run and Debug** di sidebar Visual Studio Code (`Ctrl+Shift+D`).
   - Pilih **`Exam 1`** pada dropdown konfigurasi, lalu klik tombol **Run** (ikon segitiga hijau) atau tekan `F5`.
   - Saat kotak dialog input muncul di bagian atas VS Code, masukkan nama lengkap Anda (harus sama persis dengan variabel `name` di `exam1.dart`), lalu tekan `Enter`. Nilai tersebut otomatis diteruskan melalui **Arguments** konfigurasi VS Code.
2. **Menjalankan Test Otomatis (`Test Exam 1`):**
   - Pada menu **Run and Debug**, pilih **`Test Exam 1`** lalu klik **Run** (`F5`).
   - Saat kotak dialog input muncul, masukkan nama lengkap Anda yang sama persis dengan variabel `name` di `exam1.dart`, lalu tekan `Enter`. Nilai tersebut otomatis diteruskan ke **Environment Variable `NAME`**.
   - Pastikan seluruh pengujian berstatus lulus (*passed*).
