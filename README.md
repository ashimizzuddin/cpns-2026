# Dataset Formasi CPNS 2026 — BKN/SSCASN

Dataset formasi CPNS 2026 dari **API publik BKN/SSCASN**. Snapshot 7 Desember
2026 memuat 23 instansi pusat, termasuk Kementerian Pendidikan Tinggi, Sains,
dan Teknologi (Kemdiktisaintek).

PDF resmi Kemdiktisaintek tetap diarsipkan untuk verifikasi, tetapi tidak
ditambahkan lagi ke total. API BKN adalah satu-satunya sumber angka dashboard.
Dashboard BKN-only lama (`dashboard_bkn.html`) disimpan sebagai arsip snapshot
2 Desember 2026.

Halaman `perbandingan.html` menambahkan konteks 2024. Data 2024 berasal dari
scrape pihak ketiga, bukan API resmi, dan hanya dipakai sebagai pembanding
agregat. Halaman itu tidak mengubah dataset 2026.

## Hasil snapshot

| Sumber | Baris | Kebutuhan | Instansi | Catatan |
|---|---:|---:|---:|---|
| BKN API (SSCASN) | 28.683 | 142.954 | 23 | Snapshot 7 Desember 2026, 22.35 WIB; sudah termasuk Kemdik |
| Kemdik di API | 7.254 | 10.456 | 1 | Termasuk dalam total BKN; 6.772 formasi natural |
| PDF Kemdik (arsip) | 6.772 | 10.456 | 1 | Verifikasi; tidak ditambahkan ke total |
| **Dashboard** | **28.683 kartu** | **142.954** | **23** | Satu kartu per baris formasi API |

Data pelamar:

| Item | Nilai |
|---|---:|
| Pelamar per instansi | 297.061 pelamar, 65.389 submit (22 instansi) |
| Snapshot pelamar | BKN, 1 Desember 2026, 09.49 WIB |
| Pelamar per formasi | Belum dirilis BKN |
| Pelamar Kemdiktisaintek | Belum ada di rilis 1 Desember 2026 |

Rincian jenis formasi 2026 (level alokasi API):

| Jenis formasi | Baris alokasi | Kebutuhan |
|---|---:|---:|
| UMUM | 27.078 | 139.440 |
| LULUSAN TERBAIK | 286 | 580 |
| PUTRA/PUTRI PAPUA | 687 | 1.715 |
| PENYANDANG DISABILITAS | 632 | 1.219 |

Rincian Kemdiktisaintek di API:

| Jenis formasi | Baris | Kebutuhan |
|---|---:|---:|
| UMUM | 6.772 | 9.867 |
| LULUSAN TERBAIK | 171 | 244 |
| PUTRA/PUTRI PAPUA | 100 | 121 |
| PENYANDANG DISABILITAS | 211 | 224 |
| **Total** | **7.254** | **10.456** |

Arsip PDF Kemdiktisaintek:

| Lampiran | Baris | Kebutuhan |
|---|---:|---:|
| Lampiran I (guru, tenaga kesehatan/pelaksana) | 250 | 434 |
| Lampiran II (dosen, non-dosen) | 6.522 | 10.022 |
| **Total** | **6.772** | **10.456** |

Total kebutuhan API dan PDF sama, tetapi ada reklasifikasi 5 kebutuhan dari
LULUSAN TERBAIK (PDF 249 → API 244) ke UMUM (PDF 9.862 → API 9.867). API
dipakai sebagai sumber utama; selisih ini dicatat, bukan ditebak.

## Isi folder

| File | Keterangan |
|---|---|
| `dashboard.html` | Dashboard "Jelajah Formasi" dari API BKN/SSCASN, self-contained |
| `dashboard_bkn.html` | Arsip dashboard BKN-only snapshot 2 Desember 2026 |
| `dashboard_template_2026.html` | Template dashboard 2026; data disuntik saat build |
| `perbandingan.html` | Halaman perbandingan agregat CPNS 2024 vs 2026, self-contained |
| `perbandingan_template.html` | Template halaman perbandingan; data disuntik saat build |
| `dashboard_template.html` | Template dashboard BKN-only lama |
| `build_cpns2026.py` | Parser arsip PDF Kemdik + builder dataset 2026 dari API BKN + agregat 2024 + export CSV/Excel/SQLite/JSON/dashboard |
| `scraper.py` | Scraper BKN + normalisasi + export BKN-only |
| `monitor_pelamar.py` | Monitor pelamar harian; rebuild BKN lalu dataset 2026 |
| `harvest_pengumuman.py` | Pengunduh PDF pengumuman resmi 24 instansi |
| `pengumuman-cpns-2026/` | Arsip PDF pengumuman per instansi + indeks HTML/CSV/JSON |
| `requirements.txt` | Dependency Python |

