# Penghitung Kendaraan pada Video CCTV dengan YOLOv8 dan Tracking

![Demo deteksi dan penghitungan kendaraan](outputs/demo_siang.gif)

## Ringkasan

Sistem offline yang mendeteksi, melacak, dan menghitung kendaraan (motor, mobil, bus, truk) pada video CCTV kamera diam. Setiap kendaraan diberi ID tetap, lalu dihitung sekali saat melintasi garis virtual berbentuk segmen di satu ruas jalan. Proyek ini membandingkan YOLOv8 pretrained (baseline) dengan model yang di-fine-tune pada dataset CCTV, dan mengukur error hitungan terhadap hitungan manual pada dua video 60 detik (siang dan malam).

## Hasil Utama

Hitungan total kendaraan dan error persen terhadap hitungan manual:

| Video | Manual | Baseline | Fine-tuned (960) | Error baseline | Error fine-tuned |
|---|---|---|---|---|---|
| Siang | 54 | 44 | 46 | 18,5% | 14,8% |
| Malam | 44 | 19 | 37 | 56,8% | 15,9% |

Per jenis kendaraan:

| Video | Jenis | Manual | Baseline | Fine-tuned |
|---|---|---|---|---|
| Siang | Motor | 35 | 28 | 28 |
| Siang | Mobil | 19 | 16 | 17 |
| Malam | Motor | 40 | 10 | 31 |
| Malam | Mobil | 4 | 7 | 4 |

Model fine-tuned tidak membaik secara merata. Pada video malam, perbaikannya besar, terutama pada motor (dari 10 menjadi 31 dari 40). Pada video siang, perbaikannya kecil, dan jumlah motor tetap sama dengan baseline.

Pada folder test dataset, model fine-tuned mencapai mAP50 0,948 dan mAP50-95 0,791. Motor tetap menjadi kelas terlemah dengan mAP50-95 0,684.

Target error di bawah 15% tercapai pada video siang (14,8%), tetapi belum tercapai pada video malam (15,9%). Hasil ini dilaporkan apa adanya.

## Keterbatasan Penting

- Hanya dua video 60 detik dengan satu garis per video, sehingga hasil belum bisa digeneralisasi.
- Hitungan manual siang dilakukan setelah sebagian kendaraan terlihat dalam frame yang sudah memuat kotak model, sehingga ada kemungkinan bias.
- Model fine-tuned dipilih berdasarkan angka validasi dan test. Selisih antara eksperimen A dan B kecil, dan hanya dilatih sekali dengan satu seed. Angka test juga ikut dipakai untuk memilih model, sehingga angkanya tidak sepenuhnya independen.
- Dataset kemungkinan berasal dari satu atau sedikit lokasi kamera, dan kelasnya hanya bus, car, motorcycle, dan truck. Kendaraan seperti bajaj, angkot, roda tiga, dan pickup sering salah dikelompokkan.
- Garis hitung hanya satu segmen di satu ruas jalan. Kendaraan di lengan jalan lain tidak dihitung.

## Data

### Dataset training

- **Nama:** vehicle cctv Computer Vision Model
- **Pembuat:** Mades Workspace
- **Sumber:** https://universe.roboflow.com/mades-workspace-oncz0/vehicle-cctv-tmczl
- **Lisensi:** CC BY 4.0
- **Jumlah gambar:** 2.544, semuanya berlabel
- **Pembagian:** train 1.781, valid 381, test 382
- **Kelas:** bus, car, motorcycle, truck
- **Karakter:** gambar kamera diam dari atas jalan raya, kendaraan kecil dan banyak. Dataset kemungkinan berasal dari satu atau sedikit lokasi kamera.

### Video evaluasi

- **video1_siang_60s.mp4:** siang hari, kamera pemantau lalu lintas, 1920x1080, 60 detik.
- **video1_malam_60s.mp4:** malam hari, kamera pemantau lalu lintas, 60 detik.

Video berasal dari lokasi yang berbeda dari dataset training. Video tidak diunggah ke repositori ini karena alasan privasi dan ukuran.

## Metode

Sistem bekerja dalam tiga tahap untuk setiap frame:

1. **Deteksi.** YOLOv8 mencari kendaraan dan memberi kotak pembatas beserta kelasnya.
2. **Tracking.** ByteTrack memberi ID tetap pada setiap kendaraan, sehingga kendaraan yang sama dikenali di frame berikutnya.
3. **Penghitungan.** Posisi tengah kotak setiap kendaraan dipantau. Kendaraan dihitung sekali saat titik tengahnya berpindah dari satu sisi garis ke sisi lainnya.

