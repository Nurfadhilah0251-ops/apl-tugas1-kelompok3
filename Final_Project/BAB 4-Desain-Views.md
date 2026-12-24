**4.1 Ikhtisar struktur dan views**
Arsitektur akhir Layanan Tugas berupa aplikasi web berlapis (layered) yang dipecah menjadi tujuh modul, dengan pola event-driven untuk pekerjaan berat. Pengguna (mahasiswa, dosen, staf akademik, admin) mengakses antarmuka web yang diteruskan melalui API Gateway. Gateway memverifikasi token JWT dan peran, lalu meneruskan permintaan ke layanan bisnis: Tugas dan Tenggat, Submission, Penilaian, dan Audit.

Saat berkas diunggah, Submission Service memvalidasi tenggat dan ukuran, menyimpan berkas ke Cloud Object Storage, mencatat pengumpulan ke basis data SPADA lewat adapter, lalu mempublikasikan event TugasDikumpulkan ke Message Queue dan segera mengonfirmasi ke mahasiswa. Similarity Service di server pemrosesan terpisah mengonsumsi event itu dan memeriksa kemiripan di latar belakang. Seluruh aktivitas penting dicatat oleh Audit Service. Diagram pada bab ini dibuat ulang konsisten dengan tiga struktur desain kelompok (modul, komponen dan konektor, alokasi) pada repositori.

**4.1.1 Diagram konteks**


![Diagram Konteks](../diagram/Gambar4.1.png)

*Gambar 4.1 Diagram konteks Layanan Tugas   •   ASR-1, ASR-2, ASR-3   •   Aktor dan sistem eksternal: basis data pusat SPADA dan Cloud Object Storage.*

**4.1.2 Gambar arsitektur perangkat lunak**