Data BKN API (tanpa tambahan PDF):

| File | Keterangan |
|---|---|
| `data/formasi.csv` | 28.683 baris, 23 kolom, UTF-8 BOM; termasuk Kemdik |
| `data/persyaratan.csv` | 66.367 baris persyaratan, relasi lewat `formasi_id` |
| `data/formasi.xlsx` | Workbook BKN: sheet `Formasi` dan `Persyaratan` |
| `data/sscasn.db` | SQLite BKN: tabel `formasi`, `persyaratan`, `meta`, FTS5 |
| `data/formasi.json` | Payload dashboard BKN-only |
| `data/pelamar_instansi.csv` | Rekap pelamar per instansi dari rilis BKN |
| `data/pelamar.json` | State monitor: status sumber, rekap instansi, angka per formasi |
| `data/pelamar_status.json` | Ringkasan status pengecekan terakhir |
| `data/pelamar_formasi.csv` | Audit pencocokan angka sumber ke formasi (kalau tersedia) |
| `data/monitor_pelamar.log` | Log hasil automation harian |
| `data/raw/spf_*.json` | Respons API mentah untuk rebuild offline |
| `data/raw/meta.json` | Metadata scrape: event, waktu, jumlah, SHA-256 |

Data 2026:

| File | Keterangan |
|---|---|
| `data/formasi_2026.csv` | 28.683 baris alokasi, 43 kolom; satu baris per formasi/jenis API |
| `data/formasi_2026_grup.csv` | 28.683 baris formasi, 43 kolom; dipakai dashboard |
| `data/formasi_2026.xlsx` | Workbook 2026: `Formasi 2026`, `Grup Formasi`, `Kemdiktisaintek`, `Ringkasan` |
| `data/formasi_2026.json` | Payload dashboard 2026 (string pool + indeks) |
| `data/cpns2026.db` | SQLite 2026: `formasi_grup`, `formasi_alokasi`, `kemdiktisaintek`, `persyaratan`, `meta`, FTS5 |
| `data/kemdiktisaintek.csv` | 6.772 baris hasil parse PDF, termasuk halaman dan nomor baris |
| `data/kemdiktisaintek_alokasi.csv` | 7.254 baris alokasi Kemdik |
| `data/kemdiktisaintek.json` | Payload Kemdik untuk pemeriksaan terpisah |
| `data/perbandingan_2024_2026.json` | Payload agregat halaman perbandingan; tidak memuat 556.507 baris mentah 2024 |

Data pembanding 2024:

| File | Keterangan |
|---|---|
| `data/raw/cpns2024_data_cpns_v2.csv` | Sumber mentah 556.507 baris, pemisah `;`, 154 MB; hanya dipakai untuk agregat |
| `data/perbandingan_2024_2026.json` | Ringkasan 2024 pusat, semua, dan daerah + angka 2026 |

## Sumber data

### BKN

```text
GET https://api-rekrutmen.bkn.go.id/portal/api/event
GET https://api-rekrutmen.bkn.go.id/portal/api/spf/{event_id}
```

Event ID: `01a1f6d0-b9de-7098-8ffc-ea929f5ad285` (Seleksi CASN Nasional 2026).

Catatan API:

- Gateway menolak request tanpa User-Agent browser (`403 Forbidden`). Script
  memakai User-Agent Chrome.
- CORS hanya mengizinkan origin `https://sscasn.bkn.go.id`, jadi pengambilan
  data harus dari script/server, bukan `fetch()` dari halaman lokal.
- Tidak ada pagination atau parameter filter. `?page`, `?limit`, dan `?search`
  diabaikan; server selalu mengembalikan seluruh formasi.
- Payload nasional sekitar 4 MB terkompresi (53 MB setelah di-decompress).

### Kemdiktisaintek

- PDF resmi:
  `pengumuman-cpns-2026/01-Kemdiktisaintek/PENGUMUMAN_SELEKSI_PENERIMAAN_CPNS_KEMDIKTISAINTEK_TA_2026-_FINAL.pdf`
