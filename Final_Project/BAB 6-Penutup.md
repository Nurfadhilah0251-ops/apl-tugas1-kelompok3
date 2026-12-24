**6.1 Kesimpulan dan rekomendasi**

**Kesimpulan.** Layanan Tugas pada SPADA UMI-Kalam (subsistem Assignment & Assessment, FIKOM UMI) membutuhkan arsitektur yang tahan lonjakan akses menjelang tenggat, menjaga kerahasiaan dan integritas berkas serta nilai, dan mudah mengikuti perubahan aturan akademik. Tiga iterasi ADD menghasilkan arsitektur berlapis modular (tujuh modul) dengan pola event-driven: berkas disimpan di Cloud Object Storage (ADR-001), pemeriksaan kemiripan diproses asinkron lewat message queue (ADR-002), akses dikendalikan JWT dan RBAC dengan audit terpisah (ADR-004), dan basis data SPADA diakses lewat adapter (ADR-003).

Semua driver terpetakan ke keputusan, diagram, dan ADR (subbab 5.3). Pemenuhan target kuantitatif (95% di bawah 3 detik pada 500 pengguna, 100% akses ilegal ditolak, perubahan aturan kurang dari 2 hari kerja) baru terbukti pada tingkat desain. Pengujian aktual belum dilakukan.

**Rekomendasi.**
1. Jalankan uji beban 500 permintaan bersamaan, penetration testing dasar, dan uji RBAC sebelum sistem dipakai penuh, agar target atribut kualitas terbukti.
2. Sediakan pemantauan antrean pemeriksaan kemiripan dan akses Object Storage, termasuk pembersihan berkas sementara dan pemantauan biaya.
3. Libatkan PDTI UMI dan LPMI sejak awal agar kebutuhan infrastruktur dan standar mutu terpenuhi; beri informasi berkala kepada mahasiswa dan staf akademik.
4. Tambahkan ADR-003 dan ADR-004 ke folder adr/ setelah disepakati kelompok, dan perbarui ADR tiap ada perubahan keputusan atau regulasi.
5. Kaji karakteristik yang belum menjadi driver utama: Availability (jendela pemeliharaan), Reliability, dan Usability (simpan draf, pengingat tenggat, tampilan ponsel, indikator progres unggah).
6. Lanjutkan dengan prototipe dan validasi kepada pengguna nyata, lalu bandingkan dengan target kuantitatif.
