# Conqueror Studio Website

Website studio kreatif dengan halaman editorial, presentasi karya, informasi layanan, FAQ, dan jalur kontak. Repository ini menyimpan snapshot kode untuk portofolio pekerjaan.

## Teknologi

Next.js, React, TypeScript, CSS, ESLint, dan Node.js test runner. Versi dependensi mengikuti `package-lock.json`.

## Menjalankan

Gunakan Node.js 22.12+ atau 24.

```sh
npm ci
npm run dev
```

Untuk build produksi:

```sh
npm run build
npm start
```

## Pemeriksaan

```sh
npm test
npm run lint
npm run typecheck
npm run build
```

Hasil pemeriksaan snapshot dicatat di [VERIFICATION.md](VERIFICATION.md).

## Konfigurasi lokal

Repository ini tidak menyertakan file `.env`. Preview lokal dapat dijalankan tanpa konfigurasi produksi. Untuk konfigurasi situs dan pengiriman kontak, buat `.env.local` sendiri bila diperlukan:

| Variabel | Kegunaan |
| --- | --- |
| `NEXT_PUBLIC_SITE_URL` | URL HTTPS untuk deployment milik Anda |
| `CONTACT_TO_EMAIL` | Penerima pesan kontak |
| `RESEND_API_KEY` | Kunci pengiriman email pada sisi server |

Gunakan kredensial milik Anda dan simpan melalui pengaturan environment hosting. Jangan memasukkan kunci ke kode frontend.

## Struktur

- `src/app/`: halaman dan route aplikasi.
- `src/components/`: komponen antarmuka.
- `src/lib/`: konfigurasi dan logika pendukung.
- `public/`: aset tampilan.
- `tests/`: pemeriksaan perilaku dan kontrak rilis.
- `docs/prd.md` dan `docs/pds.md`: kebutuhan produk dan spesifikasi desain.

## Cakupan portofolio

Snapshot ini menyertakan kode dan aset aplikasi, dengan riwayat Git baru. Konfigurasi hosting, kredensial, cache, dan dokumen operasional privat tidak disertakan. Proyek konsep tetap ditandai sebagai konsep. Hak atas aset pihak ketiga tetap mengikuti pemilik dan ketentuan asalnya; repository ini tidak memberikan lisensi ulang atas aset tersebut.