- Halaman sumber: `https://osdm.kemdiktisaintek.go.id/pengadaan`
- PDF 429 halaman, 2,0 MB, SHA-256
  `92f426725848a4d290b526059c483133f48047fea04c65b3aa422af8bb41270a`.
- Sejak 7 Desember 2026 formasi ini sudah muncul di API BKN/SSCASN: 7.254
  baris, 10.456 kebutuhan, 6.772 formasi natural. Dashboard memakai API;
  PDF tetap diarsipkan untuk verifikasi.
- Total API dan PDF sama, tetapi 5 kebutuhan direklasifikasi API dari LULUSAN
  TERBAIK ke UMUM. API tetap menjadi sumber utama.

### Pembanding CPNS 2024 (pihak ketiga)

- Repo: `https://github.com/rakage/Data-CPNS-2024`
- File: `data/raw/cpns2024_data_cpns_v2.csv` (154 MB, 556.507 baris,
  pemisah `;`, SHA-256
  `dc345c0ef94db4acece048867fe9489057a4de7b64dfec71308ca53ed2ed09d7`).
- API CPNS 2024 yang dipakai repo ini sudah tidak aktif (404 per 6 Desember
  2026). Karena itu file CSV dirawat sebagai arsip pembanding.
- Satu formasi muncul berkali-kali untuk program studi berbeda. Build
  melakukan dedup berdasarkan `formasi_id`, lalu menghitung agregat.
- 556.507 baris menjadi 94.476 formasi unik dan 199.090 kebutuhan.
- Kolom `disable` dari sumber tidak dipakai sebagai filter; dataset dihitung
  sebagai total formasi yang tercatat. Arti status ini tidak dijelaskan repo.
- Instansi yang namanya diawali `Pemerintah ` dianggap pemerintah daerah;
  sisanya dianggap instansi pusat.
- 2024 pusat: 20.168 formasi, 74.096 kebutuhan, 67 instansi.
- 2024 semua: 94.476 formasi, 199.090 kebutuhan, 531 instansi.
- 2024 daerah: 74.308 formasi, 124.994 kebutuhan, 464 instansi.
- Repo tidak punya lisensi eksplisit. Data dipakai sebagai pembanding agregat
  dengan atribusi, bukan diklaim sebagai data resmi BKN.
- Gaji 2024 tidak dipakai karena ada nilai janggal (`gaji_min=1`,
  `gaji_max=99.000.000`). Pelamar dan rasio 2024 juga tidak tersedia.

## Cara pakai

```bash
# 1. Siapkan environment
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt

# 2. Scrape BKN (event nasional 2026)
.venv/bin/python scraper.py

# 3. Bangun ulang output BKN dari file raw, tanpa memanggil API
.venv/bin/python scraper.py --offline

# 4. Bangun dataset 2026 + dashboard
.venv/bin/python build_cpns2026.py

# Versi lebih cepat tanpa menulis ulang Excel
.venv/bin/python build_cpns2026.py --skip-xlsx

# 5. Cek statistik pelamar; rebuild BKN lalu dataset 2026 kalau data berubah
.venv/bin/python monitor_pelamar.py
```

Dashboard: buka `dashboard.html` dengan double-click. Tidak perlu server dan
tidak butuh koneksi internet. `build_cpns2026.py` membaca `data/formasi.csv`,
`data/persyaratan.csv`, PDF Kemdik (arsip verifikasi), dan CSV 2024, lalu
menulis semua output 2026 termasuk `perbandingan.html`. Kalau Kemdik sudah ada
di API, PDF tidak digabungkan ke total. Kalau CSV 2024 tidak ada, halaman
perbandingan tetap dibuat dengan angka 2024 bertanda `—`.

## Publikasi website (GitHub Pages)

Website live: <https://ashimizzuddin.github.io/cpns-2026/>

Repo deploy: <https://github.com/ashimizzuddin/cpns-2026>

Repo hanya memuat file publik dari folder `site/`: dashboard, halaman
perbandingan, arsip pengumuman, README, `index.html`, dan `.nojekyll`. Folder
`data/`, `.venv/`, dan output mentah tidak ikut di-push.

Setelah build ulang dashboard:

```bash
./deploy.sh
```

