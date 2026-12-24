**4.1 Ikhtisar struktur dan views**
Arsitektur akhir Layanan Tugas berupa aplikasi web berlapis (layered) yang dipecah menjadi tujuh modul, dengan pola event-driven untuk pekerjaan berat. Pengguna (mahasiswa, dosen, staf akademik, admin) mengakses antarmuka web yang diteruskan melalui API Gateway. Gateway memverifikasi token JWT dan peran, lalu meneruskan permintaan ke layanan bisnis: Tugas dan Tenggat, Submission, Penilaian, dan Audit.

Saat berkas diunggah, Submission Service memvalidasi tenggat dan ukuran, menyimpan berkas ke Cloud Object Storage, mencatat pengumpulan ke basis data SPADA lewat adapter, lalu mempublikasikan event TugasDikumpulkan ke Message Queue dan segera mengonfirmasi ke mahasiswa. Similarity Service di server pemrosesan terpisah mengonsumsi event itu dan memeriksa kemiripan di latar belakang. Seluruh aktivitas penting dicatat oleh Audit Service. Diagram pada bab ini dibuat ulang konsisten dengan tiga struktur desain kelompok (modul, komponen dan konektor, alokasi) pada repositori.


**4.1.1 Diagram konteks**


![Diagram Konteks](../diagram/Gambar4.1.png)

*Gambar 4.1 Diagram konteks Layanan Tugas   •   ASR-1, ASR-2, ASR-3   •   Aktor dan sistem eksternal: basis data pusat SPADA dan Cloud Object Storage.*


**4.1.2 Gambar arsitektur perangkat lunak**


![Arsitektur](<../diagram/gambar4.2.png>)

*Gambar 4.2 Arsitektur perangkat lunak (layered dan event-driven) QA-01, QA-02, QA-03 Aliran permintaan dari antarmuka sampai data; jalur asinkron ditandai kotak kuning.*


**4.1.3 Pemetaan views**


| View        | Diagram / nomor gambar                                     | Driver / uraian                                                              |
|-------------|------------------------------------------------------------|------------------------------------------------------------------------------|
| Logical     | Gambar 4.2 (arsitektur), Gambar 4.4 (class)                | Struktur fungsional dan entitas domain: tugas, pengumpulan, penilaian, audit |
| Development | Gambar 4.5 (component), Gambar 4.6 (package)               | Pengorganisasian modul dan lapisan; mendukung QA-03                          |
| Process     | Gambar 4.7 (sequence), 4.8 (activity), 4.9 (state machine) | Perilaku runtime, alur asinkron, dan status pengumpulan; mendukung QA-01     |
| Physical    | Gambar 4.10 (deployment)                                   | Pemetaan komponen ke node dan penyimpanan cloud; mendukung QA-01 dan CON-01  |
| +1 Scenario | Gambar 4.1 (konteks), Gambar 4.3 (use case)                | UC-01 sampai UC-07 dan QA-01 sampai QA-03 sebagai skenario penggerak         |


**4.1 Representasi diagram**

**4.1.4 Use case diagram**


![Representasi Diagram](../diagram/gambar4.3.png)

*Gambar 4.3 Use case diagram   •   UC-01 sampai UC-07   •   Pengguna dan tujuh use case; UC-03 memperluas UC-02.*


**4.1.5 Class diagram**


![Class Diagram](../diagram/gambar4.4.png)

*Gambar 4.4 Class diagram domain   •   UC-02, UC-04, QA-02   •   Entitas utama dan relasinya; LogAudit mencatat pengumpulan dan penilaian.*


**4.1.6 Component diagram**


![Component Diagram](../diagram/gambar4.5.png)

*Gambar 4.5 Component diagram   •   QA-01, QA-02, CON-01   •   Komponen runtime dan antarmuka; sesuai struktur komponen dan konektor kelompok.*


**4.1.7 Package diagram**


![Package Diagram](../diagram/gambar4.6.png)

*Gambar 4.6 Package diagram   •   QA-03, CRN-01   •   Tiga lapis dengan ketergantungan hanya ke bawah; sesuai struktur modul kelompok.*


**4.1 Representasi diagram (lanjutan)**

**4.1.8 Sequence diagram**


![Sequence Diagram](../diagram/gambar4.7.png)

*Gambar 4.7 Sequence diagram: pengumpulan tugas hingga hasil kemiripan   •   QA-01, QA-02, UC-02, UC-03   •   Konfirmasi ke mahasiswa (langkah 10) terjadi sebelum pemeriksaan kemiripan selesai.*


**4.1.9 Activity diagram**


![Activity Diagram](../diagram/gambar4.8.png)

*Gambar 4.8 Activity diagram: unggah berkas tugas   •   QA-01, CON-02, QA-02   •   Tiga pemeriksaan (token dan peran, tenggat, ukuran) sebelum berkas disimpan.*


 **4.1.10 State machine diagram**


 ![Machine Diagram](../diagram/gambar4.9.png)

 *Gambar 4.9 State machine diagram: status pengumpulan tugas   •   UC-02, UC-03, UC-04   •   Pengumpulan ditolak bila terlambat atau melebihi 25 MB; kegagalan berulang dipindah ke dead-letter queue (Perlu tinjauan).*


**4.1.11 Deployment diagram**


![Deployment Diagram](../diagram/gambar4.10.png)

*Gambar 4.10 Deployment diagram   •   QA-01, CON-01, ADR-001   •   Lima node sesuai struktur alokasi: klien, server aplikasi, server pemrosesan, server basis data, object storage.*

 
**Gaya, pola, komponen & cloud**

**4.2 Gaya arsitektur dan pola desain terpilih**

