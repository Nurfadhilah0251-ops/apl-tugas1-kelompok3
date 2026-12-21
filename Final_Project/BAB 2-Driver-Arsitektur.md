2.1 Kebutuhan fungsional utama (Primary Functionality)

Tabel 2.1 Kebutuhan fungsional utama (signifikan secara arsitektur)
| ID | Use case | Deskripsi | Alasan arsitektural |
| :--- | :--- | :--- | :--- |
| **UC-01** | Membuat dan mengatur penugasan | Dosen membuat tugas, bobot, instruksi, dan tenggat per kelas; data kelas diambil dari SPADA. | Membutuhkan integrasi dengan data kelas SPADA tanpa mengubah skema (CON-01); tenggat adalah aturan yang berubah (QA-04) dan harus diaudit (QA-03). |
| **UC-02** | Mengunggah tugas | Mahasiswa memilih berkas (PDF/ZIP, maks. 25 MB); sistem memvalidasi tenggat dan berkas, menyimpan, lalu mengonfirmasi. | Jalur beban puncak dengan dampak terbesar pada struktur (QA-01, QA-05, CON-02); butuh penyimpanan terpisah dan konfirmasi yang andal. |
| **UC-03** | Memeriksa dan melihat laporan kemiripan | Setelah pengumpulan diterima, sistem memeriksa kemiripan secara asinkron; dosen melihat laporannya. | Komputasi berat yang tidak boleh memblokir pengguna: memicu worker, antrean, dan retry (QA-01, QA-05). |
| **UC-04** | Menilai dan memberi umpan balik | Dosen menilai dan memberi umpan balik; nilai disinkronkan ke SPADA; semua perubahan dicatat. | Integritas nilai (QA-03), aturan komposisi nilai yang berubah (QA-04), konsistensi dengan data pusat (CON-01). |
| **UC-05** | Memantau status dan notifikasi | Mahasiswa melihat status pengumpulan dan menerima email konfirmasi dan pengingat. | Berangkat dari ketidakpastian status unggah (W-03); membutuhkan model status dan event notifikasi (CRN-05). |


2.2 Skenario atribut kualitas dan utility tree

ID skenario: QA-01   |   Atribut: Performance Efficiency (ISO/IEC 25010 [3]: time behaviour, capacity)   |   Sumber target/asumsi: Target kelompok (UTS B2/U2); 500 pengguna dan batas 3 detik adalah asumsi desain, bukan hasil ukur. Batas diperjelas menjadi waktu sisi server persentil ke-95; target 0% galat UTS diganti galat sisi server ≤ 0,5% karena 0% tidak dapat dibuktikan.

Tabel 2.2 Skenario atribut kualitas QA-01
| Aspek | Isian |
| :--- | :--- |
| **Sumber** | Mahasiswa FIKOM UMI, hingga 500 pengguna konkuren |
| **Stimulus** | Membuka halaman tugas dan mengunggah berkas ≤ 25 MB dalam 30 menit sebelum tenggat |
| **Artefak** | API Gateway, Submission Service, Object Storage, Message Queue |
| **Lingkungan** | Operasi normal pada beban puncak menjelang tenggat |
| **Respons** | Sesi unggah dibuat, berkas dikirim langsung ke Object Storage, pengumpulan dikonfirmasi; pemeriksaan kemiripan diantrekan dan dikerjakan asinkron |
| **Ukuran respons** | 95% permintaan halaman dan konfirmasi pengumpulan (waktu sisi server) ≤ 3 detik; galat sisi server ≤ 0,5%; antrean kemiripan terkuras ≤ 60 menit setelah tenggat (asumsi) |

Metode: uji beban 500 virtual user pada lingkungan staging dengan berkas uji 1–25 MB; waktu transfer jaringan klien tidak dihitung. Status: rencana, belum dijalankan.

ID skenario: QA-02   |   Atribut: Security: confidentiality dan authenticity   |   Sumber target/asumsi: Target kelompok (UTS A4 ASR 3, U2). Masa berlaku signed URL adalah asumsi desain.

Tabel 2.3 Skenario atribut kualitas QA-02
| Aspek | Isian |
| :--- | :--- |
| **Sumber** | Pengguna tidak berwenang (mahasiswa lain atau pihak luar) |
| **Stimulus** | Mengakses atau mengubah berkas/nilai milik orang lain lewat manipulasi URL, parameter, atau token kedaluwarsa |
| **Artefak** | API Gateway, Access Control Service, signed URL Object Storage |
| **Lingkungan** | Operasi normal harian |
| **Respons** | Permintaan ditolak (HTTP 401/403), URL berkas kedaluwarsa otomatis, percobaan dicatat ke audit |
| **Ukuran respons** | 100% percobaan akses ilegal pada uji RBAC ditolak; 0 kerentanan kritis pada uji penetrasi dasar; signed URL unduh kedaluwarsa ≤ 5 menit (unggah ≤ 10 menit); entri audit penolakan ≤ 1 detik |