`deploy.sh` menjalankan `sync_site.sh`, commit perubahan di `site/`, lalu push
ke GitHub. GitHub Pages otomatis deploy ulang. Untuk sinkronisasi manual:

```bash
./sync_site.sh
cd site
git add -A
git commit -m "Update website"
git push origin main
```

## Skema data

### BKN-only

`formasi.csv`:

```text
id, event_id, nama_event, instansi, jenis_pengadaan, jenis_formasi, periode,
jabatan_kode, nama_jabatan, group_pendidikan, nama_pendidikan, lokasi_formasi,
is_disabilitas, jumlah, pelamar, rasio, usia_min, usia_max, penghasilan_min,
penghasilan_max, is_butuh_str, jobdesc, jumlah_persyaratan
```

`pelamar` dan `rasio` nullable. `rasio` = `pelamar / jumlah`, disimpan sebagai
angka desimal. Kalau BKN hanya merilis angka level jabatan, nilai yang sama
dipakai untuk semua baris formasi pada jabatan tersebut dan ditandai di state
monitor.

`persyaratan.csv`:

```text
formasi_id, urutan, nama, mandatory, jenis_formasi_id, jenis_formasi_nama,
jabatan_id, lokasi_formasi_id
```

### Gabungan

`formasi_2026_grup.csv` — satu baris per formasi API yang tampil di UI:

```text
id, sumber, sumber_label, sumber_url, sumber_file, sumber_halaman,
sumber_baris, lampiran, event_id, nama_event, instansi, unit_kode, unit_nama,
penempatan_detail, provinsi, jenis_pengadaan, jenis_formasi,
jenis_formasi_asli, jenis_formasi_list, periode, jabatan_kode, nama_jabatan,
group_pendidikan, nama_pendidikan, jenjang, lokasi_formasi, is_disabilitas,
jumlah, pelamar, rasio, usia_min, usia_max, penghasilan_min, penghasilan_max,
is_butuh_str, jobdesc, jumlah_persyaratan, syarat_tambahan, alokasi_umum,
alokasi_lulusan, alokasi_papua, alokasi_disabilitas, catatan_sumber
```

`formasi_2026.csv` — level alokasi; untuk snapshot ini satu baris API = satu baris alokasi:

```text
id, grup_id, sumber, ..., jenis_formasi, ..., jumlah, ..., alokasi_umum,
alokasi_lulusan, alokasi_papua, alokasi_disabilitas
```

`grup_id` menghubungkan baris alokasi ke formasi. Untuk data API, `grup_id`
sama dengan `id` formasi. `jenis_formasi_list` berisi daftar jenis yang dipisah
`|`, misalnya `UMUM|LULUSAN TERBAIK|PENYANDANG DISABILITAS`.

Label jenis dari sumber dinormalisasi:

| Label sumber | Label kanonik |
|---|---|
| `CUM LAUDE` | `LULUSAN TERBAIK` |
| `PU/PI PAPUA` | `PUTRA/PUTRI PAPUA` |
| `DISABILITAS` | `PENYANDANG DISABILITAS` |

Label asli tetap disimpan di `jenis_formasi_asli`.

### SQLite 2026

`data/cpns2026.db`:

- `formasi_grup` — 28.683 baris.
- `formasi_alokasi` — 28.683 baris.
- `kemdiktisaintek` — 6.772 baris hasil parse PDF (arsip verifikasi).
- `persyaratan` — 66.367 baris persyaratan BKN.
- `formasi_fts` — FTS5 untuk pencarian teks.
- `meta` — metadata build.

## Contoh query SQLite

```sql
-- 10 formasi dengan kebutuhan terbanyak
SELECT sumber, instansi, nama_jabatan, unit_nama, jumlah
FROM formasi_grup
ORDER BY jumlah DESC
LIMIT 10;

-- Rekap kebutuhan per jenis alokasi
SELECT jenis_formasi, COUNT(*) AS baris, SUM(jumlah) AS kebutuhan
FROM formasi_alokasi
GROUP BY jenis_formasi
ORDER BY kebutuhan DESC;

-- Formasi Kemdik Lampiran I
SELECT no, jabatan, kualifikasi, total
FROM kemdiktisaintek
WHERE lampiran = 'I'
ORDER BY total DESC, no
LIMIT 10;

-- Cari formasi yang menyebut "perawat" (FTS5)
SELECT f.instansi, f.nama_jabatan, f.unit_nama, f.jumlah
FROM formasi_grup f
JOIN formasi_fts ON formasi_fts.id = f.id
WHERE formasi_fts MATCH 'perawat'
ORDER BY f.jumlah DESC
LIMIT 10;

-- Persyaratan satu formasi BKN
SELECT urutan, nama, mandatory
FROM persyaratan
WHERE formasi_id = '00261547-6a04-4ea1-adc5-eb20c1e42ddc'
ORDER BY urutan;
```

