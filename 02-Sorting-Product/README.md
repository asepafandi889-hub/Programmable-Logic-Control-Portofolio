# Project 2 - Sortir Produk Otomatis Berdasarkan Ukuran (Counter + Reject)

Simulasi lini sortir box 3 ukuran dengan PLC (ladder), Factory I/O, dan gambar wiring.

![Tampilan simulasi](sorting-produk.png)

[Video simulasi](Video%20Project%203%20%281%29.mp4)

![Wiring daya dan kontrol](AUTRYX_sorting-product_2026-12-29%20%282%29.png)

## Tools
- CODESYS V3.5 (Control Win) - program ladder yang menjalankan simulasi
- Factory I/O 2.5 - scene, dihubungkan lewat Modbus TCP
- CX-Programmer - versi ladder untuk Omron CP1E-NA20DR-A
- Autryx - gambar wiring

## Cara kerja
Tiga sensor bertumpuk membaca tinggi box, hasilnya diingat PLC sampai box selesai disortir.

| Ukuran | Sensor kena | Aksi | Counter |
|---|---|---|---|
| Kecil | LOW | lurus sampai ujung | Kecil |
| Sedang | LOW + MID | didorong pusher 1 | Sedang |
| Besar (reject) | LOW + MID + HIGH | didorong pusher 2 | Reject |

Panel: Start, Stop, Reset, Emergency Stop, lampu running, lampu stop, lampu emergency (kedip), dan 3 display counter.

## Isi folder
| File | Keterangan |
|---|---|
| `PRODUCT-SORTING.project` | Program ladder CODESYS (menjalankan simulasi) |
| `PRODUCT_SORTING.cxp` | Versi CX-Programmer untuk Omron CP1E |
| `sortis_produk.factoryio` | Scene Factory I/O |
| `AUTRYX_sorting-product_2026-12-29 (2).png` | Gambar wiring daya dan kontrol |
| `dokumentasi.xlsx` | IO list, internal memory, timer/counter, komponen, test case |
| `sorting-produk.png` | Screenshot simulasi |
| `Video Project 3 (1).mp4` | Video simulasi |

## I/O
| Alamat | Nama | Keterangan |
|---|---|---|
| 0.00 | EMS | Emergency stop (NC) |
| 0.01 | STOP | Tombol stop (NC) |
| 0.02 | START | Tombol start |
| 0.03 | RESET | Tombol reset |
| 0.04 - 0.06 | S_LOW, S_MID, S_HIGH | Sensor tinggi box |
| 0.07 - 0.08 | S_P1, S_P2 | Sensor posisi pusher 1 dan 2 |
| 0.09 | S_END | Sensor ujung conveyor |
| 100.00 | K1 | Conveyor 1 |
| 100.01 | Emitter | Pemunculan box (khusus simulasi) |
| 100.02 | K3 | Pusher 1 |
| 100.03 | K4 | Pusher 2 (reject) |
| 100.04 | GL | Lampu running |
| 100.05 | K2 | Conveyor 2 |
| 100.06 | RL | Lampu stop |
| 100.07 | EL | Lampu emergency (kedip) |

## Cara menjalankan
1. Buka project di CODESYS, pilih adapter jaringan pada device Ethernet, Login, lalu Start.
2. Buka scene di Factory I/O, driver Modbus TCP/IP Client: Host = IP laptop, Port 502, Slave ID 255.
3. Connect, Run, tekan Reset lalu Start di panel.

## Keterbatasan dan pengembangan
- Gambar wiring belum memuat rangkaian kontak relay (coil kontaktor motor, solenoid pusher, dan kontak NC kedua emergency stop).
- Satu box diproses dalam satu waktu. Pengembangan: antrian (FIFO) agar beberapa box bisa berada di conveyor.
- Versi CX-Programmer belum diuji di CX-Programmer atau PLC fisik.
- Pada mesin nyata, fungsi emergency stop memerlukan safety relay sesuai penilaian risiko.
