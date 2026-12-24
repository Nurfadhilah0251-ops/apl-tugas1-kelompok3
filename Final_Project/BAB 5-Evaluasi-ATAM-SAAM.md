**5.1 Evaluasi arsitektur (ATAM/SAAM)**
| Aspek             | Isian                                                                                                                                                                                                                                                           |
|-------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Metode dan alasan | ATAM ringkas berbasis utility tree dan tiga skenario kualitas (QA-01 sampai QA-03). Dipilih karena driver berupa atribut kualitas yang saling bertukar (keamanan vs kinerja, skalabilitas vs perawatan). SAAM tidak dipilih karena berfokus pada modifiability. |
| Ruang lingkup     | Arsitektur Layanan Tugas hasil tiga iterasi: tiga skenario kualitas dan dua pasang trade-off (B5). Tidak mencakup pengujian implementasi.                                                                                                                       |
| Peserta / tanggal | Tinjauan internal empat anggota Kelompok 03, tanpa stakeholder eksternal. Tinjauan awal pada UTS (U6, Oktober 2026), dimutakhirkan untuk laporan final (Desember 2026).                                                                                         |
| Artefak desain    | Utility tree (Gambar 2.1); Gambar 3.1 sampai 4.15; ADR-001 sampai ADR-004; dokumen U1 sampai U7 dan B1 sampai B5 pada repositori.                                                                                                                               |

**Analisis skenario**
| Skenario                                        | Pendekatan                                                     | Sensitivitas / trade-off                                                                                                 | Risiko / non-risiko                                                                                    |
|-------------------------------------------------|----------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------|
| QA-01 Kinerja beban puncak                      | Message queue, worker asinkron, Object Storage, load balancing | Sensitivitas: konfigurasi antrean dan jumlah worker. Trade-off: asinkron vs konsistensi langsung (status Dalam Antrean). | Risiko: broker berhenti menunda pemeriksaan; file sementara menumpuk. Non-risiko: jalur unggah ringan. |
| QA-02 Keamanan dan integritas                   | JWT, RBAC, Audit Service terpisah, signed URL                  | Sensitivitas: verifikasi token pada tiap permintaan. Trade-off: keamanan vs kinerja (overhead kecil diterima, B5).       | Risiko: salah konfigurasi izin. Non-risiko: audit terpisah tidak memengaruhi modul bisnis.             |
| QA-03 Pemeliharaan                              | Layered modular, Strategy, adapter                             | Sensitivitas: pemisahan lapisan bisnis dan presentasi. Trade-off: fleksibilitas vs kemudahan perawatan (B5).             | Risiko: lintas lapis melanggar batas. Non-risiko: modul terpisah aman bagi modul SPADA lain.           |
| Pasangan trade-off 2: skalabilitas vs perawatan | Penyimpanan terpusat dan kode modular                          | Sensitivitas: integrasi SDK dan manajemen izin berkas.                                                                   | Risiko: kompleksitas pemeliharaan integrasi. Non-risiko: kapasitas tumbuh tanpa mengubah server utama. |

**Bukti dan hasil per skenario**
| ID    | Target                                                                                | Metode & bukti                                                                            | Hasil / status                     | Tindak lanjut                                       |
|-------|---------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------|------------------------------------|-----------------------------------------------------|
| QA-01 | 95% di bawah 3 detik pada 500 pengguna; 0% unggahan hilang                            | Analisis desain (Bab III, Gambar 3.2); rencana uji beban JMeter/k6                        | Terpenuhi pada desain; belum diuji | Jalankan uji beban 500 permintaan sebelum penerapan |
| QA-02 | 100% akses ilegal ditolak dan tercatat; deteksi di bawah 1 detik; 0 kerentanan kritis | Analisis desain (Gambar 3.3); rencana penetration testing dasar dan uji RBAC              | Terpenuhi pada desain; belum diuji | Uji RBAC dengan tiga peran; periksa audit log       |
| QA-03 | Perubahan aturan kurang dari 2 hari kerja; regresi 100%                               | Analisis desain (layered, Strategy); rencana uji skenario perubahan dan audit keterikatan | Terpenuhi pada desain; belum diuji | Simulasikan perubahan bobot nilai pada prototipe    |

**Keterbatasan dan mitigasi.** Evaluasi ini berbasis analisis desain. Belum ada prototipe, sehingga target kuantitatif belum terukur. Peserta tinjauan hanya anggota kelompok, dan bukti lapangan berasal dari tiga wawancara. Mitigasi: uji beban, penetration testing, dan uji skenario perubahan dijadwalkan sebelum penerapan; tinjauan dengan PDTI UMI dan LPMI disarankan pada tahap berikutnya.

**Keputusan dan Pelacakan**

**5.2 Architecture Decision Record (ADR)**
| Aspek              | Isian                                                                                                                                                               |
|--------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Judul dan nomor    | ADR-001: Penggunaan Cloud Object Storage untuk berkas tugas                                                                                                         |
| Status dan tanggal | Diterima; 30-10-2026 (berkas adr/ADR-000-templat.md)                                                                                                                |
| Konteks            | Mahasiswa mengunggah berkas hingga 25 MB. Penyimpanan di server aplikasi cepat penuh dan membebani basis data saat unggah massal menjelang tenggat (QA-01, CON-02). |
| Alternatif         | Disk lokal server aplikasi; menyimpan berkas sebagai BLOB di basis data.                                                                                            |
| Keputusan          | Memakai Cloud Object Storage terpusat dan terisolasi untuk seluruh berkas tugas, diintegrasikan lewat signed URL.                                                   |
| Rasional           | Skalabilitas tinggi dan basis data SPADA tetap ringan.                                                                                                              |
| Konsekuensi        | Positif: kapasitas aman dan kinerja basis data terjaga. Negatif: konfigurasi jaringan aman, manajemen token akses, dan pemantauan biaya.                            |
| Rujukan            | laporan/A5-keputusan-arsitektur.md; adr/ADR-000-templat.md; ADR-001 pada Lampiran A                                                                                 |

