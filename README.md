# Gacha Makan

Gacha Makan membantu mahasiswa yang lapar tapi bingung mau makan apa. Kamu atur
budget dan radius, tekan satu tombol, dan aplikasi memberi **satu** warung.
Daftar dua puluh pilihan cuma memindahkan kebingungan ke layar.

Cakupannya sengaja sempit: **Jatinangor**. Google Maps menang soal cakupan.
Kami mengejar kurasi lokal dalam radius dua kilometer: jam buka yang benar,
harga yang benar, dan warung yang memang didatangi mahasiswa.

---

## Daftar isi

- [Cara pakai](#cara-pakai)
- [Fitur dan halaman](#fitur-dan-halaman)
- [Tech stack](#tech-stack)
- [Menjalankan secara lokal](#menjalankan-secara-lokal)
- [Variabel environment](#variabel-environment)
- [Perintah](#perintah)
- [Struktur proyek](#struktur-proyek)
- [API](#api)
- [Cara spin memilih warung](#cara-spin-memilih-warung)
- [Keputusan desain](#keputusan-desain)
- [Menambah data restoran](#menambah-data-restoran)
- [Metrik](#metrik)
- [Rekomendasi berbasis model](#rekomendasi-berbasis-model)
- [Masalah umum](#masalah-umum)
- [Status dan keterbatasan](#status-dan-keterbatasan)
- [Tim](#tim)
- [Berkontribusi](#berkontribusi)

---

## Cara pakai

1. Buka aplikasinya. Kamu tidak perlu daftar, karena sesi anonim dibuat di
   latar.
2. Izinkan akses lokasi, atau pilih area sendiri.
3. Atur budget dan radius, lalu tekan **SPIN**.
4. Pilih "Jadi ke sini", "Simpan buat nanti", atau spin lagi.

Aplikasi mengingat filter terakhirmu untuk kunjungan berikutnya. Kamu juga
bisa memasangnya ke home screen sebagai PWA.

Aplikasi menawarkan akun saat ada data yang bisa hilang, misalnya riwayat dan
favorit. Kalau kamu mendaftar belakangan, riwayatmu tetap ada: aplikasi
mengaitkan email ke sesi anonim yang sudah berjalan (`updateUser`) dan tidak
membuat user baru.

---

## Fitur dan halaman

| Rute | Isi |
|---|---|
| `/` | Beranda: hero, panduan singkat, statistik restoran, feed laporan kebersihan |
| `/spin` | Spin dengan filter budget, radius, dan lokasi |
| `/blind` | Spin buta dengan preset (Hemat Aman, Comfort, Jelajah, Mepet Banget) |
| `/map` | Peta Leaflet berisi restoran di sekitarmu |
| `/hasil/[id]` | Halaman hasil yang bisa dibagikan, lengkap dengan gambar Open Graph |
| `/riwayat` | Riwayat spin dan favorit |
| `/dompet` | Jatah makan bulanan, sisa saldo, dan berapa kali kamu jadi makan |
| `/login` | Masuk dengan magic link ke email |
| `/account` | Profil akun |
| `/auth/callback` | Tujuan redirect dari magic link Supabase |

Fitur pendukung:

- **Laporan kebersihan** dengan cooldown per IP. Skor berubah lewat fungsi
  `security definer`, sehingga klien tidak pernah menulis langsung ke tabel.
- **Filter jam buka** yang membedakan buka, tutup, dan belum terdata.
- **Pencatatan umpan balik** untuk setiap hasil spin (`spin_events`) dan untuk
  spin yang tidak menemukan kandidat (`spin_misses`).
- **Konteks cuaca** opsional dari Open-Meteo.
- **Mode offline** lewat service worker (`public/sw.js` dan
  `public/offline.html`).

---

## Tech stack

| Bagian | Pilihan |
|---|---|
| Framework | Next.js 16 (App Router), satu aplikasi monolith |
| Bahasa | TypeScript 6, React 19 |
| Database | Supabase Postgres + PostGIS |
| Auth | Supabase: anonymous sign-in dan magic link |
| Styling | Tailwind CSS 4, primitif shadcn |
| Peta | Leaflet + react-leaflet |
| Huruf dan ikon | Plus Jakarta Sans, lucide-react |
| Animasi | Framer Motion, dimuat setelah halaman siap |
| Uji | Vitest + fast-check, **359 tes** di 24 berkas |
| ML dan AI | Contextual bandit TypeScript buatan sendiri; Claude API untuk kurasi kategori |

Proyek ini tidak punya layanan terpisah. Model rekomendasi pun berjalan di
dalam route handler `/api/spin` yang sudah ada.

---

## Menjalankan secara lokal

Kamu butuh **Node 20+** dan satu project Supabase.

### 1. Pasang

```bash
git clone https://github.com/adnankurniawann/gacha-makan.git
cd gacha-makan
npm install
```

> **Clone lama?** Kalau kamu meng-clone sebelum repo ini ganti nama, foldernya
> mungkin bersarang: `prd-kelompok-7/prd-kelompok-7`. Kodenya ada di folder
> yang **dalam**. Salah folder adalah penyebab paling sering `npm run dev`
> gagal dengan `ENOENT: package.json`.
>
> Perbarui alamat remote-nya juga:
>
> ```bash
> git remote set-url origin https://github.com/adnankurniawann/gacha-makan.git
> ```

### 2. Environment

Buat `.env.local` di root proyek:

```env
NEXT_PUBLIC_SUPABASE_URL=https://<project-ref>.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=<anon-public-key>
```

Variabel opsional ada di [Variabel environment](#variabel-environment).

**Jangan taruh `service_role` key di sini atau di mana pun.** Aplikasi ini
tidak memakainya. Key itu melewati seluruh Row Level Security.

### 3. Database

Buka Supabase SQL Editor. Untuk setiap berkas di bawah, buka berkasnya, salin
isinya, lalu Run. Jalankan satu per satu sesuai urutan:

```
supabase/schema.sql
supabase/seed.sql
supabase/migrations/20260804000001_rls_hardening.sql
supabase/migrations/20260804000002_jam_buka_dan_kualitas_data.sql
supabase/migrations/20260804000003_spin_events_dan_favorit.sql
supabase/migrations/20260804000004_propensity_dan_metrik.sql
supabase/migrations/20260804000005_konteks_cuaca.sql
supabase/migrations/20260804000006_kandidat_spin.sql
supabase/migrations/20261026000001_riwayat_bandit.sql
```

Semua berkas idempoten. Kalau ragu sebuah berkas sudah pernah jalan, jalankan
lagi.

Cek hasilnya:

```sql
select
  to_regclass('public.opening_hours') is not null as fase_b,
  to_regclass('public.spin_events')   is not null as fase_d,
  to_regclass('public.spin_misses')   is not null as fase_e,
  exists(select 1 from information_schema.columns
         where table_name = 'spin_events' and column_name = 'candidate_ids') as ml_fase_3;
```

Keempat kolom harus `true`.

### 4. Dashboard Supabase

Dua pengaturan ini **wajib**, dan kode tidak bisa mengaturnya untukmu:

- **Authentication → Providers → Anonymous sign-ins: aktifkan.** Tanpa ini
  sesi tidak punya `user_id`, dan aplikasi tidak bisa mencatat riwayat spin
  maupun favorit. Halaman riwayat yang kosong terus hampir pasti berasal dari
  sini.
- **Database → Extensions → `pg_cron`: aktifkan**, lalu jadwalkan penanda
  spin terabaikan. Langkahnya ada di [LOOP.md](supabase/LOOP.md).

Untuk login email, tambahkan `http://localhost:3000/auth/callback` (dan URL
produksi nanti) ke **Authentication → URL Configuration → Redirect URLs**.

### 5. Buktikan RLS-nya benar

```bash
node scripts/verify-rls.mjs
```

Skrip ini memakai anon key yang sama dengan frontend, lalu mencoba operasi
terlarang satu per satu. Percobaan tulisnya tidak merusak data: DELETE dan
INSERT memakai UUID acak, dan UPDATE menulis ulang nilai yang sama.

Aplikasi yang masih jalan hanya membuktikan jalur yang diizinkan terbuka. Ia
tidak membuktikan jalur terlarang tertutup. Skrip inilah yang mengeceknya.

### 6. Jalankan

```bash
npm run dev
```

Buka `http://localhost:3000`.

---

## Variabel environment

| Variabel | Wajib | Dipakai oleh | Fungsi |
|---|---|---|---|
| `NEXT_PUBLIC_SUPABASE_URL` | Ya | Aplikasi, `verify-rls`, `ml:categorize` | URL project Supabase |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Ya | Aplikasi, `verify-rls`, `ml:categorize` | Anon key publik |
| `ENABLE_WEATHER_CONTEXT` | Tidak | `/api/spin` | `true` untuk mencatat status hujan dari Open-Meteo |
| `BANDIT_ROLLOUT` | Tidak | `/api/spin` | Porsi pengguna yang dilayani bandit, `0` sampai `1`. Default `0` |
| `BANDIT_BUNDLE_PATH` | Tidak | `/api/spin` | Lokasi model. Default `ml/bandit.json` |
| `BANDIT_ALLOW_SYNTHETIC` | Tidak | `/api/spin` | `true` untuk menyajikan model sintetis. Pakai di lokal saja |
| `ANTHROPIC_API_KEY` | Tidak | `ml:categorize` | Kunci Claude API. Bisa diganti `ant auth login` |

Aplikasi web tidak memakai `ANTHROPIC_API_KEY`. Hanya skrip kurasi kategori
yang membacanya.

---

## Perintah

```bash
npm run dev                                     # server pengembangan
npm test                                        # 359 tes
npm run lint                                    # eslint
npm run build                                   # build produksi
npm start                                       # jalankan hasil build

node scripts/verify-rls.mjs                     # uji kebijakan RLS
node scripts/bundle-size.mjs                    # ukuran bundle per halaman
node scripts/ingest-osm.mjs --area=jatinangor   # tarik data dari OpenStreetMap
node scripts/csv-to-seed.mjs data/kurasi-restoran.csv  # kurasi manual → SQL

npm run ml:categorize                           # kurasi kategori dengan Claude → SQL
npm run ml:synthesize                           # log sintetis untuk mencoba alur ML
npm run ml:evaluate -- --input=... --restaurants=...  # evaluasi off-policy
npm run ml:train -- --input=...                 # latih bandit → ml/bandit.json
```

Opsi yang sering dipakai:

| Perintah | Opsi |
|---|---|
| `ingest-osm.mjs` | `--area=jatinangor\|ganesha`, `--limit=50` |
| `ml:categorize` | `--limit=20`, `--dry-run` (tanpa memanggil API), `--min-confidence=tinggi` |
| `ml:synthesize` | `--n=8000` (default 3000 spin) |
| `ml:train` | `--input=`, `--out=`, `--print-sql` (cetak kueri ekspor) |
| `ml:evaluate` | `--input=`, `--restaurants=`, `--print-sql` |

Jalankan `bundle-size.mjs` setelah `npm run build`. Next 16 dengan Turbopack
tidak lagi mencetak tabel "First Load JS", jadi skrip ini membaca tag
`<script>` di HTML hasil prerender, yaitu berkas yang benar-benar diminta
browser.

---

## Struktur proyek

```
src/app/              Halaman dan route handler
  api/                spin, spin/action, report, favorites, restaurants, wallet/deduct
  spin/ blind/        Dua cara mendapatkan hasil
  map/ riwayat/       Peta dan riwayat
  dompet/             Budget makan bulanan
  hasil/[id]/         Hasil yang bisa dibagikan + gambar Open Graph
  login/ account/     Masuk dan profil
  auth/callback/      Redirect magic link
src/components/
  ui/                 Primitif bersama: shadcn + surface.tsx
  home/               Header, navigasi bawah, hero, panduan, feed
  auth/               Panel login, bootstrap sesi anonim
  map/ location/      Peta dan pemilih lokasi
  motion/ pwa/        Pemuat animasi, registrasi service worker
src/lib/
  supabase/           Klien, query, pencatatan peristiwa, sesi
  ml/                 Fitur, bandit, simulator, evaluasi, penyajian, kurasi LLM
  rate-limit.ts       Sliding window per IP
  weather.ts          Konteks cuaca Open-Meteo
src/utils/            Logika murni: seleksi gacha, jarak geografis
supabase/             Skema, migrasi, dan catatan keputusan
scripts/              Ingest, verifikasi, pengukuran, pipeline ML
data/                 Template kurasi manual
ml/                   Model terlatih dan data sintetis
public/               Manifest PWA, service worker, halaman offline
```

Setiap keputusan besar punya catatan di `supabase/`:

| Berkas | Isi |
|---|---|
| [KEAMANAN.md](supabase/KEAMANAN.md) | RLS, celah yang sudah ditutup, dan titik yang masih lemah |
| [DATA.md](supabase/DATA.md) | Sumber data, deduplikasi, jam buka |
| [AUTH.md](supabase/AUTH.md) | Sesi anonim, izin lokasi, PWA, ukuran bundle |
| [LOOP.md](supabase/LOOP.md) | `spin_events`, aturan pencatatan, integritas |
| [METRIK.md](supabase/METRIK.md) | Kueri retensi dan metrik lain |
| [ML.md](supabase/ML.md) | Status roadmap model, hasil simulasi, batasannya |

---

## API

| Endpoint | Fungsi |
|---|---|
| `POST /api/spin` | Memilih satu warung berdasarkan budget, radius, lokasi, dan skor kebersihan. Dibatasi 30 spin per menit per IP |
| `POST /api/spin/action` | Mencatat reaksi atas hasil spin: `accepted`, `saved`, atau `respun` |
| `GET /api/restaurants` | Daftar restoran untuk peta dan statistik |
| `POST /api/report` | Mengirim laporan kebersihan, dengan cooldown per IP |
| `POST /api/favorites`, `DELETE /api/favorites` | Menambah dan menghapus favorit |
| `POST /api/wallet/deduct` | Mengurangi saldo dompet. Butuh pengguna yang sudah login |

---

## Cara spin memilih warung

1. `/api/spin` mengambil kandidat lewat query PostGIS: dalam radius, harga di
   bawah budget, jam buka `is not false`, dan skor kebersihan minimal 50.
2. Tiap kandidat mendapat bobot `max(1, budget - price_tier)`. Warung yang
   lebih murah dari budget lebih sering muncul, dan setiap kandidat tetap
   punya peluang minimal.
3. Fungsi `weightedRandom` di `src/utils/gacha.ts` mengambil satu kandidat.
4. Route mencatat hasilnya ke `spin_events` bersama konteks saat itu: jam,
   hari, lokasi, jarak, cuaca, seluruh ID kandidat, nama kebijakan
   (`weighted_budget_v1`), dan peluang kebijakan memilih warung itu
   (`policy_score`).
5. Kalau tidak ada kandidat, route mencatat ke `spin_misses` dan menyarankan
   radius atau budget yang lebih longgar.

Saat `BANDIT_ROLLOUT` di atas nol dan ada model nyata, sebagian pengguna
mendapat pilihan dari bandit pada langkah 2 dan 3. Lihat
[Rekomendasi berbasis model](#rekomendasi-berbasis-model).

---

## Keputusan desain

**Klien tidak punya hak tulis ke tabel penting.** Anon key ikut terkirim ke
browser di bundle JavaScript, jadi anggap orang asing sudah memegangnya.
Perubahan skor kebersihan lewat fungsi `security definer`.

**Jam buka punya tiga keadaan.** `true` berarti buka, `false` berarti tutup,
dan `null` berarti belum terdata. Kalau kami menganggap "belum tahu" sebagai
tutup, katalog kosong. Kalau kami menganggapnya buka, orang datang ke warung
yang sudah tutup. Query memakai `is not false` dan UI memberi label pada yang
belum terdata.

**Ingest OSM menghasilkan SQL untuk direview.** Deduplikasi berbasis kemiripan
nama bisa salah. Menggabungkan dua warung berbeda jadi satu baris jauh lebih
sulit dibereskan daripada membaca daftarnya sebelum menjalankan SQL.

**Setiap hasil spin tercatat bersama konteks yang dibekukan saat itu.** Data
ini menjadi bahan latih model rekomendasi. Konteks yang tidak tercatat saat
penayangan tidak bisa ditambahkan belakangan.

**Nilai yang tidak diketahui tetap `null`.** Harga yang belum dikurasi, cuaca
yang belum terbaca, dan jam buka yang gagal diurai tidak pernah ditebak.
Tebakan menanam fitur palsu ke data latih, dan kesalahannya baru terlihat
setelah model dipakai orang.

---

## Menambah data restoran

Ada dua jalur.

### Otomatis dari OpenStreetMap

```bash
node scripts/ingest-osm.mjs --area=jatinangor
```

Skrip menulis `supabase/generated/jatinangor.sql` dan
`supabase/generated/jatinangor.review.md`. **Baca berkas review lebih dulu.**
Di sana tercatat baris mana yang dianggap duplikat dan alasannya. Setelah itu
tempel SQL-nya ke SQL Editor.

### Manual dari Google Maps

1. Isi `data/kurasi-restoran.csv`.
2. Jalankan `node scripts/csv-to-seed.mjs data/kurasi-restoran.csv`.
3. Review SQL-nya, lalu tempel ke SQL Editor.

Validasinya menangkap **latitude dan longitude yang tertukar**. Kesalahan ini
paling sering terjadi saat menyalin dari peta, dan sulit disadari: titiknya
jatuh di Samudra Hindia dan tidak pernah masuk radius siapa pun.

> **Lisensi:** dari Google Maps kamu boleh menyalin **fakta**: nama,
> koordinat, alamat, jam buka. **Jangan salin teks ulasan atau foto.**
> Menyimpannya permanen melanggar ToS Google Maps Platform.

Baris hasil ingest masuk **tanpa harga**, dan baris tanpa harga tidak muncul
di hasil spin. Kami memilih ini karena harga tebakan akan merusak filter yang
paling sering dipakai. Ingest 300 tempat menambah 300 baris ke antrean kurasi,
bukan 300 kandidat spin.

---

## Metrik

Proyek ini belum punya panel admin. Supabase Studio cukup untuk sekarang.
Kueri lengkap ada di [METRIK.md](supabase/METRIK.md).

Angka yang paling menentukan saat ini, retensi hari pertama:

```sql
select cohort_date, users, returned_d1,
       round(100.0 * returned_d1 / nullif(users, 0), 1) as d1_pct
from retention_by_cohort
order by cohort_date desc
limit 14;
```

Kalau D1 di bawah 20%, tahan penambahan fitur dan cari tahu kenapa orang tidak
kembali.

---

## Rekomendasi berbasis model

Model rekomendasinya contextual bandit dengan Thompson Sampling di atas
regresi linear Bayesian. Pipeline-nya lengkap dan teruji: fitur, simulator,
pelatihan, evaluasi off-policy, dan penyajian di `/api/spin` di belakang flag
`BANDIT_ROLLOUT`. **Flag itu mati, dan kami belum melatih model dari data
nyata.**

```
kurasi kategori (Claude) → katalog lebih kaya → spin_events
  → ml:evaluate (IPS/SNIPS, train/test menurut waktu)
  → ml:train → ml/bandit.json → /api/spin (BANDIT_ROLLOUT)
```

### Alur kerja

1. **Kurasi kategori.** Sebagian besar katalog berkategori "Restaurant" polos,
   sehingga 12 dari 26 dimensi fitur kosong. `npm run ml:categorize` meminta
   Claude menebak kategori dari nama warung, lalu menulis
   `supabase/generated/kategori-llm.sql` dan `kategori-llm.review.md`. Saran
   dengan keyakinan rendah masuk ke review saja dan tidak ikut ke SQL.
2. **Kumpulkan data.** Tunggu sekitar 500 spin nyata di `spin_events`.
3. **Ekspor.** Jalankan `npm run ml:train -- --print-sql`, tempel kueri yang
   tercetak ke SQL Editor, lalu unduh hasilnya sebagai `spins.csv`. Ekspor
   tabel restoran sebagai `restaurants.csv`.
4. **Evaluasi.** `npm run ml:evaluate -- --input=spins.csv --restaurants=restaurants.csv`.
   Skrip melatih pada 70% log pertama dan menilai sisanya dengan IPS/SNIPS.
   Bandingkan interval SNIPS bandit dengan accept rate kebijakan sekarang.
   Kalau intervalnya masih menyentuh angka itu, kamu belum bisa membedakan
   hasilnya dari kebetulan.
5. **Latih.** `npm run ml:train -- --input=spins.csv` menulis `ml/bandit.json`.
6. **Nyalakan bertahap.** Set `BANDIT_ROLLOUT=0.1`, pantau, lalu naikkan.

Mau mencoba alurnya sebelum ada data nyata? Jalankan `npm run ml:synthesize`.
Skrip menulis `ml/data/synthetic-spins.json` dan
`ml/data/synthetic-restaurants.json` dengan bentuk yang sama seperti ekspor
Supabase. Model dari data ini otomatis bertanda sintetis, dan `/api/spin`
menolak menyajikannya kecuali `BANDIT_ALLOW_SYNTHETIC=true`.

### Hasil simulasi

1.500 ronde dengan benih tetap. Jalankan `npm test` untuk mencetak ulang.

| Kebijakan | Accept | Regret | Coverage |
|---|---|---|---|
| *oracle (batas atas)* | *72,1%* | *0* | n/a |
| LinUCB | 65,7% | **70,6** | 57% |
| Thompson Sampling | 65,0% | 89,6 | **77%** |
| ε-greedy | 64,7% | 111,3 | 100% |
| Jarak terdekat | 55,9% | 266,1 | 37% |
| Uniform random | 44,9% | 428,5 | 100% |

Thompson menurunkan cumulative regret 79% dibanding acak seragam. Kami memilih
Thompson meski LinUCB punya regret lebih rendah, karena coverage-nya lebih
luas: lebih banyak warung yang sempat ditampilkan.

Simulasi ini memakai pengguna sintetis yang linear dan stasioner. Manusia
berubah selera dan tidak linear, jadi angka di atas belum membuktikan model
bekerja pada pengguna sungguhan. Bukti itu datang dari langkah evaluasi pada
data nyata.

### Kenapa ada `policy_score`

Aplikasi ini tidak memilih secara acak seragam. Bobotnya bergantung pada
selisih budget, jadi dengan budget Rp20.000 warung Rp5.000 punya peluang 75%
dan warung Rp15.000 punya 25%. Replay evaluation biasa akan mewarisi bias
harga itu. Karena itu setiap baris log menyimpan `policy_score`, dan evaluasi
membagi tiap reward dengan angka itu (inverse propensity scoring).
Penjelasan lengkapnya ada di [ML.md](supabase/ML.md).

---

## Masalah umum

| Gejala | Penyebab | Solusi |
|---|---|---|
| `ENOENT: package.json` saat `npm run dev` | Kamu berada di folder luar clone lama | `cd` ke folder `prd-kelompok-7` yang di dalam |
| Halaman riwayat kosong terus | Anonymous sign-ins belum aktif | Aktifkan di Authentication → Providers |
| Spin selalu "tidak ada hasil" | Restoran belum punya harga, atau migrasi belum lengkap | Jalankan query cek di langkah Database, isi harga lewat kurasi |
| Magic link gagal dengan `auth_callback_failed` | Redirect URL belum terdaftar | Tambahkan `/auth/callback` ke Redirect URLs |
| `verify-rls.mjs` melaporkan operasi lolos | Migrasi `rls_hardening` belum jalan | Jalankan ulang migrasi secara berurutan |
| Bandit tidak pernah dipakai | `BANDIT_ROLLOUT` kosong, model tidak ada, atau model sintetis | Cek log server; latih model dari data nyata |
| `429 Too Many Requests` dari `/api/spin` | Lebih dari 30 spin per menit dari satu IP | Tunggu satu menit |

---

## Status dan keterbatasan

Fitur yang sudah jalan: pencarian radius dengan filter jam buka, laporan
kebersihan dengan cooldown, sesi anonim, login magic link, dompet bulanan,
PWA, pencatatan umpan balik, kartu hasil yang bisa dibagikan, peta, riwayat,
dan favorit.

Keterbatasan yang perlu kamu tahu:

- **Cakupan data masih tipis.** Kurasi manual belum selesai, dan baris tanpa
  harga tidak muncul di hasil spin.
- **Sebagian besar tempat belum punya jam buka.** UI tetap menampilkannya
  dengan label "belum terdata".
- **Rate limit tersimpan di memori proses.** Di serverless, setiap instance
  menghitung sendiri. Batas ini menahan skrip iseng, tapi tidak menahan
  penyerang yang serius.
- **Cooldown laporan per IP bisa diakali** dengan memalsukan
  `x-forwarded-for`. Pertahanan utamanya ada di database: klien tidak punya
  hak UPDATE.
- **Kami baru mengukur performa lewat ukuran bundle.** Lighthouse di perangkat
  sungguhan belum dijalankan.
- **Belum ada backup otomatis**, karena Supabase free tier tidak
  menyediakannya. Ambil dump manual sebelum data spin mulai berharga.
- **Aplikasi belum di-deploy.**

---

## Tim

Kelompok 7 PRD:

| Nama | NIM |
|---|---|
| Rafi Pradipta Andira Sulistyo | 13525051 |
| Kairenzo Vemil | 13525063 |
| M. Adnan Kurniawan | 13525071 |
| Sulthan Dhiyazka | 13525124 |
| Muhammad Reffah | 13525146 |

---

## Berkontribusi

Kerjakan di branch terpisah, lalu buka PR ke `main`. Format commit:
`tipe: deskripsi`, dengan tipe `feat`, `fix`, `perf`, `style`, atau `docs`.

Sebelum membuka PR, pastikan semua ini lolos:

```bash
npm test && npx tsc --noEmit && npm run lint && npm run build
```

Hal yang mudah rusak tanpa kamu sadari:

- **Pakai `m.*`, jangan `motion.*`.** `MotionProvider` memuat mesin animasi
  belakangan, dan `motion.*` menariknya kembali ke bundle awal.
- **`SessionBootstrap` harus mengimpor klien Supabase secara dinamis.** Impor
  statis di root layout menambah sekitar 60 kB ke setiap halaman.
- **Jangan ubah urutan `FEATURE_NAMES`** tanpa melatih ulang model. Loader
  menolak artefak yang susunan fiturnya tidak cocok.
- **Ganti `SPIN_POLICY`** setiap kali aturan pemilihan berubah, supaya baris
  dari perilaku lama dan baru tetap bisa dipisahkan.
- **Jangan commit `.env.local`.**