Metode: uji matriks peran × sumber daya, uji manipulasi ID dan token, uji penetrasi dasar. Status: rencana, belum dijalankan.

ID skenario: QA-03   |   Atribut: Security: integrity dan accountability (auditability)   |   Sumber target/asumsi: Target kelompok (UTS A4 ASR 2, B2).

Tabel 2.4 Skenario atribut kualitas QA-03
| Aspek | Isian |
| :--- | :--- |
| **Sumber** | Pengguna internal (dosen/admin) atau pihak yang menyalahgunakan akses |
| **Stimulus** | Mengubah nilai atau tenggat, atau mencoba menghapus/mengubah catatan audit |
| **Artefak** | Grading Service, Assignment Service, AuditLog Service, Audit DB |
| **Lingkungan** | Periode penilaian dan penutupan nilai |
| **Respons** | Perubahan hanya oleh peran berwenang; setiap aksi penting ditulis sebagai entri append-only dengan hash berantai; upaya ubah atau hapus audit ditolak |
| **Ukuran respons** | 100% aksi penting (unggah, ubah tenggat, hasil kemiripan, nilai) punya entri audit; verifikasi rantai hash mendeteksi 100% entri yang dimanipulasi pada uji; entri tercatat ≤ 1 detik |

Metode: uji pencatatan fungsional dan skrip verifikasi rantai pada data uji yang sengaja dimodifikasi. Status: rencana, belum dijalankan.

ID skenario: QA-04   |   Atribut: Maintainability: modularity dan modifiability   |   Sumber target/asumsi: Target kelompok (UTS B1/B2). Contoh perubahan memakai komposisi nilai dari Wawancara 02.

Tabel 2.5 Skenario atribut kualitas QA-04
| Aspek | Isian |
| :--- | :--- |
| **Sumber** | Tim pengembang PDTI UMI |
| **Stimulus** | Fakultas mengubah aturan: komposisi nilai (mis. 30/20/20/30), tenggat, atau parameter kemiripan |
| **Artefak** | Grading Service (GradeCompositionStrategy), Similarity Worker (SimilarityStrategy), RuleConfigRepository |
| **Lingkungan** | Pemeliharaan di luar jam sibuk |
| **Respons** | Perubahan dilakukan lewat konfigurasi atau strategi baru tanpa mengubah modul lain |
| **Ukuran respons** | Implementasi, uji, dan rilis < 2 hari kerja; 100% uji regresi lulus; ≤ 2 modul tersentuh |

Metode: uji skenario perubahan (ubah bobot nilai) dan pemeriksaan dependensi paket ke bawah saja. Status: rencana, belum dijalankan.

ID skenario: QA-05   |   Atribut: Reliability: availability dan fault tolerance   |   Sumber target/asumsi: Muncul dari wawancara (W-01, W-02, W-03); seluruh angka adalah asumsi desain kelompok.

Tabel 2.6 Skenario atribut kualitas QA-05
| Aspek | Isian |
| :--- | :--- |
| **Sumber** | Gangguan internal atau pemeliharaan pada broker atau worker |
| **Stimulus** | Message Queue atau Similarity Worker tidak tersedia 30 menit pada periode pengumpulan |
| **Artefak** | Submission Service, Message Queue, Scheduler, Object Storage |
| **Lingkungan** | Periode menjelang tenggat |
| **Respons** | Pengumpulan tetap diterima berstatus DITERIMA; Scheduler menjadwalkan ulang event; setelah pulih diproses dengan retry ≤ 3, lalu DLQ |
| **Ukuran respons** | 0 berkas terkonfirmasi hilang; 100% pengumpulan selama gangguan diproses ≤ 60 menit setelah pulih; penerimaan pengumpulan ≥ 99,5% pada 24 jam sebelum tenggat |

Metode: uji kegagalan terkontrol (broker dimatikan 30 menit) di staging. Status: rencana, belum dijalankan.

Utility tree

Kartu skenario mengikuti enam bagian skenario kualitas [4]. Setiap skenario punya ukuran yang dapat diuji; seluruh pengujiannya masih rencana (Bab V).

<img width="910" height="472" alt="image" src="https://github.com/user-attachments/assets/1448aac4-8d57-4b26-be6f-f4e5831f8e3d" />


2.2.1 Prioritas utility tree

