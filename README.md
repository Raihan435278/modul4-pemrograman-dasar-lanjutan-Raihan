# Modul 4: Modul dan Package Python

Folder ini berisi contoh dan latihan dasar untuk belajar menggunakan **module** dan **package** di Python. Materi menunjukkan cara memakai kode bawaan Python, membuat module sendiri, mengelompokkan module dalam package, dan menggunakan paket tambahan.

## Persiapan

Pastikan Python sudah terpasang. Buka terminal di folder ini, lalu jalankan file yang ingin dipelajari dengan perintah:

```bash
python nama_file.py
```

Contohnya:

```bash
python ImportModul_math.py
```

Di beberapa komputer, perintahnya mungkin `python3` atau `py`:

```bash
py ImportModul_math.py
```

## Isi folder

### Module bawaan Python

Module bawaan sudah tersedia bersama Python, jadi tidak perlu dipasang lagi.

- `ImportModul_math.py` dan `LatihanImportMath.py` memperkenalkan module `math`, seperti akar kuadrat, sinus, dan faktorial.
- `PaketModulBawaan.py` memakai module `math` dan `datetime`.
- `LatihanImportDateTime.py` menampilkan tanggal/waktu dan menghitung selisih hari.
- `ImportModul_BuiltIn.py` adalah contoh singkat penggunaan `math`.

Perlu diingat, fungsi trigonometri seperti `math.sin()` menggunakan sudut dalam radian. Pada latihan, `math.radians()` digunakan untuk mengubah derajat menjadi radian.

### Module buatan sendiri

- `matematika.py` berisi fungsi untuk tambah, kurang, kali, dan bagi.
- `main.py` mengimpor `matematika.py`, meminta masukan angka, lalu menjalankan operasi yang dipilih.
- `AliasingModul.py` menunjukkan cara memberi nama pendek pada module menggunakan `as`.

Contoh:

```python
import matematika as m

print(m.tambah(5, 7))
```

Jalankan program kalkulator dengan:

```bash
python main.py
```

### Package buatan sendiri

Folder `my_package` mengelompokkan module. File `my_package/modul1.py` berisi fungsi `halo()`, sedangkan `main_package.py` mengimpor dan menjalankan fungsi tersebut.

```bash
python main_package.py
```

### Paket tambahan

`InstalPaketPIP.py` dan `TestRequest.py` menggunakan paket `requests` untuk mengirim permintaan ke situs web. Paket ini perlu dipasang terlebih dahulu:

```bash
python -m pip install requests
```

Lalu, jalankan contoh yang diinginkan:

```bash
python InstalPaketPIP.py
```

Contoh yang mengakses internet memerlukan koneksi jaringan. Jika gagal, periksa koneksi internet atau apakah situs tujuan dapat dijangkau.

## Istilah penting

- **Module**: file Python (`.py`) yang berisi kode dan dapat digunakan dari file lain.
- **Package**: folder yang mengelompokkan module-module Python.
- **`import`**: perintah untuk menggunakan module atau package.
- **`pip`**: alat untuk memasang paket Python tambahan.

## Saran belajar

Mulailah dari `ImportModul_math.py`, kemudian pelajari `matematika.py` dan `main.py`. Setelah memahami cara mengimpor file, coba jalankan `main_package.py`. Jalankan satu file latihan pada satu waktu dan perhatikan masukan serta hasil yang ditampilkan.
