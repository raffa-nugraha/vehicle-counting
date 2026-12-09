# Log Kesalahan Deteksi (Model B, yolov8m 960)

Catatan dibuat dengan menonton video hasil `outputs/finetune_m960_*.mp4`.
Garis hitung siang: A=(0.05, 0.42), B=(0.60, 0.42).
Garis hitung malam: A=(0.05, 0.55), B=(0.60, 0.55).
Kendaraan dalam satu video dianggap berbeda jika tidak ada motor yang sama (jalan lurus, ID tidak dicek satu per satu).

## Video siang (manual 54, model 46)

| Detik | Kategori | Keterangan | Frame |
|---|---|---|---|
| 11 | Motor tidak terdeteksi | Sebagian badan terhalang mobil | siang_detik11_motor_terhalang_mobil.jpg |
| 28 | Motor tidak terdeteksi | Terhalang kerumunan motor | - |
| 35 | Motor tidak terdeteksi | Sebagian badan terhalang mobil | - |
| 36 | Salah kelas | Mobil pickup dikira truk | siang_detik36_pickup_dikira_truk.jpg |
| 58 | Motor tidak terdeteksi | Sebagian badan terhalang mobil | - |

## Video malam (manual 44, model 37)

| Detik | Kategori | Keterangan | Frame |
|---|---|---|---|
| 2 | Motor tidak terdeteksi | 1 motor tidak terbaca | - |
| 2 | Salah kelas | Bajaj dikira mobil | - |
| 4 | Motor tidak terdeteksi | Sempat terbaca, kotak hilang saat dekat garis | malam_detik04_motor_hilang_dekat_garis.jpg |
| 5 | Motor tidak terdeteksi | Sama seperti detik 4 | - |
| 8 | Motor tidak terdeteksi | Sama seperti detik 4 | - |
| 19 | Motor tidak terdeteksi | Sama seperti detik 4 | - |
| 19 | Salah kelas | Roda tiga pengangkut barang dikira truk | malam_detik19_roda3_dikira_truk.jpg |
| 28 | Motor tidak terdeteksi | Sama seperti detik 4 | - |
| 32 | Salah kelas | Angkot dikira bus | malam_detik32_angkot_dikira_bus.jpg |
| 37 | Motor tidak terdeteksi | Sama seperti detik 4 | - |
| 47 | Motor tidak terdeteksi | Sama seperti detik 4 | - |
| 50 | Motor tidak terdeteksi | Sama seperti detik 4 | - |
| 52 | Motor tidak terdeteksi | Sama seperti detik 4 | - |
| 57 | Motor tidak terdeteksi | Sama seperti detik 4 | - |

## Rekap

| Kategori | Siang | Malam |
|---|---|---|
| Motor tidak terdeteksi | 4 | 11 |
| Salah kelas | 1 | 3 |
| Hitung ganda | 0 | 0 |
| Bus atau truk palsu | 1 truk | 1 bus, 1 truk |

## Catatan metode

- Kendaraan seperti bajaj, angkot, roda tiga, dan pickup tidak termasuk kelas dataset (bus, car, motorcycle, truck), sehingga model memaksakannya ke kelas yang paling mirip.
- Motor pada malam hari sering sempat terdeteksi lalu hilang saat mendekati garis.
- Catatan kejadian belum tentu sama dengan selisih total, karena ada kendaraan yang terhitung di tempat atau waktu berbeda dari hitungan manual.
- Tidak ada catatan dengan tanda "ragu".