### Garis hitung

Garis dibuat sebagai segmen pendek di satu ruas jalan, bukan garis penuh, agar kendaraan yang berputar di bundaran tidak ikut terhitung. Posisi garis dinyatakan sebagai proporsi dari lebar dan tinggi gambar:

- Siang: A = (0,05; 0,42), B = (0,60; 0,42)
- Malam: A = (0,05; 0,55), B = (0,60; 0,55)

Kedua arah dihitung digabung. Garis malam dipindahkan lebih dekat ke kamera setelah preview pertama, karena kendaraan yang jauh sulit dikenali di kondisi gelap. Perubahan ini dilakukan sebelum hitungan manual malam, sehingga tidak memengaruhi hitungan manual.

### Model

- **Baseline:** YOLOv8m pretrained (COCO). Kelas dipetakan dari COCO: mobil (2), motor (3), bus (5), truk (7).
- **Fine-tuned:** YOLOv8m yang dilatih ulang dari bobot pretrained pada dataset CCTV selama maksimal 50 epoch, dengan early stopping (patience 10), batch 16, dan seed 42. Kelas mengikuti urutan di `data.yaml`.

### Parameter

- Tracker: ByteTrack (bawaan Ultralytics)
- Confidence: 0,25
- Ukuran gambar inferensi: 960 untuk baseline dan fine-tuned

Semua hitungan memakai parameter yang sama, kecuali kelas dan bobot model.

### Hitungan manual

Hitungan manual dilakukan dari video asli, tanpa kotak dan angka model, dan menjadi acuan (ground truth). Hitungan malam dilakukan sebelum model dijalankan pada video malam. Hitungan siang dilakukan setelah sebagian kendaraan terlihat dalam frame yang sudah memuat kotak model, dan keterbatasan ini dicatat di bagian Keterbatasan.

Rumus error:

error (%) = |model − manual| / manual × 100

Jika hitungan manual untuk suatu jenis adalah 0, error ditulis n/a.

## Eksperimen

Dua konfigurasi dibandingkan, keduanya memakai YOLOv8m:

| Eksperimen | Ukuran gambar | mAP50-95 validasi | Motor validasi | mAP50-95 test | Motor test | Kecepatan inferensi |
|---|---|---|---|---|---|---|
| A | 640 | 0,785 | 0,666 | 0,779 | 0,670 | 12,9 ms |
| B | 960 | 0,788 | 0,674 | 0,791 | 0,684 | 31,2 ms |

Model B dipilih sebagai model utama karena sedikit lebih baik di kedua split: selisih mAP50-95 sekitar 0,003 di validasi dan 0,012 di test. Selisih ini kecil dan berasal dari satu kali training dengan satu seed. Biaya inferensinya sekitar 2,4 kali lebih lama.

Hipotesis bahwa 960 membantu motor hanya terdukung sedikit. Di video siang, B dan baseline menghitung jumlah motor yang sama.

## Evaluasi Deteksi

Hasil pada folder test (382 gambar, 1.282 objek):

| Kelas | Precision | Recall | mAP50 | mAP50-95 |
|---|---|---|---|---|
| Semua | 0,924 | 0,893 | 0,948 | 0,791 |
| Bus | 0,973 | 0,932 | 0,980 | 0,899 |
| Mobil | 0,905 | 0,920 | 0,955 | 0,809 |
| Motor | 0,895 | 0,861 | 0,928 | 0,684 |
| Truk | 0,925 | 0,858 | 0,928 | 0,773 |

Motor adalah kelas dengan mAP50-95 terendah (0,684) dan precision terendah setelah mobil. Pada recall dan mAP50, motor berada dekat dengan truk. Pada kelas truk, recall (0,858) lebih rendah dari precision (0,925), sehingga beberapa truk terlewat.

## Evaluasi Hitungan

Hitungan model dibandingkan dengan hitungan manual pada kedua video. Tabel lengkap tersedia di `outputs/comparison.csv`, dan grafik di `outputs/grafik_total.png`.

![Grafik hitungan total](outputs/grafik_total.png)

Motor adalah sumber error terbesar. Di video malam, model menangkap 31 dari 40 motor (77,5%). Di video siang, model menangkap 28 dari 35 motor (80%).

## Analisis Error