Untuk dataset BKN-only, query yang sama bisa dijalankan di `data/sscasn.db`
dengan nama tabel `formasi` dan `persyaratan`.

## Fitur dashboard

- Tab atas: Jelajah, Perbandingan, Linimasa (segera), Pengumuman.
- Pencarian teks pada jabatan, instansi, unit, lokasi, dan kualifikasi.
- Filter sumber BKN API, instansi, jenis formasi, jenjang, unit/penempatan,
  usia, STR, dan favorit. Filter provinsi dinonaktifkan karena API BKN belum
  menyediakan provinsi terstruktur.
- Filter "Jumlah jurusan": batasi maksimal jumlah jurusan pada kualifikasi
  (misalnya 10) dan/atau wajib ada S-1 Teknik Informatika. Jumlah dihitung dari
  daftar kualifikasi API yang dipisah `|`.
- Kartu formasi dengan alokasi, kebutuhan, usia, gaji, pelamar, dan kualifikasi.
  Data yang tidak tersedia ditampilkan `—` atau "Belum dirinci".
- Drawer detail: ringkasan, alokasi, gaji/usia/pelamar, persyaratan, deskripsi
  tugas, dan sumber data API BKN/SSCASN. Formasi Kemdik memakai tampilan yang
  sama karena sudah masuk API.
- Favorit dan perbandingan maksimal 4 formasi; tersimpan di `localStorage`.
- Panel pelamar per instansi dari snapshot BKN, plus modal 22 instansi.
- URL state: pencarian, filter, halaman, dan formasi yang dibuka bisa dibagikan.
- Mode gelap, layout responsif, dan bottom navigation di mobile.
- Tautan ke arsip pengumuman resmi.

Halaman `perbandingan.html`:

- Default "Pusat saja" agar lebih setara dengan 23 instansi pusat 2026.
- Tombol "Semua data 2024" untuk melihat konteks termasuk pemerintah daerah.
- KPI formasi, kebutuhan, instansi, dan rata-rata kebutuhan per formasi.
- Komposisi jenis formasi, lima instansi dengan kebutuhan terbanyak, daftar
  data yang tidak bisa dibandingkan, glosarium, dan sumber.
- Toggle cakupan tersimpan di URL (`?cakupan=semua`) dan mendukung mode gelap.

Linimasa dan halaman Pengumuman terintegrasi masih ditunda. Arsip pengumuman
tetap bisa dibuka lewat `pengumuman-cpns-2026/00-index.html`.

## Monitor pelamar

BKN belum membuka angka pelamar per formasi. Yang tersedia baru rekap per
instansi. Karena itu dataset punya dua kolom tambahan yang boleh kosong:
`pelamar` dan `rasio` (pelamar dibagi kebutuhan).

`monitor_pelamar.py` mengecek sumber resmi setiap hari:

- API formasi SSCASN, untuk melihat apakah muncul field pelamar/pendaftar.
- Halaman publik `https://sscasn.bkn.go.id/daftar-formasi/` dan bundle JS-nya.
- Situs BKN (`wp-json`) untuk rilis statistik pelamar 2026.
- Shortlink `https://s.id/StatistikPelamar` (Google Sheets).

Kalau angka per formasi belum ada, script tidak mengarang. Kolom `pelamar` dan
`rasio` tetap kosong, dan dashboard menampilkan rekap per instansi dari rilis
BKN. Per 4 Desember 2026 shortlink masih berisi statistik CPNS 2023, jadi tidak
dipakai.

Alur rebuild sekarang:

1. `scraper.py --offline` — bangun ulang output BKN dari raw terakhir.
2. `build_cpns2026.py` — pakai API BKN sebagai sumber tunggal, parse PDF Kemdik
   sebagai arsip verifikasi, baca CSV 2024, lalu tulis output 2026,
   `dashboard.html`, dan `perbandingan.html`.
3. `dashboard_bkn.html` tidak ditimpa lagi; file itu dipertahankan sebagai
   arsip snapshot 2 Desember 2026.

