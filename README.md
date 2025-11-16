# Praktikum-4
# Tugas Pemrograman Pertemuan 9
# nama : sona widyanto
# nim : 312510321
# kelas : TI.25.C5



# Program Manajemen Nilai Mahasiswa

Program ini dibuat untuk mengelola data nilai mahasiswa, mulai dari input nama dan nilai, perhitungan nilai akhir, hingga menampilkan daftar nilai dalam bentuk tabel.

---

##  **Flowchart Program**

```
           +-----------------------+
           |   Mulai Program       |
           +----------+------------+
                      |
                      v
         +------------+-------------+
         | Input Nama Mahasiswa     |
         +------------+-------------+
                      |
                      v
     +----------------+----------------+
     | Input Nilai: Tugas, UTS, UAS    |
     +----------------+----------------+
                      |
                      v
       +--------------+------------------+
       | Hitung Nilai Akhir:             |
       | (Tugas*0.3)+(UTS*0.35)+(UAS*0.35)|
       +--------------+------------------+
                      |
                      v
        +-------------+--------------+
        | Simpan Data ke List        |
        +-------------+--------------+
                      |
                      v
         +------------+-------------+
         | Tambah Data Lagi? (y/t)  |
         +------+------+------------+
                |            |
                v            v
         (y) Kembali    (t) Tampilkan
           ke Input        Tabel
                              |
                              v
                   +----------+-----------+
                   | Tampilkan Semua Data |
                   +----------+-----------+
                              |
                              v
                      +-------+-------+
                      |   Selesai     |
                      +---------------+
```

---

##  **Penjelasan Program**

### 1. **Input Data Mahasiswa**

Program meminta pengguna memasukkan:

* Nama mahasiswa
* Nilai Tugas (0–100)
* Nilai UTS (0–100)
* Nilai UAS (0–100)

Setiap input disimpan sebagai satu objek data mahasiswa.

---

### 2. **Perhitungan Nilai Akhir**

Rumus nilai akhir:

```
NilaiAkhir = (Tugas * 0.30) + (UTS * 0.35) + (UAS * 0.35)
```

Nilai akhir dihitung otomatis setelah semua nilai dimasukkan.

---

### 3. **Menyimpan Data ke Dalam List**

Semua data (nama, tugas, uts, uas, nilai akhir) disimpan ke dalam list berformat dictionary, misalnya:

```python
{
    "nama": "sona",
    "tugas": 85,
    "uts": 75,
    "uas": 80,
    "akhir": 79.75
}
```

---

### 4. **Pengulangan Input Data**

Program memberikan opsi:

```
Tambah data lagi? (y/t)
```

* Jika **y**, kembali ke input awal
* Jika **t**, lanjut ke tampilan tabel

---

### 5. **Menampilkan Tabel Nilai Mahasiswa**

Setelah selesai input, program akan menampilkan daftar nilai akhir dalam bentuk tabel seperti berikut:

```
No.  Nama      Tugas   UTS    UAS    Nilai Akhir
1    sona      85.00   75.00  80.00  79.75
2    daryoto   90.00   80.00  81.00  83.35
...
```

Format tabel dibuat rapih dengan perataan menggunakan format string.

---

 **Kesimpulan**

Program ini membantu pengguna:

* Menginput banyak data mahasiswa
* Menghitung nilai akhir secara otomatis
* Menampilkan rekap nilai dalam bentuk tabel yang terstruktur
