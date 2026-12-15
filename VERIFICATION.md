# Verifikasi snapshot portofolio

Tanggal pencatatan: 2026-12-15 12:11 UTC. Lingkungan: Windows, Node.js v24.18.0, npm 11.16.0.

## Build dan pengujian

| Pemeriksaan | Hasil |
| --- | --- |
| `npm ci --ignore-scripts` | Lulus |
| `npm test` | 50 tes lulus |
| `npm run lint` | Lulus |
| Lint ulang file tes yang diperbarui | Lulus |
| `npm run typecheck` | Lulus |
| `npm run build` | Lulus |

Tes kebijakan environment diperbarui untuk memeriksa perilaku `git check-ignore` pada `.env`, `.env.local`, `.env.production`, `.env.example`, dan environment bersarang. Snapshot portofolio tidak menyertakan template environment. Workflow CI hanya mempunyai izin baca repository dan menjalankan pemeriksaan kualitas serta audit dependensi; workflow tidak melakukan deployment.

Build lokal menghasilkan peringatan deteksi workspace karena mesin pengujian mempunyai lockfile lain di folder induk. Build tetap selesai. Hasil ini bukan uji browser menyeluruh atau bukti deployment produksi.

## Pemeriksaan materi publikasi

Snapshot memakai riwayat Git baru. File `.env` beserta variannya, kredensial lokal, kunci signing, backup perangkat, profil browser, dependensi terpasang, dan hasil build tidak masuk materi publikasi. Konfigurasi Supabase produksi yang ditemukan pada dokumentasi dan contoh SQL diganti dengan `YOUR_PROJECT_REF`.

Pemeriksaan mencakup Gitleaks 8.30.1 dan pencocokan tambahan terhadap pola rahasia serta nilai rahasia dari environment lokal. Temuan tambahan berupa URL kredensial dummy pada tes penolakan URL telah ditinjau sebagai data uji. Pemindaian rahasia tidak menggantikan audit keamanan aplikasi, dependensi, atau backend.
