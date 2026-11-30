# Keperluan untuk Reminder ke-2 (koreksi Reminder 60/30)

Dicek: 30 November 2026 (data production dan staging)

**Aturan baru:**

- **Reminder ke-1** (Reminder Expired): **60 hari** sebelum Expired Dokumen. Template email 1 "Reminder Expired Dokumen".
- **Reminder ke-2** (Reminder Expired ke-2): **30 hari** sebelum Expired Dokumen. Template email 4 "Reminder Ke 2 Expired Dokumen".

Diatur per Keperluan lewat **Data → Keperluan**, di kolom *Reminder Expired (hari)* dan *Reminder Expired ke-2 (hari)*.

## Daftar Keperluan (27)

| No | Kelompok | ID | Nama Keperluan | Reminder 1 | Reminder 2 | Staging | Production |
|---:|---|---:|---|---:|---:|---|---|
| 1 | Semua New ITAS | 43 | New ITAS 312 - 2 Months | 60 | 30 | ✅ Sudah | ⏳ Belum (Reminder 2 = 0) |
| 2 | Semua New ITAS | 8 | New ITAS 312 - 6 Months | 60 | 30 | ✅ Sudah | ⏳ Belum |
| 3 | Semua New ITAS | 42 | New ITAS 312 - 7 Months | 60 | 30 | ✅ Sudah | ⏳ Belum |
| 4 | Semua New ITAS | 54 | New ITAS 312 - 8 Months | 60 | 30 | ✅ Sudah | ⏳ Belum |
| 5 | Semua New ITAS | 82 | New ITAS 312 - 9 Months | 60 | 30 | ✅ Sudah | ⏳ Belum |
| 6 | Semua New ITAS | 94 | NEW ITAS 11 Bulan | 60 | 30 | ✅ Sudah | ⏳ Belum |
| 7 | Semua New ITAS | 10 | New ITAS 312 - 12 Months | 60 | 30 | ✅ Sudah | ⏳ Belum |
| 8 | MERP ITAP | 57 | MERP ITAP (Izin Masuk Kembali) | 60 | 30 | ✅ Sudah | ⏳ Belum |
| 9 | Kitas Investor | 47 | Kitas Investor | 60 | 30 | ✅ Sudah | ⏳ Belum |
| 10 | ITAS Penyatuan Keluarga | 7 | ITAS Penyatuan Keluarga 317 | 60 | 30 | ✅ Sudah | ⏳ Belum |
| 11 | Semua ITAS Extension | 67 | ITAS Extention 3 MONTHS | 60 | 30 | ✅ Sudah | ⏳ Belum |
| 12 | Semua ITAS Extension | 11 | ITAS Extension 6 Months | 60 | 30 | ✅ Sudah | ⏳ Belum |
| 13 | Semua ITAS Extension | 12 | ITAS Extension 7 Months | 60 | 30 | ✅ Sudah | ⏳ Belum |
| 14 | Semua ITAS Extension | 51 | ITAS Extention 8 Months | 60 | 30 | ✅ Sudah | ⏳ Belum |
| 15 | Semua ITAS Extension | 13 | ITAS Extension 12 Months | 60 | 30 | ✅ Sudah | ⏳ Belum |
| 16 | Semua ITAS Extension | 41 | ITAS Extension 317 | 60 | 30 | ✅ Sudah | ⏳ Belum |
| 17 | Semua ITAS Extension | 38 | EXTEND KITAS | 60 | 30 | ✅ Sudah | ⏳ Belum |
| 18 | ITAP | 87 | ITAP | 60 | 30 | ✅ Sudah | ⏳ Belum |
| 19 | Semua Extend ITAS Investor | 58 | Extend ITAS Investor 12 Bulan | 60 | 30 | ✅ Sudah | ⏳ Belum |
| 20 | Semua Extend ITAS Investor | 96 | Extend ITAS Investor 24 Bulan | 60 | 30 | ✅ Sudah | ⏳ Belum |
| 21 | Extend ITAS Penyatuan Keluarga | 85 | Extend ITAS Penyatuan Keluarga | 60 | 30 | ✅ Sudah | ⏳ Belum |
| 22 | Alih Status | 14 | Alih Status 6 Bulan | 60 | 30 | ✅ Sudah | ⏳ Belum |
| 23 | Alih Status | 15 | Alih Status 7 Bulan | 60 | 30 | ✅ Sudah | ⏳ Belum |
| 24 | Alih Status | 97 | Alih Status 10 Months | 60 | 30 | ✅ Sudah | ✅ Sudah |
| 25 | Alih Status | 95 | Alih Status 11 Months | 60 | 30 | ✅ Sudah | ⏳ Belum |
| 26 | Alih Status | 16 | Alih Status 12 Months | 60 | 30 | ✅ Sudah | ⏳ Belum |
| 27 | Alih Status | 50 | Alih Status ITAS ke ITAP | 60 | 30 | ✅ Sudah | ⏳ Belum |

**Ringkasan:**

- **Staging:** semua 27 sudah 60/30.
- **Production:** baru 1 yang sudah 60/30, yaitu ID 97. Untuk 26 lainnya, *Reminder Expired ke-2* masih perlu diisi 30.

## Sengaja tidak diubah

| ID | Nama Keperluan | Reminder 1 | Reminder 2 | Alasan |
|---:|---|---:|---:|---|
| 66 | ITAS Extention 2 Months | 30 | 0 | Masa berlaku pendek, jadi tetap satu reminder di 30 hari (keputusan user) |

## Sudah punya Reminder ke-2 sebelumnya (di luar koreksi ini)

| ID | Nama Keperluan | Reminder 1 | Reminder 2 |
|---:|---|---:|---:|
| 75 | Visa Indeks C18 | 60 | 14 |
| 4 | Business Visa 211 Extend 1 | 14 | 60 |
| 5 | Business Visa 211 Extend 2 | 14 | 60 |

## Catatan

- Tabel `keperluan` dipakai bersama aplikasi lama (GeneXus), yang masih mengirim reminder setiap hari jam 07:00 WIB. Begitu Reminder ke-2 diisi 30 di production, aplikasi lama mulai mengirim "Schedule 2nd" keesokan harinya.
- Email Reminder ke-2 dikirim ke Email Recipient aktif yang bukan Accounting, sama dengan Reminder ke-1.
- Aplikasi lama hanya mengirim ke client yang tepat 30 hari sebelum Expired. Client yang sudah kurang dari 30 hari saat setting diaktifkan tidak mendapat Reminder ke-2.
- Aplikasi baru menyusulkan hari yang terlewat, maksimal 7 hari ke belakang. *Reminder Enabled* di aplikasi baru tetap mati selama aplikasi lama masih mengirim.
- Test di staging (30 Nov 2026): kirim manual ke leinad.roy@gmail.com berhasil, 5 email. Salah satunya "Schedule 2nd Alih Status 12 Months" untuk client dengan sisa tepat 30 hari.
