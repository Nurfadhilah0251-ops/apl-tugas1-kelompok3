**3.1 Peta iterasi**
| Iterasi | Tujuan                                                         | Driver                              | Elemen                                                                 | Materi / keluaran                                                |
|---------|----------------------------------------------------------------|-------------------------------------|------------------------------------------------------------------------|------------------------------------------------------------------|
| 1       | Menetapkan struktur dasar dan batas tanggung jawab modul       | CRN-01, CON-01, QA-03               | Sistem Layanan Tugas secara keseluruhan; antarmuka ke basis data SPADA | Gaya Layered modular, 7 modul, adapter data; ADR-003; Gambar 3.1 |
| 2       | Menjamin kinerja saat beban puncak dan penanganan berkas besar | QA-01, UC-02, UC-03, CON-02, CON-06 | Modul Pengunggahan, Message Queue, Similarity Worker, Object Storage   | ADR-001, ADR-002; Gambar 3.2                                     |
| 3       | Menjamin keamanan, integritas, dan jejak audit                 | QA-02, CON-05, UC-04, UC-06         | API Gateway, RBAC, Audit Service, akses berkas dengan signed URL       | ADR-004; Gambar 3.3                                              |

**3.2 Catatan iterasi 1**

Disusun Desember 2026 (dasar: UTS Oktober 2026)   |   Rujukan hasil iterasi sebelumnya: tidak ada (iterasi pertama)

**Langkah 2. Tujuan iterasi dan driver terpilih**
| Aspek                          | Isian                                                                                                                                                                                                                                                                                      |
|--------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Tujuan iterasi                 | Menetapkan struktur dasar Layanan Tugas dan batas tanggung jawab tiap modul, sehingga perubahan aturan tidak merambat ke modul lain dan layanan dapat terhubung dengan SPADA yang sudah berjalan.                                                                                          |
| ID driver dan alasan pemilihan | CRN-01 (struktur awal harus ada sebelum elemen lain dapat disempurnakan); CON-01 (integrasi tanpa ubah skema memengaruhi lapisan data); QA-03 (Maintainability, kurang dari 2 hari kerja). Ketiganya dipilih lebih dulu karena keputusan strukturnya memengaruhi semua iterasi berikutnya. |

**Langkah 3. Elemen yang disempurnakan**
| Elemen                              | Kondisi awal / alasan dipilih                                                                                                                               |
|-------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Sistem Layanan Tugas (keseluruhan)  | Belum ada dekomposisi. Modul baru ini menempel pada SPADA UMI-Kalam yang sudah berjalan, sehingga perlu dipecah menjadi elemen dengan tanggung jawab jelas. |
| Antarmuka ke basis data pusat SPADA | Skema inti dikelola universitas dan tidak boleh diubah, sehingga akses data perlu dibungkus lapisan khusus.                                                 |

**Langkah 4. Konsep desain dan alternatif**
| Driver        | Alternatif                                                 | Kelebihan                                                                | Kekurangan                                                              | Pilihan           |
|---------------|------------------------------------------------------------|--------------------------------------------------------------------------|-------------------------------------------------------------------------|-------------------|
| QA-03, CRN-01 | Monolit satu lapis                                         | Sederhana dan cepat dibuat                                               | Perubahan aturan merambat; sulit diuji terpisah                         | Tidak             |
| QA-03, CRN-01 | Layered modular (4 lapis, 7 modul)                         | Tanggung jawab jelas, keterikatan rendah, cocok untuk tim kecil dan PDTI | Pemanggilan lintas lapis menambah sedikit latensi                       | Dipilih (ADR-003) |
| QA-03         | Microservices penuh                                        | Penerapan dan skala independen                                           | Kompleksitas operasi tinggi; melebihi kebutuhan dan kapasitas pengelola | Tidak             |
| CON-01        | Akses langsung ke tabel SPADA vs adapter (Repositori Data) | Langsung: cepat dibuat. Adapter: terisolasi dari perubahan skema         | Adapter: ada kode tambahan                                              | Adapter dipilih   |

Layered modular dipilih karena cukup untuk memisahkan tampilan, logika bisnis, dan akses data tanpa biaya operasional microservices. Asumsi: tim pengembang berukuran kecil dan modul dijalankan sebagai satu aplikasi dengan pemisahan logis. Dampak ke driver lain: pemanggilan lintas lapis menambah latensi kecil yang harus diukur pada QA-01; pemisahan lapis memudahkan QA-02 karena kontrol akses dapat dipasang pada satu titik masuk (Gateway).

 **3.2 Catatan iterasi 1 (lanjutan)**
 
