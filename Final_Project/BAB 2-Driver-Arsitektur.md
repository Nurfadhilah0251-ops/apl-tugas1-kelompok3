2.1 Kebutuhan fungsional utama (Primary Functionality)

Tabel 2.1 Kebutuhan fungsional utama (signifikan secara arsitektur)

|  ID | Use Case | Deskripsi | Alasan Arsitektural |
| :------| :--------------------| :-------------------------|
| UC-01 | Membuat dan mengatur penugasan | Dosen membuat tugas, bobot, instruksi, dan tenggat per kelas; data kelas diambil dari SPADA. | Membutuhkan integrasi dengan data kelas SPADA tanpa mengubah skema (CON-01); tenggat adalah aturan yang berubah (QA-04) dan harus diaudit (QA-03). |
| UC-02 | Mengunggah tugas | Mahasiswa memilih berkas (PDF/ZIP, maks. 25 MB); sistem memvalidasi tenggat dan berkas, menyimpan, lalu mengonfirmasi. | beban puncak dengan dampak terbesar pada struktur (QA-01, QA-05, CON-02); butuh penyimpanan terpisah dan konfirmasi yang andal. |
| UC-03 | Antarmuka, logika bisnis, akses data, database | Pengumpulan tugas, antrean, pemeriksaan kemiripan, notifikasi |
| UC-04 | Kompleksitas struktur aplikasi | Lonjakan proses dan pekerjaan yang membutuhkan waktu lama |
