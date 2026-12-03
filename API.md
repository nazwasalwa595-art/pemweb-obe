# Dokumentasi API AbsensiQR

Base URL lokal: `http://localhost/pemweb-obe/api/`
Format: JSON (`Content-Type: application/json; charset=utf-8`). Autentikasi: cookie sesi PHP (`HttpOnly`, `SameSite=Lax`).
Untuk `POST/PUT/PATCH/DELETE` ke `sesi.php` dan `POST` ke `presensi.php`, kirim header `X-CSRF-Token` (didapat dari respons `login` atau `me`).

Bentuk respons: sukses `{"success":true,"message":"...","data":...}`; gagal `{"success":false,"message":"..."}`.

## Tabel Endpoint

| Method | Endpoint | Tujuan | Auth/Role | Request | Response | Status Code |
|:--|:--|:--|:--|:--|:--|:--|
| POST | `auth.php?action=register` | Daftar akun | Publik | JSON: `peran`, `username` (8–18 digit), `nama` (≤100), `email` (≤150), `password` (8–72) | `{success,message}` | 201, 409 (username/email ada), 422, 405, 500 |
| POST | `auth.php?action=login` | Login, mulai sesi | Publik | JSON: `username`, `password` | `{success,message,csrf_token,user{id,username,nama,email,peran}}` | 200, 401, 422, 405, 500 |
| GET | `auth.php?action=me` | Profil + token CSRF | Login | – | `{success,data{id,username,nama,email,peran,created_at},csrf_token}` | 200, 401, 404, 405 |
| POST | `auth.php?action=logout` | Hapus sesi | Publik | – | `{success,message}` | 200, 405 |
| GET | `sesi.php` | Daftar sesi milik dosen + jumlah presensi | Guru/Dosen | – | `{success,count,data[{id,nama_sesi,kode_qr,berlaku_sampai,jumlah_presensi}]}` | 200, 401, 403 |
| GET | `sesi.php?id={id}` | Detail sesi + rekap | Guru/Dosen (pemilik) | query `id` | `{success,data{sesi{...},rekap[{nama,username,status,waktu_absen}]}}` | 200, 400 (id tidak valid), 401, 403, 404 |
| POST | `sesi.php` | Buat sesi | Guru/Dosen + CSRF | JSON: `nama_sesi` (≤100), `kode_qr` (3–50, `A-Za-z0-9_-`), `berlaku_sampai` (`Y-m-d\TH:i`) | `{success,message,data{id}}` | 201, 401, 403, 409 (kode dipakai), 422 |
| PUT / PATCH | `sesi.php?id={id}` | Ubah sesi | Guru/Dosen (pemilik) + CSRF | query `id` + JSON seperti POST | `{success,message}` | 200, 400, 401, 403, 404, 409, 422 |
| DELETE | `sesi.php?id={id}` | Hapus sesi (+ presensinya) | Guru/Dosen (pemilik) + CSRF | query `id` | `{success,message}` | 200, 400, 401, 403, 404 |
| GET | `presensi.php` | Riwayat kehadiran sendiri | Siswa/Mahasiswa | – | `{success,count,data[{nama_sesi,kode_qr,waktu_absen,status}]}` | 200, 401, 403 |
| POST | `presensi.php` | Presensi | Siswa/Mahasiswa + CSRF | JSON: `kode_qr`, `status` (`Hadir`/`Izin`/`Sakit`) | `{success,message}` | 201, 401, 403, 404 (kode tak ada), 409 (sudah presensi), 422 (kode/status tak valid, sesi berakhir) |
| GET | `health.php` | Cek API hidup | Publik | – | `{status,message,timestamp}` | 200, 405 |
| GET | `index.php` | Pesan selamat datang | Publik | – | `{message,status}` | 200 |

Semua endpoint dapat mengembalikan **500** `Terjadi kesalahan internal pada server` (tanpa detail DB/server) dan **405** untuk method yang tidak diizinkan.