**Langkah 5. Instans elemen, tanggung jawab dan antarmuka**
| Elemen                  | Tanggung jawab                                                         | Antarmuka / kontrak             |
|-------------------------|------------------------------------------------------------------------|---------------------------------|
| Lapisan Presentasi      | Antarmuka web dosen, mahasiswa, staf akademik dan admin                | HTTPS/REST ke API Gateway       |
| Modul Tugas (+ tenggat) | Membuat tugas, mengatur tenggat per kelas, penjadwalan otomatis        | ITugas, IDeadline               |
| Modul Pengunggahan      | Memvalidasi tenggat dan ukuran, menyimpan berkas, mencatat pengumpulan | IPengumpulan                    |
| Modul Similarity        | Memeriksa kemiripan dan menyimpan hasil                                | Menerima event TugasDikumpulkan |
| Modul Penilaian         | Memberi nilai, umpan balik, rekap nilai                                | IPenilaian                      |
| Modul Audit             | Mencatat aktivitas penting secara permanen                             | ILog(aktor, aksi, objek, waktu) |
| Repositori Data         | Adapter ke basis data pusat SPADA                                      | IData (DataGateway)             |
| Repositori Berkas       | Adapter ke penyimpanan berkas                                          | IBerkas (FileStorage)           |

**Langkah 6. Sketsa view dan keputusan desain**

**Sketsa hasil iterasi**

![Hasil Iterasi](../diagram/gambar3.1.png)

*Gambar 3.1 Sketsa Iterasi 1: dekomposisi layered modular   •   CRN-01, CON-01, QA-03   •   Tiga lapis atas berisi modul dengan tanggung jawab tunggal; data SPADA hanya diakses lewat Repositori Data.*


| Keputusan / lokasi                                         | Driver        | Rasional / asumsi                                                                               | ID ADR  |
|------------------------------------------------------------|---------------|-------------------------------------------------------------------------------------------------|---------|
| Gaya Layered, 4 lapis                                      | QA-03, CRN-01 | Memisahkan antarmuka, logika bisnis, dan data; perubahan logika tidak mengubah UI               | ADR-003 |
| Repositori Data sebagai adapter ke basis data SPADA        | CON-01        | Skema inti tidak diubah; perubahan skema cukup diserap adapter                                  | ADR-003 |
| Tenggat ditempatkan di Modul Tugas, bukan modul tersendiri | CON-03, QA-03 | Asumsi: aturan tenggat berubah bersama penugasan, sehingga satu modul menyederhanakan perubahan | ADR-003 |

**Langkah 7. Analisis dan tinjauan**
| Driver | Status                | Bukti / alasan                                                                  | Risiko / tindak lanjut                                   |
|--------|-----------------------|---------------------------------------------------------------------------------|----------------------------------------------------------|
| QA-03  | Terpenuhi pada desain | Tanggung jawab modul tunggal; aturan penilaian terlokalisasi di Modul Penilaian | Perlu uji skenario perubahan dan audit keterikatan (B2)  |
| CRN-01 | Terpenuhi             | Empat lapis dan tujuh modul terdefinisi (Gambar 3.1)                            | Tinjau ulang batas modul saat prototipe                  |
| CON-01 | Terpenuhi pada desain | Semua akses data lewat Repositori Data                                          | Risiko kinerja adapter; perlu uji integrasi bersama PDTI |

**Kesimpulan iterasi.** Struktur dasar tersedia. Iterasi 2 melanjutkan dengan driver QA-01 pada Modul Pengunggahan, Modul Similarity, dan Repositori Berkas yang paling terdampak beban puncak.

**3.3 Catatan iterasi 2**

Disusun Desember 2026 (dasar: UTS Oktober 2026)   |   Rujukan hasil iterasi sebelumnya: Iterasi 1 (struktur modul)

**Langkah 2. Tujuan iterasi dan driver terpilih**
| Aspek                          | Isian                                                                                                                                                                   |
|--------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Tujuan iterasi                 | Menjaga respons dan ketersediaan layanan saat beban puncak (500 pengguna bersamaan) serta menangani berkas hingga 25 MB tanpa membebani basis data.                     |
| ID driver dan alasan pemilihan | QA-01 (risiko terbesar; sejalan dengan keluhan utama di Wawancara 1 dan 3), UC-02 dan UC-03 (fungsi yang paling berat), CON-02 (batas 25 MB), CON-06 (lonjakan trafik). |