Catatan kesalahan dibuat dengan menonton video hasil model B (`outputs/finetune_m960_*.mp4`). Catatan lengkap ada di `error_log.md`.

| Kategori | Siang | Malam |
|---|---|---|
| Motor tidak terdeteksi | 4 | 11 |
| Salah kelas | 1 | 3 |
| Hitung ganda | 0 | 0 |
| Bus atau truk palsu | 1 truk | 1 bus, 1 truk |

### Motor tidak terdeteksi

Di video siang, motor hilang karena sebagian badannya tertutup mobil atau motor lain. Di video malam, pola yang paling sering terjadi adalah motor sempat terdeteksi, lalu kotaknya menghilang saat mendekati garis. Penyebab pastinya belum bisa dipastikan. Gelap, silau lampu, dan jarak kamera adalah dugaan yang paling masuk akal.

Contoh:

![Motor terhalang mobil, siang detik 11](outputs/frames_error/siang_detik11_motor_terhalang_mobil.jpg)

![Motor hilang dekat garis, malam detik 4](outputs/frames_error/malam_detik04_motor_hilang_dekat_garis.jpg)

### Salah kelas

Kendaraan seperti bajaj, angkot, dan roda tiga tidak ada di dataset, sehingga model memaksakannya ke kelas yang paling mirip. Pickup siang hari terbaca sebagai truk, dan roda tiga malam hari terbaca sebagai truk.

![Angkot dikira bus, malam detik 32](outputs/frames_error/malam_detik32_angkot_dikira_bus.jpg)

![Pickup dikira truk, siang detik 36](outputs/frames_error/siang_detik36_pickup_dikira_truk.jpg)

### Hitung ganda

Tidak ditemukan kasus hitung ganda pada catatan manual. Ini tidak berarti tidak ada, karena pengecekan ID tidak dilakukan satu per satu.

### Ide perbaikan

- Menganotasi 100 sampai 300 frame dari video sendiri untuk menambah data malam dan kendaraan lokal.
- Menurunkan confidence untuk kasus motor yang hilang, dengan risiko kenaikan kendaraan palsu.
- Menambah kelas untuk bajaj, angkot, dan roda tiga.
- Mengganti tracker atau menyesuaikan `track_buffer` untuk mengurangi ID yang berganti.

## Cara Menjalankan Ulang

Semua langkah dijalankan dalam satu notebook: `notebooks/01_baseline.ipynb`. Notebook ini dibuat untuk Google Colab dengan GPU T4.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/raffa-nugraha/vehicle-counting/blob/main/notebooks/01_baseline.ipynb)

1. Siapkan dua hal di Google Drive:
   - `MyDrive/vehicle-counting/data/vehicle-cctv-v1.zip` (dataset dari Roboflow, tidak ada di repositori)
   - `MyDrive/vehicle-counting/videos/` berisi dua video 60 detik (tidak ada di repositori)
2. Buka notebook di Google Colab, lalu pilih **Runtime > Change runtime type > T4 GPU**.
3. Jalankan sel per bagian, bukan **Run all**, karena training memakan waktu berjam-jam. Notebook ini mencakup:
   - baseline YOLOv8 pretrained pada dua video
   - training model A (imgsz 640) dan B (imgsz 960) pada dataset CCTV
   - evaluasi pada folder test
   - hitungan kendaraan dengan model B dan perbandingan dengan hitungan manual
   - pengambilan frame contoh untuk analisis error

Hitungan manual tersimpan di `ground_truth.csv` dan tidak dihasilkan oleh notebook.

Bobot model (`best.pt`) tidak diunggah ke repositori. Notebook melatih ulang model dari bobot pretrained YOLOv8m, dan hasil training disimpan di Google Drive.

## Pengembangan Lanjutan

- Menguji beberapa lokasi kamera dan menambah video evaluasi.
- Menambah garis hitung lain, termasuk lengan jalan dari arah kamera.
- Menjalankan beberapa seed training untuk mengukur variasi hasil.
- Menganotasi data lokal untuk memperbaiki kelas motor dan kendaraan khas Indonesia.

## Lisensi dan Atribusi

Dataset: vehicle cctv Computer Vision Model oleh Mades Workspace di Roboflow Universe, lisensi CC BY 4.0. Sumber: https://universe.roboflow.com/mades-workspace-oncz0/vehicle-cctv-tmczl

Model: YOLOv8 dari Ultralytics (AGPL-3.0).