| Tingkat         | Pilihan                                         | Elemen                                                                 | Driver / alasan / konsekuensi                                                                                                              |
|-----------------|-------------------------------------------------|------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------|
| Gaya arsitektur | Layered (berlapis)                              | Presentation, Business Logic, Data Access, Data                        | QA-03, CRN-01. Tanggung jawab jelas dan perubahan terlokalisasi. Konsekuensi: pemanggilan lintas lapis menambah latensi kecil.             |
| Pola arsitektur | Event-Driven (message queue, publish-subscribe) | Submission Service, Message Queue, Similarity/Notifikasi/Audit handler | QA-01, ADR-002. Proses berat tidak menghambat unggah. Konsekuensi: konsistensi akhir, perlu pemantauan antrean dan penanganan event gagal. |
| Pola desain 1   | Observer (publish-subscribe)                    | EventPublisher, EventHandler, MessageQueueBroker                       | QA-01, QA-03. Konsumen baru (misalnya notifikasi) ditambahkan tanpa mengubah Submission Service.                                           |
| Pola desain 2   | Strategy                                        | AturanPenilaian, BobotKomposit, RubrikTugas                            | QA-03. Rubrik atau bobot baru ditambahkan sebagai kelas baru; PenilaianService tidak berubah.                                              |
| Pola desain 3   | Adapter                                         | DataGateway, FileStorage, SpadaDbAdapter, ObjectStorageAdapter         | CON-01, ADR-001. Perubahan skema SPADA atau penyedia penyimpanan cukup diserap adapter.                                                    |


**Diagram gaya arsitektur terpilih**


![Gaya Arsitektur](../diagram/gambar4.11.png)

*Gambar 4.11 Gaya arsitektur terpilih: Layered   •   Sumber: U4, B3   •   Panah menunjukkan arah ketergantungan yang diizinkan; driver QA-03 dan CRN-01.*


**Diagram pola arsitektur terpilih**


![Diagram Pola](../diagram/gambar4.12.png)

*Gambar 4.12 Pola arsitektur terpilih: Event-Driven   •   Sumber: U4, A5 (ADR-002)   •   Producer tidak mengenal consumer; kegagalan berulang masuk dead-letter queue; driver QA-01.*


**Diagram kelas pola desain 1**


![Pola 1](../diagram/gambar4.13.png)

*Gambar 4.13 Diagram kelas pola desain 1: Observer (publish-subscribe)   •   QA-01, QA-03   •   SubmissionService hanya mengenal EventPublisher; handler baru dapat ditambah tanpa mengubahnya.*


**Diagram kelas pola desain 2**


![Pola 2](../diagram/gambar4.14.png)

*Gambar 4.14 Diagram kelas pola desain 2: Strategy   •   QA-03   •   Aturan nilai akhir dapat diganti tanpa mengubah PenilaianService; contoh bobot dari Wawancara 2 (30/20/20/30).*


**Diagram kelas pola desain 3**


![Pola 2](../diagram/gambar4.15.png)

*Gambar 4.15 Diagram kelas pola desain 3: Adapter   •   CON-01, ADR-001   •   SubmissionService bergantung pada antarmuka; basis data SPADA dan object storage dibungkus adapter.*

**Komponen dan alokasi cloud**

**4.3 Rancangan berbasis komponen dan cloud**

| Komponen                    | Disediakan                                 | Dibutuhkan                                     | Node / model layanan                                 |
|-----------------------------|--------------------------------------------|------------------------------------------------|------------------------------------------------------|
| API Gateway                 | HTTPS/REST; verifikasi JWT dan RBAC        | Semua layanan bisnis                           | Application Server (VM di Cloud UMI)                 |
| Tugas dan Deadline Service  | ITugas, IDeadline                          | IData                                          | Application Server                                   |
| Submission Service          | IPengumpulan                               | IDeadline, IBerkas, IData, ILog, publish event | Application Server                                   |
| Penilaian Service           | IPenilaian                                 | IData, ILog                                    | Application Server                                   |
| Audit Service               | ILog                                       | Penyimpanan log append-only                    | Application Server; log pada Database Server         |
| Message Queue               | Publish dan consume event TugasDikumpulkan | Tidak ada                                      | Application Server (RabbitMQ atau Redis Queue)       |
| Similarity Service (Worker) | Tidak ada (konsumen event)                 | Event, IBerkas, IData                          | Processing Worker Server                             |
| Object Storage              | IBerkas (signed URL)                       | Tidak ada                                      | Cloud Object Storage (layanan penyimpanan terkelola) |
| Basis Data SPADA            | IData (lewat adapter)                      | Tidak ada                                      | Database Server (infrastruktur UMI)                  |


| Aspek                     | Isian                                                                                                                                                                                                                                                                                   |
|---------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Model penerapan cloud     | Hibrida. Aplikasi, worker, dan basis data SPADA berada pada infrastruktur UMI (Cloud UMI, dikelola PDTI); berkas tugas pada Cloud Object Storage terisolasi (penyimpanan sebagai layanan). Asumsi: penyedia dan lokasi data dipilih bersama PDTI karena belum ditetapkan di repositori. |
| Dampak kualitas dan biaya | Kinerja dan skalabilitas membaik karena basis data tidak menyimpan berkas besar (ADR-001). Biaya penyimpanan berbasis pemakaian sehingga perlu dipantau berkala; ada biaya tambahan untuk broker dan server worker (CRN-05).                                                            |
| Keamanan dan operasi      | Komunikasi lewat HTTPS; data berkas dan nilai dienkripsi (target B2); signed URL berumur pendek; kunci akses dikelola PDTI. Operasi: pemantauan antrean dan penyimpanan, pencadangan, serta peninjauan tiap akhir semester sesuai ADR-001.                                              |
