# 🚶‍♀️🚦 Pedestrian Traffic Light - Arduino Uno  

Nama  : Revalina Fidiya Anugrah  
NIM   : H1D023011  
Mata Kuliah : Pemrograman Sistem Tertanam  

---

## 📌 Deskripsi Project  
Project ini merupakan implementasi sistem **pedestrian traffic light** menggunakan Arduino Uno berbasis GPIO dan interrupt. Sistem ini memungkinkan pejalan kaki untuk menyeberang dengan menekan tombol, yang kemudian akan mengubah kondisi lampu lalu lintas kendaraan dan pedestrian secara otomatis.  

Simulasi dibuat menggunakan Tinkercad sebagai pengembangan dari project Traffic Light sebelumnya.

---

## 🎯 Fitur Sistem  
- 1 jalur kendaraan (merah, kuning, hijau)  
- 2 jalur pedestrian (kiri dan kanan)  
- 2 push button sebagai input pedestrian  
- Sistem menggunakan interrupt untuk respon cepat  
- Kondisi default:
  - Kendaraan: hijau (jalan)  
  - Pedestrian: merah (berhenti)  
- Saat tombol ditekan:
  - Kendaraan: merah (berhenti)  
  - Pedestrian: hijau (menyeberang)  
- Transisi:
  - Lampu kuning kendaraan berkedip 3x  
- Sistem kembali ke kondisi awal (loop)

---

## 🧠 Konsep yang Digunakan  
- GPIO (General Purpose Input Output)  
- Interrupt (`attachInterrupt`)  
- Struktur program Arduino (`setup()` dan `loop()`)  
- State-based logic  
- Modular function (`kondisiAwal()`, `ISR_tombol()`)

---

## 🔌 Wiring Diagram  
Lihat pada folder:  
`documentation/`

---

## 🖥️ Video Hasil Simulasi  
Lihat pada folder:  
`documentation/` 
atau pada :
 - 🔗 Link Simulasi : https://drive.google.com/file/d/1AvDmMFS4iBiyiybq5wNfvoTfcUjwo-wr/view?usp=sharing

---

## 💻 Source Code  
Lihat pada folder:  
`code/pendestrian_tugas_4_revalina_h1d023011_1.ino`

---

## 🔗 Link Tinkercad  
https://www.tinkercad.com/things/dOqF82bLhf1-pendestrian-tugas-4revalinah1d023011

---

## 📄 Laporan  
Laporan lengkap terdapat pada folder:  
`laporan/`

---

## 📝 Catatan  
Project ini merupakan pengembangan dari sistem traffic light sebelumnya dengan penambahan fitur pedestrian. Sistem telah memenuhi spesifikasi:  
- Logika kendaraan dan pedestrian berjalan dengan benar  
- Timing sesuai (±5 detik penyeberangan + transisi kuning)  
- Menggunakan interrupt untuk meningkatkan responsivitas  
- Sistem berjalan stabil dan berulang  

---

## 🔄 Alur Sistem  
1. Kondisi awal:  
   - Kendaraan → hijau  
   - Pedestrian → merah  

2. Tombol ditekan:  
   - Interrupt aktif  
   - Kendaraan → merah  
   - Pedestrian → hijau (±5 detik)  

3. Setelah selesai:  
   - Pedestrian → merah  
   - Kendaraan → kuning (kedip 3x)  

4. Sistem kembali ke kondisi awal  

---
