# ERD AbsensiQR

```mermaid
erDiagram
    users ||--o{ sesi_qr : "membuat (dosen_id)"
    users ||--o{ presensi : "melakukan (user_id)"
    sesi_qr ||--o{ presensi : "dicatat pada (sesi_id)"

    users {
        int id PK
        varchar username UK "angka 8-18 digit"
        varchar nama
        varchar email UK
        varchar password "hash BCRYPT"
        enum peran "Siswa/Mahasiswa | Guru/Dosen"
        timestamp created_at
    }
    sesi_qr {
        int id PK
        int dosen_id FK
        varchar nama_sesi
        varchar kode_qr UK
        datetime berlaku_sampai
        timestamp created_at
    }
    presensi {
        int id PK
        int user_id FK
        int sesi_id FK
        datetime waktu_absen
        enum status "Hadir | Izin | Sakit"
    }
```

## Aturan Relasi
- Satu `users` (Guru/Dosen) memiliki banyak `sesi_qr`; satu `sesi_qr` dimiliki satu dosen.
- Satu `users` (Siswa/Mahasiswa) memiliki banyak `presensi`; satu `sesi_qr` memiliki banyak `presensi`.
- `UNIQUE (user_id, sesi_id)` pada `presensi` memastikan satu orang hanya presensi sekali per sesi.
- `ON DELETE CASCADE`: menghapus user atau sesi ikut menghapus data turunannya.
- Pembatasan peran (dosen vs mahasiswa) ditegakkan di lapisan aplikasi (`requireRole`), bukan di basis data.
