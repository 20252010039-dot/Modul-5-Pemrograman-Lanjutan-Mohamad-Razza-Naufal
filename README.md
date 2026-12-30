# Modul 5 - Tipe Data dan Casting Python

Repository ini berisi contoh dan latihan praktikum Modul 5 tentang **tipe data** dan **casting** (mengubah nilai dari satu tipe data ke tipe data lain) menggunakan Python.

Materi di dalamnya dibuat bertahap. Kamu bisa membaca kode sumber dan menjalankan setiap file untuk melihat hasilnya.

## Materi yang dipelajari

- Tipe data dasar: integer (`int`), desimal (`float`), teks (`str`), dan boolean (`bool`).
- Casting implisit: Python mengubah tipe data secara otomatis saat diperlukan.
- Casting eksplisit: mengubah tipe data secara langsung dengan fungsi seperti `int()`, `float()`, `str()`, dan `bool()`.
- Menerima input pengguna dan mengubahnya agar bisa diproses sebagai angka.
- Konversi kumpulan data menjadi list, tuple, set, atau dictionary.
- Menangani kesalahan konversi menggunakan `try` dan `except`.
- Latihan casting untuk menyimpan data pengguna dan menghitung luas persegi panjang.

## Daftar file

| File | Isi |
| --- | --- |
| `TipeData.py` | Contoh tipe data dasar. |
| `CastingImplisit.py` | Contoh konversi tipe data otomatis oleh Python. |
| `CastingEksplisit.py` | Mengubah teks menjadi angka desimal dengan `float()`. |
| `CastingInt().py` | Mengubah teks menjadi bilangan bulat dengan `int()`. |
| `CastingPloat().py` | Contoh konversi teks menjadi angka desimal. |
| `CastingStr().py` | Mengubah angka menjadi teks dengan `str()`. |
| `CastingBool().py` | Mengubah nilai menjadi boolean dengan `bool()`. |
| `CastingInput.py` | Menerima input angka dan mengubahnya menjadi integer. |
| `KonversiList().py` | Mengubah teks menjadi list karakter. |
| `KonversiTuple().py` | Mengubah list menjadi tuple. |
| `KonversiSet().py` | Mengubah list menjadi set untuk menghilangkan duplikasi. |
| `KonversiDict().py` | Mengubah pasangan data menjadi dictionary. |
| `ErrorHandeling.py` | Menangani kegagalan konversi dengan `try` dan `except`. |
| `LatihanCasting.py` | Meminta data pengguna, mengubah tipe data, dan menyimpannya dalam dictionary. |
| `LatihanCasting2.py` | Menghitung luas persegi panjang dari input pengguna. |

## Persiapan

Kamu memerlukan **Python 3** yang sudah terpasang di komputer.

Untuk memastikan Python tersedia, buka Terminal atau Command Prompt lalu jalankan:

```bash
python --version
```

Pada beberapa komputer, perintahnya mungkin:

```bash
py --version
```

## Cara menjalankan program

1. Buka folder project ini di editor kode, misalnya Visual Studio Code.
2. Buka Terminal di folder project.
3. Jalankan salah satu file dengan perintah berikut:

   ```bash
   python TipeData.py
   ```

   Jika perintah `python` tidak tersedia di Windows, coba:

   ```bash
   py TipeData.py
   ```

4. Untuk program yang meminta data, ketik jawaban di Terminal lalu tekan Enter.

Nama beberapa file berisi tanda kurung, jadi gunakan tanda petik saat menjalankannya:

```bash
python "CastingInt().py"
```

## Hal penting untuk pemula

- Hasil dari `input()` selalu berupa teks (`str`), termasuk jika kamu mengetik angka.
- Gunakan `int()` untuk mengubah teks angka bulat, misalnya `"20"`, menjadi angka `20`.
- Gunakan `float()` untuk mengubah teks angka desimal, misalnya `"2.5"`, menjadi angka desimal.
- Jika teks berisi huruf yang bukan angka, konversi dengan `int()` atau `float()` dapat menghasilkan error.
- Gunakan `str()` jika angka perlu digabungkan dengan teks.
- `set` menghilangkan nilai yang sama dan tidak menjamin urutan anggotanya.

## Contoh singkat

```python
umur_teks = input("Masukkan umur: ")
umur = int(umur_teks)

print("Umur tahun depan:", umur + 1)
```

Pada contoh tersebut, `input()` menerima umur sebagai teks, lalu `int()` mengubahnya menjadi angka agar bisa ditambah.