Tabel 2.7 Prioritas skenario pada utility tree (Penting, Sulit)
| Atribut | Penyempurnaan | ID QA | Penting / sulit | Alasan |
| :--- | :--- | :---: | :---: | :--- |
| **Performance Efficiency** | Time behaviour dan capacity saat beban puncak | **QA-01** | (H,H) | Gejala utama di wawancara (W-03) dan jalur yang paling memengaruhi struktur; ASR utama. |
| **Security** | Confidentiality dan kontrol akses | **QA-02** | (H,H) | Berkas dan nilai adalah data akademik rahasia; kesalahan otorisasi berdampak besar dan tersebar di banyak jalur. |
| **Security** | Integrity dan accountability (audit) | **QA-03** | (H,M) | Nilai tidak boleh dimanipulasi; teknik append-only dan hash berantai cukup dikenal. |
| **Maintainability** | Modularity dan modifiability | **QA-04** | (H,M) | Aturan akademik berubah (mis. komposisi nilai, W-02); dipilih sebagai driver oleh kelompok sejak UTS. |
| **Reliability** | Availability dan fault tolerance | **QA-05** | (M,M) | Dari W-01 s.d. W-03; dampak tinggi hanya di sekitar tenggat sehingga prioritas menengah. |

2.3 Kendala (Constraints)

Tabel 2.8 Kendala (constraints)
| ID | Kendala | Sumber | Dampak desain |
| :--- | :--- | :--- | :--- |
| **CON-01** | Integrasi dengan basis data pusat SPADA tanpa mengubah skema inti | A3 Tugas Kelompok I (kelompok; belum dikonfirmasi PDTI) | DB layanan sendiri dan SPADA Gateway Adapter; tidak ada akses langsung ke tabel inti |
| **CON-02** | Ukuran berkas maksimum 25 MB | A3 dan BAB I Tugas Kelompok I | Validasi ukuran pada permintaan dan saat konfirmasi; penyimpanan objek terpisah |
| **CON-03** | Kalender akademik: tenggat dan penutupan nilai | A3 | Scheduler dan aturan tenggat terkonfigurasi (zona waktu lokal) |
| **CON-04** | Pemeriksaan kemiripan wajib sesuai kode etik akademik | A3 | Komponen kemiripan wajib ada; hasil disimpan dan diaudit |
| **CON-05** | Mahasiswa hanya mengakses data sendiri; dosen hanya kelasnya | A3 (RBAC) | Access Control di gateway dan signed URL |

2.4 Concern arsitektural

Tabel 2.9 Concern arsitektural
| ID | Concern | Jenis | Catatan |
| :--- | :--- | :--- | :--- |
| **CRN-01** | Pencatatan dan jejak audit terpusat | Internal | Ditangani AuditLog Service (QA-03) |
| **CRN-02** | Penanganan kesalahan dan pengiriman ulang | Internal | Retry bertahap, DLQ, rekonsiliasi (Iterasi 2) |
| **CRN-03** | Modularitas dan kopling rendah | Internal | Struktur paket berlapis, dependensi ke bawah |
| **CRN-04** | Sinkronisasi stambuk mahasiswa baru | Integrasi (W-02) | Lewat adapter SPADA; kontrak dengan PDTI/SIAKAD masih asumsi |
| **CRN-05** | Umpan balik status unggah: progres, konfirmasi, pengingat | Pengalaman pengguna (W-03) | Model status eksplisit dan notifikasi email |
| **CRN-06** | Pemantauan antrean dan biaya cloud | Operasional | Metrik antrean, DLQ, dan biaya penyimpanan |

2.5 Daftar driver terpilih

Tabel 2.10 Daftar driver terpilih (status akhir setelah Iterasi 3)
| ID | Jenis | Ringkasan | Prioritas | Status |
| :--- | :--- | :--- | :---: | :--- |
| **UC-02** | Fungsional | Mengunggah tugas (jalur beban puncak) | Tinggi | Selesai (desain) |
| **UC-03** | Fungsional | Pemeriksaan kemiripan asinkron | Tinggi | Selesai (desain) |
| **UC-04** | Fungsional | Menilai dan sinkron nilai ke SPADA | Menengah | Selesai (desain) |
| **QA-01** | Kualitas | Kinerja pada 500 pengguna, p95 ≤ 3 detik | Tinggi | Selesai (desain) |
| **QA-02** | Kualitas | Akses ilegal ditolak 100% | Tinggi | Selesai (desain) |
| **QA-03** | Kualitas | Aksi penting terauditkan, anti-manipulasi | Menengah | Selesai (desain) |
| **QA-04** | Kualitas | Perubahan aturan < 2 hari kerja | Menengah | Selesai (desain) |
| **QA-05** | Kualitas | Tidak ada berkas hilang saat gangguan | Menengah | Selesai (desain) |
| **CON-01** | Kendala | Integrasi SPADA tanpa ubah skema | Tinggi | Selesai (desain) |
| **CON-02** | Kendala | Batas berkas 25 MB | Menengah | Selesai (desain) |
| **CRN-02** | Concern | Retry, DLQ, rekonsiliasi | Menengah | Selesai (desain) |
| **CRN-05** | Concern | Umpan balik status unggah | Menengah | Sebagian |
