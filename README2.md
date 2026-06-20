# Manipulasi Citra Digital Menggunakan OpenCV

## Nama Mahasiswa

Dinda Aliya Nabilah
452024618082
TI/5 C1

## Deskripsi Singkat Project

Project ini bertujuan untuk mempelajari berbagai teknik manipulasi citra digital menggunakan Python dan OpenCV. Teknik yang diterapkan meliputi pembacaan citra, konversi warna BGR ke RGB, resize citra, image blending, image negative, transformasi logaritmik, dan transformasi gamma.

## Citra yang Digunakan

* Citra 1 : Gambar Pemandangan
* Citra 2 : Gambar Bunga Matahari

## Library yang Digunakan

* OpenCV (cv2)
* NumPy
* Matplotlib

## Cara Menjalankan Notebook

1. Buka file notebook pada Google Colab atau Jupyter Notebook.
2. Install library yang diperlukan jika belum tersedia.
3. Upload citra yang akan digunakan (`image1.jpg` dan `image2.jpg`).
4. Jalankan setiap cell secara berurutan.
5. Amati hasil manipulasi citra dan analisis yang dihasilkan.

## Struktur Folder Project

```text
manipulasi-citra-digital/
│
├── notebook/
│   └── image_manipulation.ipynb
│
├── images/
│   ├── image1.jpg
│   └── image2.jpg
│
├── report/
│   └── laporan.pdf
│
├── README.md
└── requirements.txt
```

## Ringkasan Hasil Eksperimen

* Konversi BGR ke RGB berhasil menampilkan warna citra dengan benar pada Matplotlib.
* Resize digunakan untuk menyamakan ukuran kedua citra sebelum proses blending.
* Image blending berhasil menggabungkan dua citra dengan tingkat dominasi sesuai bobot yang diberikan.
* Image negative menghasilkan pembalikan intensitas pixel sehingga area terang menjadi gelap dan sebaliknya.
* Transformasi logaritmik meningkatkan detail pada area gelap citra.
* Transformasi gamma menunjukkan bahwa nilai gamma < 1 mencerahkan citra, sedangkan gamma > 1 menggelapkan citra.

## Kesimpulan Singkat

Setiap teknik manipulasi citra memberikan efek yang berbeda terhadap tampilan visual citra. Melalui praktikum ini dapat dipahami bahwa perubahan nilai pixel berpengaruh langsung terhadap brightness, contrast, dan detail citra sehingga pemilihan teknik harus disesuaikan dengan kebutuhan pengolahan citra.
