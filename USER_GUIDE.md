# Panduan Pengguna AbsensiQR

## Untuk Guru/Dosen
1. **Daftar:** buka `register.html`, pilih **Guru / Dosen**, isi username (NIP/NIDN, angka 8–18 digit), nama, email, kata sandi (min. 8 karakter).
2. **Masuk:** buka `login.html`, isi username dan kata sandi. Anda diarahkan ke dashboard dosen.
3. **Buat sesi:** isi *Nama Mata Kuliah/Sesi*, *Kode QR* (huruf/angka/`-`/`_`, 3–50 karakter, harus unik), dan *Batas Waktu Absen*, lalu **Buat Sesi**.
4. **Tampilkan QR:** pada daftar sesi klik **QR & Rekap**. QR Code muncul, tampilkan ke kelas.
5. **Pantau kehadiran:** tabel rekap diperbarui otomatis tiap 10 detik, atau klik **Muat Ulang**.
6. **Edit/Hapus:** tombol **Edit** mengubah sesi; **Hapus** menghapus sesi beserta rekapnya (ada konfirmasi).
7. Klik **Keluar** setelah selesai.

## Untuk Siswa/Mahasiswa
1. **Daftar** sebagai **Siswa / Mahasiswa** dengan NIM/NIS/NPM, lalu **Masuk**.
2. Pilih **Status Kehadiran** (Hadir/Izin/Sakit).
3. **Scan kamera:** klik **Mulai Scan Kamera**, izinkan akses kamera, arahkan ke QR Code.
4. **Tanpa kamera:** ketik kode QR di kolom manual, klik **Kirim Presensi**.
5. Riwayat tampil di tabel **Riwayat Kehadiran**.

## Pesan Umum
| Pesan | Arti / Tindakan |
|:--|:--|
| Kode QR tidak ditemukan | Kode salah, minta kode ke dosen |
| Sesi sudah berakhir | Batas waktu terlewat, hubungi dosen |
| Anda sudah presensi pada sesi ini | Presensi hanya sekali per sesi |
| Silakan login terlebih dahulu | Sesi habis, masuk kembali |
| Kamera tidak bisa diakses | Izinkan kamera di browser (butuh localhost/HTTPS) atau pakai input manual |
