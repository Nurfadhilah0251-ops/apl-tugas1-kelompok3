2.1 Kebutuhan fungsional utama (Primary Functionality)

Tabel 2.1 Kebutuhan fungsional utama (signifikan secara arsitektur)

| ID | Use case | Deskripsi | Alasan arsitektural |
| :--- | :--- | :--- | :--- |
| **UC-01** | Membuat dan mengatur penugasan | Dosen membuat tugas, bobot, instruksi, dan tenggat per kelas; data kelas diambil dari SPADA. | Membutuhkan integrasi dengan data kelas SPADA tanpa mengubah skema (CON-01); tenggat adalah aturan yang berubah (QA-04) dan harus diaudit (QA-03). |
| **UC-02** | Mengunggah tugas | Mahasiswa memilih berkas (PDF/ZIP, maks. 25 MB); sistem memvalidasi tenggat dan berkas, menyimpan, lalu mengonfirmasi. | Jalur beban puncak dengan dampak terbesar pada struktur (QA-01, QA-05, CON-02); butuh penyimpanan terpisah dan konfirmasi yang andal. |
| **UC-03** | Memeriksa dan melihat laporan kemiripan | Setelah pengumpulan diterima, sistem memeriksa kemiripan secara asinkron; dosen melihat laporannya. | Komputasi berat yang tidak boleh memblokir pengguna: memicu worker, antrean, dan retry (QA-01, QA-05). |
| **UC-04** | Menilai dan memberi umpan balik | Dosen menilai dan memberi umpan balik; nilai disinkronkan ke SPADA; semua perubahan dicatat. | Integritas nilai (QA-03), aturan komposisi nilai yang berubah (QA-04), konsistensi dengan data pusat (CON-01). |
| **UC-05** | Memantau status dan notifikasi | Mahasiswa melihat status pengumpulan dan menerima email konfirmasi dan pengingat. | Berangkat dari ketidakpastian status unggah (W-03); membutuhkan model status dan event notifikasi (CRN-05). |