| Aspek              | Isian                                                                                                                                               |
|--------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------|
| Judul dan nomor    | ADR-002: Antrean pesan asinkron untuk pemeriksaan kemiripan                                                                                         |
| Status dan tanggal | Diterima; tanggal mengikuti riwayat commit repositori (A5 dan U7)                                                                                   |
| Konteks            | Pemeriksaan kemiripan berat secara komputasi. Bila sinkron, server menjadi bottleneck dan antarmuka membeku saat banyak unggahan bersamaan (QA-01). |
| Alternatif         | Pemeriksaan sinkron dalam permintaan unggah; hanya menambah spesifikasi server.                                                                     |
| Keputusan          | Memakai asynchronous message queue (RabbitMQ atau Redis Queue) dan worker latar belakang untuk pemeriksaan kemiripan.                               |
| Rasional           | Antarmuka tetap responsif; pekerjaan berat dapat diulang bila gagal.                                                                                |
| Konsekuensi        | Positif: respons di bawah 3 detik terjaga. Negatif: infrastruktur dan pemantauan antrean tambahan; hasil tidak langsung tersedia.                   |
| Rujukan            | laporan/A5-keputusan-arsitektur.md; UTS_I_Kelompok3/U7-ADR.md; Gambar 3.2 dan 4.12                                                                  |

| Aspek              | Isian                                                                                                                      |
|--------------------|----------------------------------------------------------------------------------------------------------------------------|
| Judul dan nomor    | ADR-003: Arsitektur berlapis modular dengan adapter ke basis data SPADA                                                    |
| Status dan tanggal | Diusulkan (draf pada laporan final ini; belum ada di folder adr/)                                                          |
| Konteks            | Perubahan aturan akademik sering terjadi (QA-03) dan skema inti SPADA tidak boleh diubah (CON-01).                         |
| Alternatif         | Monolit satu lapis; microservices penuh; akses langsung ke tabel SPADA.                                                    |
| Keputusan          | Gaya Layered empat lapis dengan tujuh modul; akses data hanya lewat Repositori Data (adapter) dan Repositori Berkas.       |
| Rasional           | Keterikatan rendah, tanggung jawab jelas, kompleksitas operasi wajar untuk tim kecil.                                      |
| Konsekuensi        | Positif: perubahan terlokalisasi. Negatif: pemanggilan lintas lapis menambah latensi kecil dan perlu disiplin batas lapis. |
| Rujukan            | Bab III Iterasi 1; U4-Pola.md; B3-tiga-struktur.md                                                                         |

| Aspek              | Isian                                                                                                                                                          |
|--------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Judul dan nomor    | ADR-004: Autentikasi JWT, RBAC, Audit Service terpisah, dan signed URL                                                                                         |
| Status dan tanggal | Diusulkan (draf pada laporan final ini; belum ada di folder adr/)                                                                                              |
| Konteks            | Berkas dan nilai bersifat rahasia dan harus dapat ditelusuri (QA-02, CON-05, ASR-2, ASR-3).                                                                    |
| Alternatif         | Sesi di sisi server; pemeriksaan peran hanya di antarmuka; URL berkas permanen; log audit satu basis dengan data bisnis.                                       |
| Keputusan          | Token JWT diverifikasi di API Gateway; RBAC pada setiap permintaan; Audit Logging Service terpisah dan append-only; unduhan memakai signed URL berumur pendek. |
| Rasional           | Kontrol terpusat dan tidak dapat dilewati; jejak audit tidak ikut berubah bersama data.                                                                        |
| Konsekuensi        | Positif: kerahasiaan dan akuntabilitas terjaga. Negatif: overhead verifikasi per permintaan, pengelolaan token dan aturan izin.                                |
| Rujukan            | A3-batasan.md; A4-asr.md; U3-Taktik.md; U6-Evaluasi.md; Bab III Iterasi 3                                                                                      |

**5.3 Pelacakan driver ke keputusan**
| Driver       | Iterasi   | Keputusan / ADR  | Diagram                     | Evaluasi / status                  |
|--------------|-----------|------------------|-----------------------------|------------------------------------|
| QA-01        | Iterasi 2 | ADR-001, ADR-002 | Gambar 3.2, 4.7, 4.10, 4.12 | Terpenuhi pada desain; belum diuji |
| QA-02        | Iterasi 3 | ADR-004          | Gambar 3.3, 4.5, 4.8        | Terpenuhi pada desain; belum diuji |
| QA-03        | Iterasi 1 | ADR-003          | Gambar 3.1, 4.6, 4.11, 4.14 | Terpenuhi pada desain; belum diuji |
| CON-01       | Iterasi 1 | ADR-003          | Gambar 4.2, 4.15            | Terpenuhi pada desain              |
| CON-02       | Iterasi 2 | ADR-001          | Gambar 4.8, 4.10            | Terpenuhi pada desain              |
| CON-05       | Iterasi 3 | ADR-004          | Gambar 3.3, 4.3             | Terpenuhi pada desain              |
| UC-02, UC-03 | Iterasi 2 | ADR-001, ADR-002 | Gambar 4.3, 4.7, 4.9        | Dirancang                          |
| CRN-01       | Iterasi 1 | ADR-003          | Gambar 3.1, 4.2             | Terpenuhi                          |

