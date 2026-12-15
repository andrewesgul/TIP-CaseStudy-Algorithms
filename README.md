# TIP Case Study Algorithms

Aplikasi pembelajaran interaktif untuk menghubungkan konsep algoritma dengan studi kasus **Manajemen Inventaris Gudang**.

## Studi kasus

Petugas gudang perlu:
1. Mengurutkan produk berdasarkan jumlah stok agar produk dengan stok rendah mudah dikenali.
2. Mencari produk tertentu berdasarkan kode barang.

## Algoritma yang digunakan

### 1. Merge Sort — Divide and Conquer
- **Divide:** membagi rentang data menjadi dua bagian.
- **Conquer:** mengurutkan masing-masing bagian secara rekursif.
- **Combine:** menggabungkan bagian yang telah terurut.
- Kompleksitas waktu: **O(n log n)**.
- Kompleksitas ruang: **O(n)**.

### 2. Binary Search — Decrease and Conquer
- Memeriksa elemen tengah dari rentang pencarian.
- Membandingkan kode tengah dengan kode target.
- Mengeliminasi setengah rentang yang tidak mungkin berisi target.
- Mengulangi proses sampai data ditemukan atau rentang habis.
- Kompleksitas waktu: **O(log n)** untuk data yang sudah terurut.
- Kompleksitas ruang: **O(1)** untuk implementasi iteratif.

> Binary Search memerlukan data yang sudah terurut berdasarkan atribut pencarian. Dalam simulasi ini, data produk diurutkan berdasarkan kode sebelum pencarian dilakukan.

## Fitur aplikasi
- Visualisasi langkah demi langkah untuk Merge Sort dan Binary Search.
- Kontrol Play/Pause, Previous, Next, Reset, dan kecepatan simulasi.
- Penjelasan setiap langkah dan indikator progres.
- Data inventaris contoh yang sama untuk kedua algoritma.
- Kolom target untuk mencoba pencarian kode produk lain.
- Ringkasan strategi dan kompleksitas algoritma.

## Menjalankan aplikasi

Aplikasi dibuat menggunakan HTML, CSS, dan JavaScript murni tanpa dependensi eksternal. Dataset dipisahkan ke dalam `data.js` sebagai sumber data yang dibaca aplikasi, serta tersedia dalam format CSV di `data/inventory.csv` untuk diperiksa atau diedit.

1. Pastikan `index.html` dan `data.js` berada dalam satu folder, serta folder `data/` berisi `inventory.csv`.
2. Buka file `index.html` di browser modern. Jangan memindahkan `data.js` terpisah dari `index.html`.
3. Atau clone repository:

```bash
git clone https://github.com/andrewesgul/TIP-CaseStudy-Algorithms.git
cd TIP-CaseStudy-Algorithms
```

Kemudian buka `index.html` di browser.

## GitHub Pages

Untuk menerbitkan aplikasi:
1. Buka **Settings → Pages**.
2. Pada **Build and deployment**, pilih **Deploy from a branch**.
3. Pilih branch **main** dan folder **/(root)**.
4. Klik **Save**.

Setelah proses deployment selesai, aplikasi dapat diakses di:

https://andrewesgul.github.io/TIP-CaseStudy-Algorithms/

## Struktur repository

```
TIP-CaseStudy-Algorithms/
├── index.html
├── data.js
├── data/
│   └── inventory.csv
└── README.md
```

## Tujuan pembelajaran

- **Divide and Conquer** menyelesaikan submasalah dengan membagi masalah menjadi bagian-bagian lebih kecil, kemudian menggabungkan hasilnya.
- **Decrease and Conquer** menyederhanakan masalah dengan mengurangi ukuran masalah, lalu melanjutkan proses pada bagian yang tersisa.

---
Media pembelajaran untuk mata kuliah **Topics in Programming**.
