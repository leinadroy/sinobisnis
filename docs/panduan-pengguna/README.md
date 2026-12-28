# Panduan Pengguna Sinobisnis

Panduan ini menunjukkan tampilan aplikasi Sinobisnis yang baru dan cara memakainya, langkah demi langkah. Nomor dalam kurung di teks, misalnya (1), sama dengan nomor merah di gambar.

> Semua nama, nomor paspor, perusahaan, dan nominal di gambar adalah data contoh. Menu yang Anda lihat bisa lebih sedikit, tergantung role Anda.

## Daftar isi

1. [Mulai memakai aplikasi](#1-mulai-memakai-aplikasi)
   - [Login](#login)
   - [Home dan menu](#home-dan-menu)
   - [Cara memakai tabel](#cara-memakai-tabel)
   - [Dipakai di HP](#dipakai-di-hp)
2. [Client](#2-client)
   - [Data Client Visa](#data-client-visa)
   - [Client Archived](#client-archived)
   - [Client List](#client-list)
   - [Data Client Log](#data-client-log)
3. [Invoice](#3-invoice)
   - [Invoice List](#invoice-list)
   - [Create Invoice](#create-invoice)
   - [Mengubah invoice](#mengubah-invoice)
   - [Mencetak invoice](#mencetak-invoice)
   - [Status invoice: DRAFT, FINAL, PAID](#status-invoice-draft-final-paid)
   - [Request To Edit](#request-to-edit)
   - [Update Request](#update-request)
4. [Harga dan master data](#4-harga-dan-master-data)
   - [Kontrak](#kontrak)
   - [Master data: cara menambah dan mengubah](#master-data-cara-menambah-dan-mengubah)
   - [Company](#company)
   - [Bank Account](#bank-account)
   - [Keperluan](#keperluan)
   - [Sponsor Project](#sponsor-project)
   - [Bill To](#bill-to)
5. [User dan akun](#5-user-dan-akun)
   - [Users](#users)
   - [Role](#role)
   - [Role Pgmname (hak akses menu)](#role-pgmname-hak-akses-menu)
   - [Tampilan menurut role](#tampilan-menurut-role)
   - [Edit Profile](#edit-profile)
   - [Change Password](#change-password)
   - [Logout](#logout)
6. [Developer Menu](#6-developer-menu)
   - [Email Reminder](#email-reminder)
   - [Email Template](#email-template)
   - [Email Recipient](#email-recipient)
   - [Tax](#tax)
   - [System Configurator](#system-configurator)
   - [Database](#database)
7. [Pertanyaan yang sering muncul](#7-pertanyaan-yang-sering-muncul)

## 1. Mulai memakai aplikasi

### Login

**Lokasi:** Alamat aplikasi

Setiap user masuk dengan username dan password sendiri. Menu yang tampil mengikuti role user.

**Langkah 1.** Buka alamat aplikasi. Isi **Username** (1) dan **Password** (2), lalu klik **Login** (3).

![Login, langkah 1](img/login-01.png)

**Langkah 2.** Bila username atau password salah, pesan merah (1) muncul. Perbaiki isian lalu klik **Login** lagi.

![Login, langkah 2](img/login-02.png)

### Home dan menu

**Lokasi:** Home

Halaman pertama setelah login.

**Langkah 1.** Nama dan role Anda tampil di kanan atas (1). Label di sebelahnya (2) menunjukkan database yang sedang dipakai. Menu ada di kiri (3).

![Home dan menu, langkah 1](img/home-dan-menu-01.png)

**Langkah 2.** Klik nama grup, misalnya **Data** (1), untuk membuka isinya. Klik salah satu menu (2) untuk membuka halamannya.

![Home dan menu, langkah 2](img/home-dan-menu-02.png)

### Cara memakai tabel

**Lokasi:** Berlaku di semua halaman daftar

Semua daftar (client, invoice, master data, user) memakai tabel yang sama, jadi cara pakainya juga sama.

**Langkah 1.** Bagian tabel: tombol aksi (1), kotak cari (2), pilihan kolom (3), dan judul kolom yang bisa diklik untuk mengurutkan (4).

![Cara memakai tabel, langkah 1](img/cara-memakai-tabel-01.png)

**Langkah 2.** Ketik di kotak cari (1). Hasil menyesuaikan sendiri, tidak perlu menekan Enter. Kosongkan kotaknya untuk menampilkan semua data lagi.

![Cara memakai tabel, langkah 2](img/cara-memakai-tabel-02.png)

**Langkah 3.** Klik **Kolom** (1), lalu centang atau hilangkan centang nama kolom (2) untuk menampilkan atau menyembunyikannya.

![Cara memakai tabel, langkah 3](img/cara-memakai-tabel-03.png)

**Langkah 4.** Di bawah tabel ada jumlah data (1) dan tombol pindah halaman (2).

![Cara memakai tabel, langkah 4](img/cara-memakai-tabel-04.png)

### Dipakai di HP

**Lokasi:** Semua halaman

Aplikasi bisa dibuka dari browser HP dengan alamat yang sama.

**Langkah 1.** Menu dibuka lewat tombol garis tiga di kiri atas.

<img src="img/dipakai-di-hp-01.png" alt="Dipakai di HP, langkah 1" width="360">

**Langkah 2.** Daftar tampil sebagai kartu, satu kartu per client. **Filter** (1) dan pencarian tetap tersedia.

<img src="img/dipakai-di-hp-02.png" alt="Dipakai di HP, langkah 2" width="360">

**Langkah 3.** Form tampil satu kolom, tombol **Save** (1) tetap di bawah layar.

<img src="img/dipakai-di-hp-03.png" alt="Dipakai di HP, langkah 3" width="360">

## 2. Client

### Data Client Visa

**Lokasi:** Data → Data Client Visa

Daftar semua permohonan client: dokumen, tanggal proses, masa berlaku, dan nomor invoice.

**Langkah 1.** Warna baris menunjukkan masa berlaku dokumen: merah = sudah expired, oranye = 30 hari lagi atau kurang, kuning = 60 hari lagi atau kurang. Client yang sedang diperpanjang tidak diberi warna. Klik **nama client** (1) atau ikon pensil (2) untuk membuka datanya.

![Data Client Visa, langkah 1](img/data-client-visa-01.png)

#### Menyaring data

**Langkah 1.** Klik **Filter** (1), isi kriteria yang diperlukan (2), lalu klik **Apply** (3). **Clear** (4) menghapus semua kriteria.

![Data Client Visa, langkah 1](img/data-client-visa-03.png)

**Langkah 2.** Contoh hasil saringan "Expired dalam 60 hari". Tombol **Export** (1) mengunduh file CSV (bisa dibuka di Excel) berisi data sesuai saringan dan pencarian yang sedang aktif.

![Data Client Visa, langkah 2](img/data-client-visa-04.png)

#### Menambah client

**Langkah 1.** Di daftar client klik **Insert**. Pilih **Client Sponsor** (1), lalu **Client Project** (2) milik sponsor itu. Isi **Nama Client** (3, wajib) dan pilih **Keperluan** (4). Tanggal cukup diketik angkanya, misalnya 28122026 (menjadi 28/12/2026), atau dipilih lewat ikon kalender.

![Data Client Visa, langkah 1](img/data-client-visa-06.png)

**Langkah 2.** Setelah tanggal dokumen (1) diisi, **Expired Dokumen** (2) terhitung otomatis dari periode Keperluan. Nilainya masih bisa diubah. Isi **Proses Perpanjangan** (3) bila dokumen sedang diperpanjang; selama terisi, reminder expired tidak dikirim.

![Data Client Visa, langkah 2](img/data-client-visa-07.png)

**Langkah 3.** Klik **Save** (1) untuk menyimpan, atau **Save & New** (2) untuk menyimpan lalu langsung mengisi client berikutnya dengan sponsor dan project yang sama.

![Data Client Visa, langkah 3](img/data-client-visa-08.png)

**Langkah 4.** Pesan hijau (1) menandakan data tersimpan. Halaman client langsung terbuka.

![Data Client Visa, langkah 4](img/data-client-visa-09.png)

#### Melampirkan dokumen

**Langkah 1.** Di panel **Attachment** klik **(+) Add Attachment** (1) lalu pilih satu atau beberapa file. Ukuran tiap file paling besar 20 MB.

![Data Client Visa, langkah 1](img/data-client-visa-11.png)

**Langkah 2.** Klik nama file (1) untuk melihatnya di tab baru, ikon panah (2) untuk mengunduh, atau ikon tempat sampah (3) untuk menghapus.

![Data Client Visa, langkah 2](img/data-client-visa-12.png)

#### Menulis catatan

**Langkah 1.** Di panel **Conversation** tulis catatan (1) lalu klik **Kirim** (2). Nama penulis dan waktunya ikut tersimpan.

![Data Client Visa, langkah 1](img/data-client-visa-14.png)

**Langkah 2.** Catatan muncul di panel (1). Riwayat perubahan data (2) ada di bawahnya.

![Data Client Visa, langkah 2](img/data-client-visa-15.png)

#### Mengubah, menyalin, mengarsipkan, dan menghapus

**Langkah 1.** Ubah isian yang perlu lalu klik **Save** (1). **Permohonan baru untuk client ini** (2) membuka form baru dengan data orang yang sama. Ikon tempat sampah (3) menghapus client.

![Data Client Visa, langkah 1](img/data-client-visa-17.png)

**Langkah 2.** Untuk mengarsipkan, centang **Client Is Archived** (1), isi alasannya (2), lalu klik **Save** (3). Client pindah ke menu Client Archived.

![Data Client Visa, langkah 2](img/data-client-visa-18.png)

**Langkah 3.** Menghapus selalu meminta konfirmasi. Klik **Yes, hapus** (1) untuk melanjutkan atau **No** (2) untuk batal. Client yang sudah masuk invoice tidak bisa dihapus.

![Data Client Visa, langkah 3](img/data-client-visa-19.png)

### Client Archived

**Lokasi:** Data → Client Archived

Client yang sudah diarsipkan. Datanya tetap ada, hanya dipisah dari daftar utama.

**Langkah 1.** Kolom **Alasan Archive** (1) menampilkan alasannya. Untuk mengembalikan client, buka datanya (2), hilangkan centang **Client Is Archived**, lalu **Save**.

![Client Archived, langkah 1](img/client-archived-01.png)

### Client List

**Lokasi:** Data → Client List

Daftar per orang: satu baris untuk satu orang, walaupun permohonannya lebih dari satu.

**Langkah 1.** **Jumlah Permohonan** (1) menunjukkan berapa kali orang itu diproses. **Edit** (2) membuka permohonan terakhir, **Riwayat** (3) menampilkan semua permohonannya, dan **Permohonan baru** (4) membuat permohonan baru dengan data orang itu.

![Client List, langkah 1](img/client-list-01.png)

### Data Client Log

**Lokasi:** Data → Data Client Log

Catatan siapa mengubah data client apa dan kapan.

**Langkah 1.** Tiap baris berisi waktu, user (1), jenis perubahan (2), dan isi data saat itu. Klik nomor client (3) untuk membuka datanya.

![Data Client Log, langkah 1](img/data-client-log-01.png)

## 3. Invoice

### Invoice List

**Lokasi:** Data → Invoice List

Daftar semua invoice beserta status dan totalnya.

**Langkah 1.** Klik **nomor invoice** (1) untuk membuka, ikon printer (2) untuk mencetak. Gambar gembok (3) berarti invoice terkunci. Jumlah nominal sesuai saringan ada di kanan bawah (4).

![Invoice List, langkah 1](img/invoice-list-01.png)

**Langkah 2.** **Filter** (1) menyaring menurut status, sponsor, Bill To, dan tanggal. Klik **Apply** (2) untuk menerapkan. **Export** (3) mengunduh file CSV sesuai saringan.

![Invoice List, langkah 2](img/invoice-list-02.png)

**Langkah 3.** Menghapus invoice dilakukan dari form-nya dan selalu meminta konfirmasi (1). Nomor invoice di data client dikosongkan, sehingga client bisa dibuatkan invoice lagi. Invoice FINAL dan PAID hanya bisa dihapus oleh penyetuju.

![Invoice List, langkah 3](img/invoice-list-03.png)

### Create Invoice

**Lokasi:** Data → Create Invoice

Membuat invoice dari client yang belum punya nomor invoice.

**Langkah 1.** Saring client bila perlu: pilih **Sponsor** (1), project, atau ketik nama/no paspor (2), lalu klik **Search** (3).

![Create Invoice, langkah 1](img/create-invoice-01.png)

**Langkah 2.** Centang client yang ditagih (1). Pilih **Company** (2); company menentukan format nomor invoice. **Bill To** (3) terisi dari project client dan bisa diganti. Klik **Create Invoice** (4).

![Create Invoice, langkah 2](img/create-invoice-02.png)

**Langkah 3.** Invoice dibuat dengan status **DRAFT** (1) dan nomor otomatis (2). Harga diambil dari Kontrak milik Bill To. Lampiran client (3) ikut masuk ke invoice.

![Create Invoice, langkah 3](img/create-invoice-03.png)

> **Catatan:** Bila pesan menyebut ada grup yang belum punya harga, isi harganya sendiri di bagian Detail, atau lengkapi dulu Kontrak Bill To itu.

### Mengubah invoice

**Lokasi:** Data → Invoice List → klik nomor invoice

Selama masih DRAFT, semua isi invoice bisa diubah.

**Langkah 1.** Bagian atas berisi nomor, company, sponsor, Bill To, tanggal invoice (1), status (2), dan rekening bank (3). **Additional Information** (4) tampil sebagai "Important Information" di cetakan.

![Mengubah invoice, langkah 1](img/mengubah-invoice-01.png)

**Langkah 2.** Bagian **Detail** dibagi per grup. Satu grup = sekelompok client dengan layanan yang sama. Ubah nama layanan (1), jumlah orang (2), dan harga per orang (3). Totalnya terhitung sendiri.

![Mengubah invoice, langkah 2](img/mengubah-invoice-02.png)

**Langkah 3.** **Add Item** (1) menambah layanan di grup itu. **Add Client** (2) menambah nama orang. **Hapus grup** (3) dan tanda silang (4) menghapus baris. Semua perubahan baru berlaku setelah **Save**.

![Mengubah invoice, langkah 3](img/mengubah-invoice-03.png)

**Langkah 4.** Jendela **Pilih Client** hanya menampilkan client yang belum ber-invoice. Cari namanya (1), centang (2), lalu klik **Pilih** (3).

![Mengubah invoice, langkah 4](img/mengubah-invoice-04.png)

**Langkah 5.** **Add Tax** (1) menambah pajak dari daftar Tax. Nilainya dihitung dari persentase. **Invoice Total** (2) dan terbilangnya langsung menyesuaikan.

![Mengubah invoice, langkah 5](img/mengubah-invoice-05.png)

**Langkah 6.** Klik **Save** (1) untuk menyimpan. Pesan hijau (2) menandakan invoice tersimpan.

![Mengubah invoice, langkah 6](img/mengubah-invoice-06.png)

#### Lampiran invoice

**Langkah 1.** Lampiran dari client masuk otomatis (1). File lain ditambahkan lewat **(+) Add Attachment** (2). Tambah dan hapus lampiran hanya bisa selama invoice tidak terkunci.

![Mengubah invoice, langkah 1](img/mengubah-invoice-08.png)

### Mencetak invoice

**Lokasi:** Tombol Print Invoice di form invoice

Melihat cetakan, mencetak, atau mengunduh PDF.

**Langkah 1.** Klik **Print Invoice** (1) untuk membuka cetakan di tab baru. **PDF + Lampiran** (2) langsung membuat satu PDF berisi invoice dan semua lampirannya.

![Mencetak invoice, langkah 1](img/mencetak-invoice-01.png)

**Langkah 2.** Di halaman cetak: **Print** (1) membuka dialog cetak, **PDF Invoice** (2) mengunduh invoice saja, **PDF Invoice + Lampiran** (3) mengunduh invoice beserta lampirannya.

![Mencetak invoice, langkah 2](img/mencetak-invoice-02.png)

> **Catatan:** Bentuk cetakan mengikuti nomor invoice: SML, RTS, atau JCSS.

**Langkah 3.** Contoh cetakan model RTS.

<img src="img/mencetak-invoice-04.png" alt="Mencetak invoice, langkah 3" width="360">

**Langkah 4.** Contoh cetakan model JCSS.

<img src="img/mencetak-invoice-05.png" alt="Mencetak invoice, langkah 4" width="360">

### Status invoice: DRAFT, FINAL, PAID

**Lokasi:** Data → Invoice List → klik nomor invoice

DRAFT masih bebas diubah. FINAL dan PAID terkunci.

**Langkah 1.** Bila invoice sudah benar, ubah **Invoice Status** (1) menjadi FINAL lalu klik **Save** (2). Setelah itu invoice terkunci.

![Status invoice: DRAFT, FINAL, PAID, langkah 1](img/status-invoice-draft-final-p-01.png)

**Langkah 2.** Invoice FINAL menampilkan keterangan terkunci (1). Isinya tidak bisa diubah, tetapi tetap bisa dicetak.

![Status invoice: DRAFT, FINAL, PAID, langkah 2](img/status-invoice-draft-final-p-02.png)

**Langkah 3.** Saat pembayaran diterima, klik **Mark as PAID**, isi **Paid Date** (1, wajib), lalu klik **Yes** (2).

![Status invoice: DRAFT, FINAL, PAID, langkah 3](img/status-invoice-draft-final-p-03.png)

**Langkah 4.** Status berubah menjadi **PAID** (1). **Invoice Paid Date** (2) terisi sesuai tanggal tadi. Tanggal pembayaran di data client ikut diperbarui.

![Status invoice: DRAFT, FINAL, PAID, langkah 4](img/status-invoice-draft-final-p-04.png)

### Request To Edit

**Lokasi:** Form invoice FINAL atau PAID

Meminta izin mengubah invoice yang sudah terkunci.

**Langkah 1.** Di invoice yang terkunci klik **Request To Edit** (1).

![Request To Edit, langkah 1](img/request-to-edit-01.png)

**Langkah 2.** Tulis alasan (1, boleh kosong) lalu klik **Kirim** (2). Alasan tidak tersimpan di database, jadi sampaikan juga langsung ke penyetuju.

![Request To Edit, langkah 2](img/request-to-edit-02.png)

**Langkah 3.** Status permintaan (1) tampil di form. Selama belum dipakai, permintaan bisa dibatalkan lewat **Cancel Request** (2).

![Request To Edit, langkah 3](img/request-to-edit-03.png)

### Update Request

**Lokasi:** Data → Update Request

Daftar permintaan edit invoice. Hanya role yang diberi hak edit di menu ini yang bisa menyetujui.

**Langkah 1.** Klik **Approve** (1) untuk mengizinkan atau **Reject** (2) untuk menolak. Saring status di kotak (3).

![Update Request, langkah 1](img/update-request-01.png)

**Langkah 2.** Setelah disetujui, muncul keterangan hijau (1). Invoice bisa diubah **satu kali**; setelah **Save** (2) invoice terkunci lagi.

![Update Request, langkah 2](img/update-request-02.png)

## 4. Harga dan master data

### Kontrak

**Lokasi:** Data → Kontrak

Daftar harga per Bill To. Harga di sini dipakai otomatis saat Create Invoice.

**Langkah 1.** Klik nama **Bill To** (1) untuk membuka kontrak, atau **Insert** (2) untuk membuat baru.

![Kontrak, langkah 1](img/kontrak-01.png)

**Langkah 2.** Isi **Tanggal Kontrak** (1) dan **Bill To** (2). Kontrak berlaku untuk invoice bertanggal sama atau sesudahnya. Pilih **Keperluan** (3), isi harganya (4), tambah baris lewat **Add Item** (5), lalu **Save** (6).

![Kontrak, langkah 2](img/kontrak-02.png)

### Master data: cara menambah dan mengubah

**Lokasi:** Data → Company, Bank Account, Keperluan, Sponsor, Sponsor Project, Bill To

Keenam menu ini, juga Tax, Email Template, dan Email Recipient, memakai cara kerja yang sama.

**Langkah 1.** Klik **Insert** (1) untuk menambah, ikon pensil (2) untuk mengubah, ikon tempat sampah (3) untuk menghapus.

![Master data: cara menambah dan mengubah, langkah 1](img/master-data-cara-menambah-da-01.png)

**Langkah 2.** Isi form. Kolom bertanda bintang wajib diisi (1). Klik **Save** (2). **Back To List** (3) kembali tanpa menyimpan.

![Master data: cara menambah dan mengubah, langkah 2](img/master-data-cara-menambah-da-02.png)

**Langkah 3.** Data tersimpan dan daftar terbuka lagi (1).

![Master data: cara menambah dan mengubah, langkah 3](img/master-data-cara-menambah-da-03.png)

> **Catatan:** Data yang masih dipakai (misalnya Sponsor yang punya client) tidak bisa dihapus. Hilangkan centang **Is Active** bila sudah tidak dipakai.

### Company

**Lokasi:** Data → Company

Perusahaan penerbit invoice.

**Langkah 1.** Daftar Company.

![Company, langkah 1](img/company-01.png)

**Langkah 2.** **Invoice No Format** (1) menentukan bentuk nomor invoice, dan **Invoice Last No** (2) adalah nomor terakhir; nomor berikutnya otomatis naik satu. **Invoice Information** (3) dan **Signed By** di bawahnya tampil di cetakan.

![Company, langkah 2](img/company-02.png)

### Bank Account

**Lokasi:** Data → Bank Account

Rekening yang dicetak di invoice.

**Langkah 1.** Daftar Bank Account.

![Bank Account, langkah 1](img/bank-account-01.png)

**Langkah 2.** Isi nama bank (1), nama pemilik rekening (2), dan nomor rekening (3).

![Bank Account, langkah 2](img/bank-account-02.png)

### Keperluan

**Lokasi:** Data → Keperluan

Jenis layanan, masa berlaku dokumennya, dan jadwal remindernya.

**Langkah 1.** Daftar Keperluan.

![Keperluan, langkah 1](img/keperluan-01.png)

**Langkah 2.** **Periode** (1), satuannya (2), dan **Sumber Data** (3) dipakai menghitung Expired Dokumen. Kolom reminder (4) dan (5) menentukan berapa hari sebelum expired email dikirim; 0 berarti tidak dikirim.

![Keperluan, langkah 2](img/keperluan-02.png)

> **Catatan:** Keterangan di halaman ini menulis "0 = default". Yang berlaku: 0 = reminder itu tidak dikirim.

### Sponsor Project

**Lokasi:** Data → Sponsor Project

Project milik sponsor beserta data perusahaan penagihannya.

**Langkah 1.** Daftar Sponsor Project.

![Sponsor Project, langkah 1](img/sponsor-project-01.png)

**Langkah 2.** Pilih **Sponsor** (1) dan isi **Project Name** (2). **Company Name** (3) dan **NPWP** (4) dipakai mencari Bill To saat Create Invoice.

![Sponsor Project, langkah 2](img/sponsor-project-02.png)

### Bill To

**Lokasi:** Data → Bill To

Perusahaan yang ditagih.

**Langkah 1.** Daftar Bill To.

![Bill To, langkah 1](img/bill-to-01.png)

**Langkah 2.** Isi **Company Name** (1), **NPWP** (2), dan alamat (3) seperti yang harus tampil di invoice.

![Bill To, langkah 2](img/bill-to-02.png)

## 5. User dan akun

### Users

**Lokasi:** Security → Users

Membuat dan mengatur akun user.

**Langkah 1.** Klik **Insert** (1) untuk user baru, atau ikon pensil (2) untuk mengubah.

![Users, langkah 1](img/users-01.png)

**Langkah 2.** Isi nama, username, dan email. Pilih **Role** (1), isi password dua kali (2), lalu **Save** (3). Untuk menonaktifkan user, hilangkan centang **Is Active** (4).

![Users, langkah 2](img/users-02.png)

> **Catatan:** Saat mengubah user, kosongkan password bila tidak ingin menggantinya.

### Role

**Lokasi:** Security → Role

Kelompok hak akses. Tiap user punya satu role.

**Langkah 1.** **Hak akses** (1) membuka pengaturan menu untuk role itu. Pensil (2) mengganti namanya. Role **Developer** selalu punya akses penuh.

![Role, langkah 1](img/role-01.png)

**Langkah 2.** **Insert** membuka jendela role baru. Isi namanya (1) lalu **Save** (2). Setelah itu atur hak aksesnya.

![Role, langkah 2](img/role-02.png)

### Role Pgmname (hak akses menu)

**Lokasi:** Developer Menu → Role Pgmname

Mengatur menu yang boleh dilihat dan diubah tiap role.

**Langkah 1.** Pilih role (1). Centang **Lihat** (2) supaya menunya tampil, dan **Edit** (3) supaya user boleh menambah, mengubah, dan menghapus. Klik **Save** (4) setelah selesai.

![Role Pgmname (hak akses menu), langkah 1](img/role-pgmname-hak-akses-menu-01.png)

### Tampilan menurut role

**Lokasi:** Contoh role Viewer

Menu dan tombol menyesuaikan hak akses. Bila menu yang Anda butuhkan tidak ada, minta Developer mengaturnya.

**Langkah 1.** User dengan role Viewer hanya melihat menu yang diizinkan (1).

![Tampilan menurut role, langkah 1](img/tampilan-menurut-role-01.png)

**Langkah 2.** Role yang hanya punya hak **Lihat** bisa membuka data, tetapi isiannya abu-abu dan tombol **Save** tidak ada.

![Tampilan menurut role, langkah 2](img/tampilan-menurut-role-02.png)

### Edit Profile

**Lokasi:** Account → Edit Profile

Mengubah nama dan email sendiri.

**Langkah 1.** Ubah **Fullname** (1) atau **Email** (2), lalu **Save** (3). Username dan role hanya bisa diubah lewat menu Users.

![Edit Profile, langkah 1](img/edit-profile-01.png)

### Change Password

**Lokasi:** Account → Change Password

Mengganti password sendiri.

**Langkah 1.** Isi password lama (1), password baru (2), dan ulangi password baru (3). Klik **Change Password** (4).

![Change Password, langkah 1](img/change-password-01.png)

### Logout

**Lokasi:** Account → Logout

Keluar dari aplikasi.

**Langkah 1.** Klik **Logout** (1) setelah selesai, terutama di komputer yang dipakai bersama.

![Logout, langkah 1](img/logout-01.png)

## 6. Developer Menu

### Email Reminder

**Lokasi:** Developer Menu → Email Reminder

Daftar client yang jatuh pada hari reminder, dan pengiriman emailnya.

**Langkah 1.** Bagian atas menunjukkan kesiapan email dan jadwal otomatis berikutnya (1). Angka di tiap kategori (2) adalah jumlah client hari ini.

![Email Reminder, langkah 1](img/email-reminder-01.png)

**Langkah 2.** Pilih tanggal: **Hari ini**, **Besok** (1), atau tanggal lain (2). Tanggal selain hari ini hanya untuk melihat dan mencetak daftar.

![Email Reminder, langkah 2](img/email-reminder-02.png)

**Langkah 3.** Klik **Print / PDF** (1) untuk mencetak daftar kategori ini, atau (2) untuk semua kategori sekaligus.

![Email Reminder, langkah 3](img/email-reminder-03.png)

**Langkah 4.** Contoh daftar reminder siap cetak.

![Email Reminder, langkah 4](img/email-reminder-04.png)

#### Mengirim email reminder

**Langkah 1.** **Kirim reminder sekarang** (1) mengirim reminder hari ini ke Email Recipient; yang sudah terkirim tidak dikirim lagi. **Kirim ulang (paksa)** (2) mengirim semuanya lagi, sehingga penerima bisa mendapat email ganda.

![Email Reminder, langkah 1](img/email-reminder-06.png)

**Langkah 2.** **Kirim ke alamat tertentu** mengirim reminder hari ini ke alamat yang Anda ketik saja. Isi **To** (1) dan **CC** (2, boleh kosong), pisahkan beberapa alamat dengan koma, lalu klik **Kirim** (3).

![Email Reminder, langkah 2](img/email-reminder-07.png)

**Langkah 3.** Tab **Notification Log** (1) mencatat setiap pengiriman. Status (2): SENT = terkirim, NOT SENT = tidak dikirim, FAILED = gagal.

![Email Reminder, langkah 3](img/email-reminder-08.png)

### Email Template

**Lokasi:** Developer Menu → Email Template

Isi email untuk tiap jenis reminder.

**Langkah 1.** Ubah **Template Subject** (1) atau isi email (2). Tulisan `@@ClientData@@` wajib ada karena diganti tabel client; `@@Keperluan@@` diganti nama Keperluan.

![Email Template, langkah 1](img/email-template-01.png)

### Email Recipient

**Lokasi:** Developer Menu → Email Recipient

Penerima email reminder.

**Langkah 1.** Penerima bertanda **Accounting** (1) mendapat reminder invoice. Lainnya mendapat reminder dokumen. Hanya penerima yang aktif (2) dikirimi email.

![Email Recipient, langkah 1](img/email-recipient-01.png)

### Tax

**Lokasi:** Developer Menu → Tax

Daftar pajak yang bisa dipilih di invoice.

**Langkah 1.** **ADDITION** menambah total invoice, **REDUCTION** mengurangi (1).

![Tax, langkah 1](img/tax-01.png)

### System Configurator

**Lokasi:** Developer Menu → System Configurator

Pengaturan email dan jadwal reminder. Untuk Developer.

**Langkah 1.** Tiap baris disimpan sendiri lewat tombol **Simpan** (1). Uji pengiriman email lewat **Tes SMTP** (2).

![System Configurator, langkah 1](img/system-configurator-01.png)

**Langkah 2.** **Reminder Enabled** (1): 1 = reminder otomatis aktif, 0 = nonaktif. **Reminder Cron** (2) menentukan jam kirim, misalnya `0 7 * * *` = setiap hari jam 07:00.

![System Configurator, langkah 2](img/system-configurator-02.png)

### Database

**Lokasi:** Developer Menu → Database

Memilih database yang dipakai aplikasi. Hanya untuk role Developer.

**Langkah 1.** Database yang sedang dipakai bertanda **AKTIF** (1). **Tes koneksi** (2) memeriksa apakah database bisa dipakai. **Pakai database ini** (3) memindahkan aplikasi ke database itu.

![Database, langkah 1](img/database-01.png)

**Langkah 2.** Pindah database berlaku untuk **semua user** dan semuanya harus login ulang. Untuk Production, nama database harus diketik (1) sebelum tombol **Pindah** (2) bisa diklik.

![Database, langkah 2](img/database-02.png)

## 7. Pertanyaan yang sering muncul

**Menu yang saya cari tidak ada.** Role Anda belum diberi hak untuk menu itu. Minta Developer mengaturnya di Role Pgmname.

**Tanggal yang saya ketik hilang.** Tanggalnya belum lengkap atau tidak ada di kalender, misalnya 31/02/2026. Ketik hari, bulan, dan tahun 4 angka (28122026 atau 28/12/2026), atau pilih lewat ikon kalender.

**Invoice tidak bisa diubah.** Statusnya FINAL atau PAID. Pakai Request To Edit.

**Client tidak muncul di Create Invoice.** Client itu sudah punya nomor invoice, atau tidak cocok dengan saringan. Klik Clear lalu cari lagi.

**Harga di invoice kosong.** Bill To itu belum punya Kontrak yang berlaku untuk Keperluan tersebut. Isi harganya di invoice, atau lengkapi Kontrak.

**Client atau master data tidak bisa dihapus.** Datanya masih dipakai. Arsipkan client, atau hilangkan centang Is Active di master data.

**Saya diminta login lagi.** Sesi login sudah berakhir, atau Developer memindahkan database. Login seperti biasa.
