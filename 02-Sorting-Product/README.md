# Project 2 - Sortir Produk Otomatis Berdasarkan Ukuran (Counter + Reject)

Simulasi lini sortir box 3 ukuran dengan PLC (ladder), Factory I/O, dan gambar wiring.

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
- `program/` - project CODESYS, program CX-Programmer, gambar ladder
- `wiring/` - rangkaian daya dan kontrol
- `factoryio/` - file scene
- `video/` - video simulasi
- `dokumentasi.xlsx` - IO list, internal memory, timer/counter, komponen, test case

## Cara menjalankan
1. Buka project di CODESYS, pilih adapter jaringan pada device Ethernet, Login, lalu Start.
2. Buka scene di Factory I/O, driver Modbus TCP/IP Client: Host = IP laptop, Port 502, Slave ID 255.
3. Connect, Run, tekan Reset lalu Start di panel.

## Keterbatasan dan pengembangan
- Satu box diproses dalam satu waktu. Pengembangan: antrian (FIFO) agar beberapa box bisa berada di conveyor.
- Versi CX-Programmer belum diuji di CX-Programmer atau PLC fisik.
- Pada mesin nyata, fungsi emergency stop memerlukan safety relay sesuai penilaian risiko.

## Pembuat
(isi nama dan kontak)