**Langkah 3. Elemen yang disempurnakan**
| Elemen             | Kondisi awal / alasan dipilih                                                                                             |
|--------------------|---------------------------------------------------------------------------------------------------------------------------|
| Modul Pengunggahan | Bila semua langkah (validasi, simpan, periksa kemiripan) dijalankan dalam satu permintaan, antarmuka membeku dan timeout. |
| Modul Similarity   | Beban komputasi berat; bila sinkron menjadi bottleneck bagi semua pengguna.                                               |
| Repositori Berkas  | Penyimpanan di disk lokal server aplikasi cepat penuh dan mengganggu kinerja basis data saat unggah massal.               |

**Langkah 4. Konsep desain dan alternatif**
| Driver                 | Alternatif                                   | Kelebihan                                               | Kekurangan                                               | Pilihan           |
|------------------------|----------------------------------------------|---------------------------------------------------------|----------------------------------------------------------|-------------------|
| QA-01 (kemiripan)      | Pemeriksaan sinkron dalam permintaan unggah  | Sederhana; hasil langsung                               | Memblokir permintaan; timeout dan bottleneck saat ramai  | Tidak             |
| QA-01 (kemiripan)      | Message queue dan worker asinkron            | Respons cepat, tahan lonjakan, dapat diulang bila gagal | Infrastruktur dan pemantauan tambahan; konsistensi akhir | Dipilih (ADR-002) |
| CON-02, QA-01 (berkas) | Disimpan di disk lokal server aplikasi       | Sederhana                                               | Cepat penuh; membebani server dan basis data             | Tidak             |
| CON-02, QA-01 (berkas) | Cloud Object Storage terpisah                | Skalabel; tidak membebani basis data                    | Konfigurasi aman, signed URL, biaya pemakaian            | Dipilih (ADR-001) |
| QA-01, CON-06 (beban)  | Hanya menambah spesifikasi server (scale-up) | Mudah                                                   | Mahal; tidak menyelesaikan pemblokiran sinkron           | Pelengkap saja    |

Antrean dan penyimpanan terpisah menyelesaikan akar masalahnya: pekerjaan berat dikeluarkan dari jalur unggah. Load balancer dan cache data referensi (daftar tugas, kelas) dipakai sebagai pelengkap, dengan asumsi data referensi jarang berubah. Konsekuensinya, hasil kemiripan tidak langsung tersedia (konsistensi akhir). Antarmuka menampilkan status Dalam Antrean agar pengguna tidak ragu, sekaligus menjawab keluhan tidak adanya bukti pengiriman. Broker yang dipertimbangkan: RabbitMQ atau Redis Queue (A5). 

**3.3 Catatan iterasi 2 (lanjutan)**

**Langkah 5. Instans elemen, tanggung jawab dan antarmuka**
| Elemen                                | Tanggung jawab                                                                                   | Antarmuka / kontrak                                 |
|---------------------------------------|--------------------------------------------------------------------------------------------------|-----------------------------------------------------|
| Submission Service                    | Validasi tenggat dan ukuran, simpan berkas, catat pengumpulan, publikasi event, kirim konfirmasi | REST IPengumpulan; publish TugasDikumpulkan         |
| Message Queue                         | Menampung event, mengulang pengiriman, memindahkan kegagalan berulang ke dead-letter queue       | AMQP atau Redis; event {pengumpulanId, kunciBerkas} |
| Similarity Service (Worker)           | Mengambil event, memeriksa kemiripan, menyimpan hasil untuk dosen                                | Konsumen antrean; IBerkas (baca), IData (tulis)     |
| Object Storage                        | Menyimpan berkas hingga 25 MB per berkas                                                         | IBerkas; signed URL                                 |
| Load Balancer / API Gateway dan cache | Menyebar beban dan menyimpan data referensi sementara                                            | HTTPS                                               |

**Langkah 6. Sketsa view dan keputusan desain**

**Sketsa hasil iterasi**


![Hasil Iterasi](../diagram/gambar

*Gambar 3.2 Sketsa Iterasi 2: alur unggah asinkron   •   QA-01, CON-02, CON-06   •   Langkah 1 sampai 6 berjalan sinkron dan ringan; langkah 7 sampai 9 berjalan di latar belakang.*