Rebuild penuh memakan waktu sekitar 2 menit karena memparse ulang 429 halaman
PDF. Untuk build cepat tanpa Excel, jalankan `build_cpns2026.py --skip-xlsx`.
Monitor juga memicu rebuild kalau CSV 2024, template perbandingan, atau halaman
perbandingan belum ada/lebih baru dari dashboard.

```bash
# cek sumber, tulis status, rebuild kalau data berubah
.venv/bin/python monitor_pelamar.py

# cek saja tanpa rebuild
.venv/bin/python monitor_pelamar.py --check --verbose

# paksa rebuild dari state terakhir (tanpa jaringan)
.venv/bin/python monitor_pelamar.py --offline --rebuild

# lihat status terakhir
.venv/bin/python monitor_pelamar.py --status

# periksa file statistik manual (xlsx/csv), tanpa mengubah dataset
.venv/bin/python monitor_pelamar.py --parse file.xlsx
```

Jadwal harian memakai cron WIB, misalnya:

```cron
30 7 * * * cd "/path/ke/Opencode CPNS" && flock -n data/.monitor.lock .venv/bin/python monitor_pelamar.py >> data/monitor_pelamar.log 2>&1
```

Di environment ini jadwalnya dipasang lewat automation OpenCode setiap 07.30 WIB
dengan perintah yang sama. Log ada di `data/monitor_pelamar.log`.

## Arsip pengumuman instansi

Folder `pengumuman-cpns-2026/` berisi PDF pengumuman resmi CPNS 2026 dari 24
instansi pusat. Snapshot 4 Desember 2026: 18 instansi sudah punya PDF (30 file,
56,9 MB), 6 instansi dicatat sebagai link-only atau belum terbit.

Kemdiktisaintek sudah masuk arsip dengan PDF final 429 halaman. Instansi yang
masih belum ada PDF: Kemenkop (WAF 403), Kemenpora (belum terbit), Kemenimipas
(404), Kemendukbangga/BKKBN (Nextcloud timeout), BIN (Instagram-only), dan
Polri (timeout).

Mulai dari `pengumuman-cpns-2026/00-index.html` untuk melihat status, ukuran,
jumlah halaman, dan tautan ke setiap dokumen. Rincian status ada di
`pengumuman-cpns-2026/README.md`.

```bash
# unduh dokumen baru atau yang belum ada
.venv/bin/python harvest_pengumuman.py

# bangun ulang indeks saja
.venv/bin/python harvest_pengumuman.py --index
```

## Verifikasi

Pemeriksaan yang sudah dijalankan:

- BKN API: `formasi.csv` 28.683 baris, 23 kolom, 28.683 `id` unik; total
  `jumlah` 142.954; 23 instansi; `persyaratan.csv` 66.367 baris. Kemdik
  7.254 baris / 10.456 kebutuhan.
- PDF Kemdik (arsip): 429 halaman; Lampiran I 250 baris/434 kebutuhan;
  Lampiran II 6.522 baris/10.022 kebutuhan; total 6.772 baris/10.456
  kebutuhan. File 2,0 MB, SHA-256
  `92f426725848a4d290b526059c483133f48047fea04c65b3aa422af8bb41270a`.
- Reklasifikasi API vs PDF: UMUM 9.867 vs 9.862 (+5); LULUSAN TERBAIK 244 vs
  249 (−5); PAPUA 121 vs 121; DISABILITAS 224 vs 224. Total sama.
- Gabungan: 28.683 baris alokasi, 28.683 formasi, 142.954 kebutuhan, 23
  instansi; semua baris bertanda sumber `BKN`, tidak ada baris PDF yang
  ditambahkan.
- SQLite `cpns2026.db`: `formasi_grup` 28.683, `formasi_alokasi` 28.683,
  `kemdiktisaintek` 6.772, `persyaratan` 66.367; total kebutuhan kedua tabel
  142.954; FTS5 berfungsi; kolom `pelamar`/`rasio` nullable.
- Excel 2026: 14 MB, sheet `Formasi 2026`, `Grup Formasi`,
  `Kemdiktisaintek`, dan `Ringkasan`.
