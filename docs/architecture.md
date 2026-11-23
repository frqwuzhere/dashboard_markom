# Arsitektur

## 1. Tujuan sistem

Dashboard Markom menggabungkan dua kebutuhan dalam satu aplikasi:

1. **Perencanaan konten** — kalender, daftar konten, campaign, ide, resource, dan akun
   sosial. Data ditulis ke spreadsheet planner.
2. **Pelaporan media sosial** — KPI, tren, perbandingan platform, konten teratas, dan
   audience. Data dibaca dari spreadsheet analytics yang dikelola proses ETL terpisah.

Keduanya berbagi shell UI (navigasi, tema, autentikasi) tetapi memiliki sumber data dan
siklus hidup yang berbeda.

## 2. Diagram komponen

```mermaid
flowchart LR
    subgraph Client["Browser"]
        HTML["public/index.html"]
        JS["public/js/*.js"]
        CSS["public/css/*.css"]
        ECharts["public/vendor/echarts.min.js"]
    end

    subgraph Netlify["Netlify"]
        Static["Static hosting<br/>publish = public/"]
        Fn["netlify/functions/api.mjs"]
        Lib1["lib/google-sheets-client.mjs"]
        Lib2["lib/social-metrics.mjs"]
    end

    subgraph Google["Google Cloud"]
        SheetsAPI["Google Sheets API v4"]
        Planner[("Spreadsheet planner<br/>read/write")]
        Analytics[("Spreadsheet analytics<br/>read-only")]
    end

    subgraph External["Proses di luar aplikasi"]
        SocialAPIs["Instagram / Facebook / YouTube API"]
        TikTok["Import TikTok (semi-otomatis)"]
        ETL["Apps Script ETL<br/>01:00–04:00 WIB"]
    end

    Client -->|"GET aset statis"| Static
    JS -->|"POST /api + Bearer token"| Fn
    Fn --> Lib1
    Fn --> Lib2
    Lib1 --> SheetsAPI
    Lib2 --> SheetsAPI
    SheetsAPI --> Planner
    SheetsAPI --> Analytics
    SocialAPIs --> ETL
    TikTok --> Analytics
    ETL --> Analytics
```

## 3. Tanggung jawab komponen

| Komponen | Tanggung jawab | Tidak boleh |
|---|---|---|
| `public/index.html` | Kerangka DOM, urutan pemuatan script, shell navigasi | Menyimpan logika bisnis |
| `public/js/app.js` | Konstanta, state global `S`, helper, `api()`, routing `render()`, tema | Memanggil spreadsheet langsung |
| `public/js/app-*.js` | Render per fitur dan interaksi UI | Menduplikasi helper bersama |
| `public/js/social-dashboard.js` | Seluruh UI dashboard sosial dan lifecycle ECharts | Menulis ke sheet analytics |
| `netlify/functions/api.mjs` | Autentikasi, validasi request, dispatch action, CRUD planner | Membaca sheet analytics langsung |
| `lib/google-sheets-client.mjs` | Resolusi kredensial service account dan pembuatan Sheets client | Menentukan scope bisnis |
| `lib/social-metrics.mjs` | Normalisasi, validasi, agregasi metrik, pembacaan read-only | Menulis atau membuat sheet |
| `public/vendor/*` | Distribusi pihak ketiga yang di-pin | Diubah manual |

## 4. Siklus request

```mermaid
sequenceDiagram
    participant U as User
    participant B as Browser
    participant F as api.mjs
    participant G as Sheets API

    U->>B: Buka aplikasi
    B->>F: POST {action:"authenticate", args:[kode]}
    F->>G: Baca Settings.AccessHash
    G-->>F: hash
    F-->>B: {data:{token}} (HMAC, 30 hari)
    B->>B: Simpan token di localStorage/sessionStorage

    B->>F: POST {action:"getAllData"} + Bearer
    F->>F: validToken(token, hash)
    F->>G: ensureSheets + baca 6 sheet
    G-->>F: rows
    F-->>B: {data:{accounts,contents,...}}

    B->>F: POST {action:"getSocialDashboardData", args:[filter]}
    F->>F: validToken
    F->>G: batch read master + audience_snapshot (read-only)
    F->>F: normalisasi + agregasi
    F-->>B: {data:{kpis,trends,...}}
```

Poin penting:

- **Satu endpoint, banyak action.** Tidak ada route REST terpisah; semua lewat
  `/.netlify/functions/api` dengan `{ action, args }`.
- **Autentikasi diperiksa sebelum dispatch.** Hanya `authenticate` yang boleh tanpa
  token.
- **Function bersifat stateless.** Setiap request membuat ulang Sheets client. Tidak ada
  cache di server; cache hanya ada di browser (`localStorage`).
- **Token tidak dapat dicabut per perangkat.** Mengganti kode akses mengubah `hash`,
  sehingga seluruh token lama otomatis tidak valid (lihat [security.md](security.md)).

## 5. Alur data analytics

Data analytics **tidak** dihasilkan oleh website:

```text
01:00 WIB  API platform → sheet mentah (post, facebook_page, tiktok_fix, youtube)
03:00–04:00 WIB  Apps Script ETL → master (1 baris = 1 publikasi per platform)
Snapshot akun → audience_snapshot
Website → membaca master + audience_snapshot (read-only)
```

Konsekuensi yang harus dijaga saat mengubah kode:

- Website tidak pernah memicu koleksi atau ETL. Tombol **Muat ulang** hanya membaca
  ulang spreadsheet.
- Kesegaran data berbeda per platform; jangan mengasumsikan semua platform terbaru.
- Jangan menghitung pertumbuhan harian views. `views` adalah metrik kumulatif per
  publikasi, sehingga tren dikelompokkan menurut **tanggal publikasi**.
- Jangan mengisi snapshot audience yang hilang dengan interpolasi atau nol.

Detail kontrak kolom ada di [data-model.md](data-model.md).

## 6. Batasan runtime

| Batasan | Dampak pada desain |
|---|---|
| Netlify Function memiliki batas waktu eksekusi | Semua pembacaan harus ringkas; tidak ada loop tulis besar |
| Tidak ada bundler | Script dimuat berurutan dengan `defer`; helper global dipakai inline handler |
| Google Sheets bukan database relasional | Tidak ada join/transaksi; konsistensi dijaga di kode |
| Satu akun akses bersama | Tidak ada audit per pengguna (lihat [security.md](security.md)) |
| ECharts dimuat dari `public/vendor` | Versi di-pin; tidak memakai CDN eksternal |

## 7. Keputusan arsitektur utama

Keputusan beserta alasannya dicatat sebagai ADR:

- [ADR-0001](adr/0001-vanilla-js-netlify-functions.md) — tetap vanilla JS + Netlify
  Functions, tanpa migrasi framework.
- [ADR-0002](adr/0002-google-sheets-as-datastore.md) — Google Sheets sebagai
  penyimpanan utama.
- [ADR-0003](adr/0003-read-only-social-analytics.md) — spreadsheet analytics terpisah
  dan read-only.
- [ADR-0004](adr/0004-shared-access-code-auth.md) — autentikasi satu kode akses
  bersama.

## 8. Non-goals (saat ini)

Hal-hal berikut sengaja **tidak** dikerjakan dan tidak boleh diasumsikan ada:

- Database relasional atau ORM.
- Framework frontend (Vue/React) atau build step.
- Multi-tenant atau autentikasi per pengguna.
- Penulisan metrik sosial dari website.
- Rekonstruksi riwayat audience atau pertumbuhan views harian.
- Atribusi campaign ke donasi/fundraising.
