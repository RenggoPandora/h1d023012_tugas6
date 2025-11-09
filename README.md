RENGGO HARYA PANDORA
H1D023012
SHIFT B
SHIFT H

## Proses Passing Data dari Form ke Tampilan

### 1. **Persiapan di Halaman Form (form_data.dart)**

#### a. Membuat Controller untuk Input
```dart
final _namaController = TextEditingController();
final _nimController = TextEditingController();
final _tahunLahirController = TextEditingController();
```
- `TextEditingController` digunakan untuk mengambil nilai dari TextField
- Setiap input field memiliki controller sendiri

#### b. Mengambil Data dari TextField
```dart
TextFormField(
  controller: _namaController,
  decoration: const InputDecoration(
    border: OutlineInputBorder(),
    hintText: 'Masukkan Nama',
  ),
)
```
- Controller di-attach ke TextField untuk menangkap input user
- Data dapat diambil dengan memanggil `_namaController.text`

#### c. Passing Data Saat Navigasi
```dart
void _simpanData() {
  if (_formKey.currentState!.validate()) {
    Navigator.push(
      context,
      MaterialPageRoute(
        builder: (context) => TampilData(
          nama: _namaController.text,           // Data Nama
          nim: _nimController.text,              // Data NIM
          tahunLahir: int.parse(_tahunLahirController.text), // Data Tahun Lahir
        ),
      ),
    );
  }
}
```
**Penjelasan:**
- `Navigator.push()` digunakan untuk berpindah halaman
- Data dikirim melalui **constructor** widget `TampilData`
- `_namaController.text` mengambil nilai dari input Nama
- `_nimController.text` mengambil nilai dari input NIM
- `int.parse(_tahunLahirController.text)` mengkonversi string tahun lahir menjadi integer

---

### 2. **Menerima Data di Halaman Tampilan (tampil_data.dart)**

#### a. Deklarasi Property untuk Menerima Data
```dart
class TampilData extends StatelessWidget {
  final String nama;
  final String nim;
  final int tahunLahir;

  const TampilData({
    super.key,
    required this.nama,
    required this.nim,
    required this.tahunLahir,
  });
```
**Penjelasan:**
- Property `nama`, `nim`, dan `tahunLahir` dideklarasikan sebagai `final`
- Menggunakan `required` untuk memastikan data harus dikirim saat membuat widget
- Data yang dikirim dari `FormData` akan diterima di sini

#### b. Memproses Data yang Diterima
```dart
int _hitungUmur() {
  final tahunSekarang = DateTime.now().year;
  return tahunSekarang - tahunLahir;
}
```
- Data `tahunLahir` yang diterima digunakan untuk menghitung umur
- `DateTime.now().year` mendapatkan tahun saat ini

#### c. Menampilkan Data
```dart
Text(
  'Nama saya $nama, NIM $nim, dan umur saya adalah ${_hitungUmur()}',
  style: const TextStyle(fontSize: 18, fontWeight: FontWeight.w500),
  textAlign: TextAlign.center,
)
```
- Menggunakan string interpolation (`$nama`, `$nim`, `${_hitungUmur()}`)
- Data ditampilkan dalam format yang sudah ditentukan

---

## Alur Passing Data (Diagram)

```
┌────────────────────────────────────────────────────────────────────┐
│                     FORM DATA PAGE                                 │
│  ┌───────────────────────────────────────────────────────────┐     │
│  │  1. User mengisi form:                                    │     │
│  │     - Nama (TextField dengan _namaController)             │     │
│  │     - NIM (TextField dengan _nimController)               │     │
│  │     - Tahun Lahir (TextField dengan _tahunLahirController)│     │
│  └───────────────────────────────────────────────────────────┘     │
│                           ↓                                        │
│  ┌───────────────────────────────────────────────────────────┐     │
│  │  2. User klik tombol "Simpan"                             │     │
│  │     - Validasi form                                       │     │
│  │     - Ambil data dari controller                          │     │
│  └───────────────────────────────────────────────────────────┘     │
│                           ↓                                        │
│  ┌───────────────────────────────────────────────────────────┐     │
│  │  3. Navigator.push() dengan parameter:                    │     │
│  │     - nama: _namaController.text                          │     │
│  │     - nim: _nimController.text                            │     │
│  │     - tahunLahir: int.parse(_tahunLahirController.text)   │     │
│  └───────────────────────────────────────────────────────────┘     │
└────────────────────────────────────────────────────────────────────┘
                           ↓
                  PASSING DATA VIA CONSTRUCTOR
                           ↓
┌────────────────────────────────────────────────────────────────────┐
│                   TAMPIL DATA PAGE                                 │
│  ┌───────────────────────────────────────────────────────────┐     │
│  │  4. TampilData widget menerima data via constructor:      │     │
│  │     - final String nama                                   │     │
│  │     - final String nim                                    │     │
│  │     - final int tahunLahir                                │     │
│  └───────────────────────────────────────────────────────────┘     │
│                           ↓                                        │
│  ┌───────────────────────────────────────────────────────────┐     │
│  │  5. Proses data:                                          │     │
│  │     - Hitung umur = tahun sekarang - tahunLahir           │     │
│  └───────────────────────────────────────────────────────────┘     │
│                           ↓                                        │
│  ┌───────────────────────────────────────────────────────────┐     │
│  │  6. Tampilkan hasil:                                      │     │
│  │     "Nama saya [nama], NIM [nim],                         │     │
│  │      dan umur saya adalah [umur]"                         │     │
│  └───────────────────────────────────────────────────────────┘     │
└────────────────────────────────────────────────────────────────────┘
```

---

## Konsep

### 1. **TextEditingController**
- Digunakan untuk mengelola dan mengambil nilai dari TextField
- Harus di-dispose ketika tidak digunakan untuk menghindari memory leak

### 2. **Navigator.push()**
- Metode untuk navigasi ke halaman baru
- Menambahkan halaman baru ke stack navigasi
- User dapat kembali dengan tombol back

### 3. **Constructor Parameters**
- Cara paling umum untuk passing data antar widget di Flutter
- Data dikirim saat widget dibuat
- Menggunakan `required` untuk parameter wajib

### 4. **Widget Lifecycle**
- `StatefulWidget` untuk halaman form (karena ada perubahan state)
- `StatelessWidget` untuk halaman tampil (hanya menampilkan data)

---

## Screenshot Aplikasi

### 1. Halaman Input Data
![Form Input](INPUT_DATA.png)

*Form untuk input Nama, NIM, dan Tahun Lahir*

### 2. Halaman Tampil Data
![Tampil Data](PERKENALAN.png)

*Menampilkan hasil dengan perhitungan umur otomatis*

---