- Dashboard QA Chrome headless lulus: KPI 28.683/142.954/23; tidak ada teks
  "Belum di API BKN" atau "PDF Kemdik"; filter Kemdik 7.254 formasi; kartu dan
  drawer Kemdik menampilkan gaji, usia, STR, deskripsi tugas, dan 2 persyaratan
  dari API; pencarian "dosen" 8.360 formasi; favorit, tray perbandingan, sort
  gaji, modal pelamar 22 baris, mode gelap, dan sidebar mobile; tidak ada error
  console. Filter provinsi tersembunyi.
- Filter jurusan (Firefox headless): 1.018 formasi memuat persis S-1 Teknik
  Informatika; 261 formasi memuat S-1 Teknik Informatika dengan maksimal 10
  jurusan; 170 formasi dengan maksimal 5 jurusan.
- Pembanding 2024: 556.507 baris → 94.476 formasi unik → 199.090 kebutuhan;
  pusat 20.168/74.096/67 instansi; daerah 74.308/124.994/464 instansi. Angka
  ini dihitung ulang terpisah dari CSV dan cocok dengan payload.
- Halaman perbandingan QA Chrome headless lulus: KPI 2026 28.683/142.954/23;
  komposisi Umum 27.078 baris/139.440 kebutuhan, Lulusan Terbaik 286/580,
  Disabilitas 632/1.219, Papua 687/1.715; top instansi Kehutanan 70.000,
  Kesehatan 12.612, Imipas 10.629, Kemdik 10.456, BPS 7.285; toggle "Semua
  data 2024" mengubah KPI 2024 menjadi 94.476 dan URL `?cakupan=semua`; kartu
  gaji menyebut gaji 2026 resmi tetapi tidak dibandingkan; tidak ada error
  console.
- Spot-check PDF: baris `3453` Lampiran II bersih
  (`ADMINISTRATOR KESEHATAN AHLI PERTAMA`, `S-1 FARMASI`); 166 baris Lampiran I
  yang kualifikasinya kosong di PDF tetap `null`, tidak diisi tebakan.

## Catatan dan keterbatasan

- Ini snapshot. Kalau BKN atau instansi memperbarui data, jalankan scraper dan
  `build_cpns2026.py` lagi.
- Angka pelamar per instansi berasal dari rilis BKN 1 Desember 2026 09.49 WIB,
  bukan hasil hitung sendiri. Angka per formasi akan terisi setelah BKN
  merilisnya dan monitor berhasil mencocokkannya.
- Kemdiktisaintek sudah masuk API BKN per 7 Desember 2026. Gaji, usia, STR,
  deskripsi tugas, dan persyaratan per formasi tersedia dari API. Pelamar per
  formasi tetap belum dirilis BKN.
- PDF Kemdik tetap diarsipkan untuk verifikasi. Total kebutuhan sama dengan
  API, tetapi ada reklasifikasi 5 kebutuhan dari LULUSAN TERBAIK ke UMUM.
- Filter provinsi dinonaktifkan. `lokasi_formasi` BKN berupa hierarki pipe
  (`Instansi | Unit | Sub-unit`), bukan provinsi terstruktur.
- 166 baris Lampiran I Kemdik di arsip PDF tidak mencantumkan kualifikasi dan
  jenjang. Ini hanya memengaruhi arsip, bukan data dashboard yang memakai API.
- Persyaratan per formasi sekarang tersedia untuk semua instansi, termasuk
  Kemdik: 66.367 baris.
- Jadwal seleksi per instansi belum tersedia terstruktur; tab Linimasa belum
  diaktifkan.
- Perbandingan 2024 memakai data pihak ketiga dan hanya tersedia sebagai
  agregat. Angka total mentah 2024 tidak sebanding dengan 2026 karena 2024
  mencakup pemerintah daerah; gunakan mode "Pusat saja" untuk pembanding yang
  lebih setara.
- Gaji, pelamar, dan rasio pelamar tidak dibandingkan. Gaji 2024 punya nilai
  janggal, sedangkan angka pelamar 2024 tidak tersedia. Data 2026 menampilkan
  gaji resmi BKN untuk semua formasi, termasuk Kemdik, tetapi tidak
  dibandingkan dengan 2024.
- Nama dan jumlah instansi bisa berbeda karena reorganisasi kementerian antara
  2024 dan 2026, jadi perbandingan per instansi tidak selalu apple-to-apple.
- Halaman ini bukan situs resmi BKN. Selalu cek `https://sscasn.bkn.go.id/`
  dan pengumuman resmi instansi sebelum mendaftar.
