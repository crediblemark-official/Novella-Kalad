# Novella-Kalad (Kalkulator Admin)

Aplikasi lintas platform (**Tauri v2 Desktop** & **Capacitor Android**) untuk **Penerbit Novella** dalam mengelola kalkulator biaya cetak, catatan transaksi, spesifikasi naskah, revisi, merchandise, pembayaran DP/pelunasan, bukti transfer, insight keuangan, serta ekspor CSV.

## Fitur Utama

- **Kalkulator Cetak & Penawaran WhatsApp**: Perhitungan biaya cetak otomatis (ukuran buku, jenis kertas, BW/warna, jenis cover, jumlah halaman, jumlah eksemplar) beserta template pesan WhatsApp dan riwayat penawaran tersimpan.
- **Manajemen Pesanan & Transaksi**: Pencatatan judul, penulis, pembawa naskah, tanggal masuk/pelunasan, DP, pelunasan, dan sisa tagihan.
- **Detail Pesanan Bertab**: Pengelolaan spesifikasi naskah (`Spek`), permintaan tambahan (`Request`), riwayat revisi (`Revisi`), item tambahan (`Merchandise`), dan multi-foto bukti transfer (`Payment`).
- **Insight & Ekspor CSV**: Ringkasan piutang, rasio penagihan, statistik pembawa naskah/ukuran buku, serta ekspor laporan tagihan ke `.csv`.
- **Mode Penyimpanan Fleksibel**: Mendukung PostgreSQL (`DATABASE_URL`), TuskPG Data API (`VITE_TUSK_DATA_URL`), atau fallback otomatis ke penyimpanan lokal (`./data/novella-db.json` dan `./uploads/`).

## Teknologi

- **Frontend**: React 19, TypeScript, Vite, Tailwind CSS v4, Lucide Icons
- **Backend API**: Bun + Hono + Drizzle ORM (PostgreSQL / Local JSON) + S3-Compatible Object Storage
- **Desktop**: Tauri v2 (`.exe`, `.msi`)
- **Mobile**: Capacitor Android (`.apk`)

## Pengembangan Lokal

1. Salin file contoh environment dan sesuaikan bila perlu:

   ```bash
   cp .env.example .env
   ```

2. Pasang dependensi dan jalankan frontend + API secara bersamaan:

   ```bash
   bun install
   bun run dev:all
   ```

3. (Opsional) Seed database PostgreSQL jika menggunakan `DATABASE_URL`:

   ```bash
   bun run db:seed
   ```

## Perintah Penting

- `bun run dev` — menjalankan frontend Vite (`http://localhost:5173`)
- `bun run api` — menjalankan server API Hono (`http://localhost:8787`)
- `bun run dev:all` — menjalankan frontend dan API sekaligus
- `bun run typecheck` — pengecekan tipe TypeScript (`tsc --noEmit`)
- `bun run lint` — pemeriksaan lint (`oxlint`)
- `bun test` — menjalankan unit test (`server/__tests__/`)
- `bun run build` — build frontend produksi (`dist/`)
- `bun run tauri build` — build installer desktop Windows (`.exe` / `.msi`)

## Rilis & Jenis Ekstensi Aplikasi

Setiap push tag berawalan `v*` (misalnya `v0.3.0`) menjalankan workflow [release.yml](.github/workflows/release.yml) yang memverifikasi kualitas kode, membangun installer lintas platform, menggabungkan semua file menjadi satu arsip `.zip`, dan memublikasikan GitHub Release beserta changelog otomatis dari commit terbaru:

- `.exe` — Installer Windows Desktop (NSIS Setup)
- `.msi` — Installer Windows Desktop (Microsoft Installer)
- `.apk` — Paket Aplikasi Android
- `.zip` — Arsip bundel gabungan yang menyatukan seluruh file rilis (`.exe`, `.msi`, dan `.apk`)

Untuk merilis versi baru:

```bash
git tag v0.3.0
git push origin v0.3.0
```
