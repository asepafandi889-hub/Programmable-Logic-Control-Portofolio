# Kontrol Motor 3 Fasa Forward-Reverse Star-Delta

Portofolio otomasi: ladder PLC Omron, simulasi 3D Factory I/O lewat CODESYS, dan wiring daya serta kontrol di Autryx.

![Tampilan simulasi](pict_p1.png)

[Video simulasi](simulasi_p1.mp4)

## Fungsi
- Tombol Forward dan Reverse dengan latching, berhenti lewat Stop
- Start star 5 detik, jeda 0,2 detik, lalu delta untuk mengurangi arus start
- Dead time 2 detik sebelum motor boleh jalan lagi
- Ganti arah harus lewat Stop, dengan interlock di program
- Overload, E-stop, dan Stop memakai kontak NC (kabel putus = motor berhenti)
- E-stop juga memutus suplai COM0 output PLC
- Versi CODESYS: tombol HMI, fault latch dengan reset, dan counter start

## Isi folder
| File | Keterangan |
|---|---|
| FWD-RVS_STAR-DELTA.cxp | Program CX-Programmer |
| FWD-RVS_STAR-DELTA.project | Program CODESYS |
| FWD-RVS-STAR-DELTA.factoryio | Scene Factory I/O |
| ladder_program_autryx.png | Ladder ringkas 9 rung (tanpa HMI, fault latch, counter) |
| wiring_power_control.png | Wiring daya dan kontrol |
| dokumentasi.xlsx | I/O list, BOM, test case, tag HMI |
| pict_p1.png, simulasi_p1.mp4 | Gambar dan video simulasi |

## I/O
| Alamat | Fungsi |
|---|---|
| 0.00 | Overload (NC) |
| 0.01 | Emergency stop (NC) |
| 0.02 | Stop (NC) |
| 0.03 / 0.04 | Forward / Reverse (NO) |
| 100.00 / 100.01 | K1 Forward / K2 Reverse |
| 100.02 / 100.03 | K3 Star / K4 Delta |

## Menjalankan simulasi (CODESYS + Factory I/O)
1. Start CODESYS Control Win, buka file `.project`, Login, lalu Start (RUN).
2. Sesuaikan IP adapter pada device Ethernet dengan IP komputer.
3. Buka scene di Factory I/O, driver Modbus TCP/IP Client, port 502, lalu Connect dan Play.
4. Tulis `HMI.xReset` TRUE lalu FALSE, kemudian tekan Forward.

## Catatan desain dan pengembangan
- Gambar wiring belum memuat interlock hardware (kontak NC antar kontaktor). Pada panel asli wajib ditambahkan, berikut mechanical interlock.
- E-stop memakai satu kontak untuk input PLC dan suplai koil. Di industri dipakai dua kontak terpisah atau safety relay.
- Rating komponen di BOM adalah contoh dan harus dihitung ulang dari nameplate motor.
