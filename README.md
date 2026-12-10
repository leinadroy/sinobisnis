# Smlgroupid — Sinobisnis

Monorepo aplikasi **Sinobisnis** (PT Sinobisnis Mitra Lestari). Aplikasi baru ini **menggantikan seluruh** aplikasi lama
GeneXus (https://smlgroupid.com/sinobisnis), dengan tetap memakai struktur database production apa adanya.

## Isi repo

| Folder | Isi |
|---|---|
| `apps/api/` | REST API: NestJS 12 + Prisma 7 (`@prisma/adapter-mariadb`), port **4000**. Panduan lengkap: [apps/api/README.md](apps/api/README.md) |
| `apps/web/` | Web: Next.js 16 + Tailwind + shadcn/ui + TanStack Table, port **3001** |
| `packages/shared/` | Kode bersama (ESM): menu, hak akses default, `MASTER_ENTITIES`, type client/invoice/reminder, aturan uang invoice |
| `apps/invoice-printer/` | Aplikasi desktop Python/Tkinter untuk mencetak invoice + lampiran ke PDF (sengaja sederhana dan berdiri sendiri) |
| `apps/invoice-web/` | Versi web FastAPI dari invoice-printer, untuk server kantor |
| `tools/` | `db.py` (akses **hanya-baca** ke database production) dan `migrate/clone_production.py` (salin production ke lokal/staging) |
| `scripts/` | Skrip deploy Windows Server/IIS (`scripts/deploy/`) dan startup lokal (`scripts/local/`) |
| `docs/` | Dokumentasi: tech stack, deploy, mapping invoice, reminder 60/30, handover server |

Tech stack dan konvensi kode: [docs/tech-stack.md](docs/tech-stack.md). Aturan kerja project (wajib dibaca sebelum
mengubah apa pun): [CLAUDE.md](CLAUDE.md).

## Database

- **Struktur = production.** `apps/api/prisma/schema.prisma` memetakan tabel dan kolom GeneXus apa adanya. Struktur
  **tidak boleh diubah**: tidak ada migrasi Prisma.
- **Profil database** dipilih di aplikasi (Developer Menu → Database, khusus role Developer):

  | Profil | Server | Keterangan |
  |---|---|---|
  | `local` | MariaDB XAMPP di laptop, db `sinobisnis` | Salinan production untuk development, boleh ditulis |
  | `staging` | MySQL 8, db `sinobisnis_staging` | Salinan production bersama untuk test, boleh ditulis (bersihkan data test) |
  | `production` | MariaDB 10.4, db `sinobisnis` (perlu VPN) | Data asli. Ditulis **hanya lewat aplikasi, oleh user** |

- Dari luar aplikasi, production **hanya dibaca** lewat `tools/db.py` (satu SELECT per panggilan, sesi READ ONLY).
- Tabel `attachment` dan `invoiceattachment` berisi file (GB). Jangan `SELECT *`; selalu pakai WHERE/LIMIT.
- Kredensial ada di file `.env` (tidak di-commit). Template: `.env.example`, `apps/api/.env.example`,
  `apps/web/.env.example`.

## Menjalankan di lokal

Kebutuhan: Node.js, npm, Python 3 (untuk `tools/`), MariaDB XAMPP (profil `local`) atau VPN (staging/production).

```powershell
npm run install:all
```

```powershell
npm run dev:api
```

```powershell
npm run dev:web
```

Buka http://localhost:3001 (API: http://localhost:4000/api, Swagger: http://localhost:4000/api/docs).

- Setelah mengubah `packages/shared`, jalankan `npm run build:shared`.
- Data lokal: `python tools/migrate/clone_production.py all --replace` (perlu VPN, production hanya dibaca).
- Password user baru memakai bcrypt. Set lewat Security → Users, atau dari `apps/api`:
  `npm run user:password -- <username>`.

## Test dan build

```powershell
npm --prefix apps/api test
```

```powershell
npm run build
```

Hentikan dev server sebelum `npm run build` (build menulis ulang `.next` dan `dist`).

## Deploy

- **Windows Server + IIS** (URL Rewrite + ARR → Next di 127.0.0.1:3001 → API di 127.0.0.1:4000, keduanya service
  NSSM): [docs/deploy-windows.md](docs/deploy-windows.md), skrip di `scripts/deploy/`, serah terima server:
  [docs/handover-server-windows.md](docs/handover-server-windows.md).
- **Docker di Linux** (alternatif): [docs/deploy-docker.md](docs/deploy-docker.md), `docker-compose.yml`,
  `Dockerfile.api`, `Dockerfile.web`.

## Fitur utama

- **Data:** master data, Client (lampiran, arsip, conversation, Client List, export), Invoice (grup/item, pajak,
  lampiran, cetak SML/RTS/JCSS, PDF + lampiran), Update Request, Kontrak.
- **Security / Account:** login JWT, Users, Role, hak akses per menu.
- **Email Reminder:** aturan sama dengan aplikasi lama (tepat hari ke-N per Keperluan, plus susulan hari yang terlewat
  maks. 7 hari), kirim manual ke To/CC, log di `datalog`. Reminder ke-2 (60/30 hari): [docs/reminder-60-30.md](docs/reminder-60-30.md)
  dan [reminder-ke-2-keperluan.md](reminder-ke-2-keperluan.md). `Reminder Enabled` tetap mati selama aplikasi lama
  masih mengirim reminder.
- **Developer Menu:** Database (profil), Email Template, Email Recipient, System Configurator.

## Data pribadi

`output/`, `apps/invoice-printer/hasil/` dan `apps/invoice-web/data/` berisi dokumen pribadi (paspor, daftar client)
dan di-ignore git. Jangan pernah commit file `.env` atau file kredensial.
