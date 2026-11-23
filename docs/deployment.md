# Deployment dan Operasi

## 1. Model deployment

```text
git push → GitHub → Netlify
                      ├── publish public/ (tanpa build)
                      └── bundle netlify/functions/ (esbuild bawaan Netlify)
```

- Tidak ada build command; Netlify men-deploy isi `public/` apa adanya.
- Dependency function (`googleapis`) di-bundle otomatis dari `package.json`.
- `netlify.toml` menetapkan `publish` dan `functions`.
- Redirect `/api/*` → `/.netlify/functions/api/:splat` tersedia sebagai alias.

## 2. Environment variable produksi

Set di **Netlify → Site configuration → Environment variables**:

| Variabel | Wajib | Catatan |
|---|---|---|
| `GOOGLE_SHEET_ID` | Ya | Spreadsheet planner |
| `GOOGLE_SOCIAL_SHEET_ID` | Ya | Spreadsheet analytics |
| `GOOGLE_SERVICE_ACCOUNT_EMAIL` | Ya | `client_email` |
| `GOOGLE_PRIVATE_KEY` | Ya | Newline sebagai `\n` |
| `API_TOKEN_SECRET` | Ya | String acak panjang |
| `GOOGLE_APPLICATION_CREDENTIALS` | **Jangan** | Hanya untuk lokal |

Setelah mengubah environment variable, **redeploy** atau restart function agar nilai
baru terbaca (function yang sedang berjalan menyimpan env saat cold start).

## 3. Prosedur rilis

1. Pastikan branch bersih dan tes lulus:
   ```sh
   npm ci
   npm run check
   npm test
   ```
2. Tinjau perubahan yang menyentuh kontrak data atau auth.
3. Push ke branch fitur, buka pull request, tunggu deploy preview.
4. Uji preview:
   - Login berhasil.
   - Dashboard menampilkan data.
   - Tidak ada error di Console/Network.
5. Merge ke `main`. Netlify men-deploy production otomatis.
6. Verifikasi production (bagian 4).

Jangan commit atau push tanpa persetujuan pemilik repository.

## 4. Verifikasi pascadeploy

| Cek | Cara | Harapan |
|---|---|---|
| Function hidup | `POST /api` dengan action `authenticate` | `200` + token |
| Kredensial | Buka aplikasi | Data planner termuat |
| Analytics | Buka Dashboard | KPI dan chart terisi |
| Izin analytics | Lihat warning | Tidak ada pesan 403 |
| Cache | Lihat response header | `Cache-Control: no-store` |
| Aset | Buka DevTools → Network | `echarts.min.js`, CSS, dan ikon `200` |
| Keamanan | Buka View Source | Tidak ada key, token, atau ID rahasia |

## 5. Rollback

Netlify menyimpan riwayat deploy.

1. Buka **Deploys**.
2. Pilih deploy terakhir yang diketahui baik.
3. Klik **Publish deploy**.

Rollback tidak mengubah spreadsheet. Jika masalah berasal dari data, perbaiki di sheet
atau ETL, bukan dengan rollback kode.

## 6. Operasi harian

| Waktu (WIB) | Proses | Pemilik |
|---|---|---|
| ±01:00 | Koleksi data platform ke sheet mentah | Apps Script |
| Setelah impor TikTok | Snapshot audience | Apps Script |
| 03:00–04:00 | ETL ke `master` dan `audience_snapshot` | Apps Script |
| Kapan saja | Pengguna membuka dashboard | Website (read-only) |

Aturan:

- Website **tidak** memicu koleksi atau ETL.
- Tombol **Muat ulang** hanya membaca ulang spreadsheet.
- Jangan menambahkan trigger per jam.
- Kesegaran data berbeda per platform; tampilkan apa adanya.

## 7. Monitoring

- **Netlify → Functions → api → Logs** untuk error runtime.
- Cari pesan `Kredensial Google`, `Akses ditolak`, `Header`, atau `duplikat`.
- Log tidak boleh memuat token, private key, atau isi spreadsheet.
- Untuk masalah data, bandingkan `last_updated` per platform dengan
  `sourceUpdatedAtByPlatform` pada respons API.

## 8. Biaya dan kuota

- Netlify Functions memiliki kuota invokasi dan durasi.
- Google Sheets API memiliki kuota baca per menit.
- Setiap muat Dashboard melakukan dua pembacaan (master + audience) dan setiap operasi
  planner melakukan beberapa pembacaan.
- Hindari polling otomatis; muat ulang hanya atas aksi pengguna.

## 9. Catatan produksi yang diketahui

| Isu | Dampak | Tindakan |
|---|---|---|
| `public/assets/img/logo.png` ada di working tree tetapi belum di-commit | Deploy dari `main` masih memakai path favicon lama dan file logo belum ikut | Commit file logo bersama perubahan `index.html` |
| Folder `assets/` di root tidak ikut deploy | Perubahan di sana tidak terlihat di production | Salin aset ke `public/assets/` |
| `Kode.js` adalah referensi Apps Script | Tidak dijalankan | Jangan impor ke runtime |
| `example/` berisi workbook contoh | Tidak dipakai runtime | Jangan gunakan untuk produksi |
| Tidak ada rate limit | Endpoint dapat dipanggil berulang | Pantau log; pertimbangkan pembatasan |

## 10. Checklist sebelum mengumumkan rilis

- [ ] `npm run check` dan `npm test` lulus.
- [ ] Environment variable lengkap dan benar.
- [ ] Spreadsheet analytics dibagikan sebagai Viewer.
- [ ] Kode akses bukan `admin123`.
- [ ] Deploy preview diuji di desktop dan mobile.
- [ ] Tidak ada secret di repository atau `public/`.
- [ ] Dokumentasi diperbarui bila perilaku berubah.
