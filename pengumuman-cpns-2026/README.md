# Pengumuman CPNS 2026 — 24 Instansi Pusat

Folder ini berisi PDF pengumuman resmi CPNS 2026 yang diunduh langsung dari situs
masing-masing instansi. Satu subfolder per instansi, ditambah indeks di root.

Snapshot arsip PDF: **4 Desember 2026, 17.05 WIB**. Status API dicek ulang
**7 Desember 2026**.

| Item | Nilai |
|---|---:|
| Instansi | 24 |
| Instansi yang PDF-nya sudah ada | 18 |
| Total file PDF | 30 |
| Total ukuran | 56,9 MB |

## Mulai dari sini

- **`00-index.html`** — buka dengan double-click. Ada pencarian, filter status, dan
  tautan ke setiap PDF.
- **`00-index.csv`** — tabel yang sama untuk Excel. Satu baris per dokumen.
- **`00-index.json`** — metadata lengkap: URL sumber, ukuran, jumlah halaman,
  SHA-256, dan catatan per instansi.

## Struktur folder

```text
pengumuman-cpns-2026/
├── 00-index.html
├── 00-index.csv
├── 00-index.json
├── 01-Kemdiktisaintek/
│   ├── PENGUMUMAN_SELEKSI_PENERIMAAN_CPNS_KEMDIKTISAINTEK_TA_2026-_FINAL.pdf
│   └── sumber.json
├── 02-Kemendikdasmen/
│   ├── 01-pengumuman-cpns-2026.pdf
│   └── sumber.json
├── ...
├── 24-Polri/
│   └── sumber.json
└── _belum-terbit/
    ├── 06-Kementerian-Koperasi.txt
    ├── 07-Kementerian-Pemuda-dan-Olahraga.txt
    ├── 10-Kemenimipas.txt
    ├── 12-Kemendukbangga.txt
    ├── 22-BIN.txt
    └── 24-Polri.txt
```

Nama file di setiap folder memakai nomor urut:

- `01-pengumuman-cpns-2026.pdf` — dokumen pengumuman utama.
- `02-...pdf`, `03-...pdf` — lampiran, jadwal, atau formulir.
- `sumber.json` — URL asli, waktu unduh, ukuran, halaman, dan hash.

## Status per instansi

| # | Instansi | Status | File |
|---:|---|---|---:|
| 1 | Kemdiktisaintek | lengkap | 1 |
| 2 | Kemendikdasmen | lengkap | 1 |
| 3 | Kemenkes | lengkap | 4 |
| 4 | Kemenag | lengkap | 3 |
| 5 | Kementerian Kehutanan | lengkap | 2 |
| 6 | Kementerian Koperasi | link-only | 0 |
| 7 | Kementerian Pemuda dan Olahraga | belum terbit | 0 |
| 8 | KKP | lengkap | 1 |
| 9 | Kementerian Hukum | lengkap | 1 |
| 10 | Kemenimipas | link-only | 0 |
| 11 | Kementerian HAM | lengkap | 1 |
| 12 | Kemendukbangga/BKKBN | link-only | 0 |
| 13 | Kementerian Luar Negeri | lengkap | 1 |
| 14 | Kementerian Keuangan | lengkap | 1 |
| 15 | Kementerian Pertanian | lengkap | 1 |
| 16 | BPKP | lengkap | 4 |
| 17 | BGN | lengkap | 1 |
| 18 | Mahkamah Agung | lengkap | 1 |
| 19 | Kejaksaan | lengkap | 1 |
| 20 | BPS | lengkap | 3 |
| 21 | BPK | lengkap | 2 |
| 22 | BIN | link-only | 0 |
| 23 | BSSN | lengkap | 1 |
| 24 | Polri | link-only | 0 |

### Arti status

- **lengkap** — semua dokumen yang terdeteksi berhasil diunduh dan lolos validasi PDF.
- **sebagian** — sebagian dokumen gagal diunduh; lihat `sumber.json`.
- **link-only** — pengumuman ada di situs resmi, tetapi tidak bisa diunduh otomatis
  (WAF, host tidak terjangkau, atau hanya lewat Instagram). URL sumber tetap dicatat.
- **belum-terbit** — instansi belum mempublikasikan pengumuman formasi.
- **gagal** — tidak ada dokumen yang berhasil diunduh.

## Kemdiktisaintek

PDF final Kemdiktisaintek sudah masuk arsip dan sudah diparse menjadi dataset
terpisah:

- 429 halaman, 6.772 baris formasi, 10.456 kebutuhan.
- Lampiran I: 250 baris, 434 kebutuhan (guru dan tenaga kesehatan/pelaksana).
- Lampiran II: 6.522 baris, 10.022 kebutuhan (dosen dan non-dosen).
- Sejak 7 Desember 2026 formasi ini **sudah masuk API BKN/SSCASN**: 7.254
  baris, 10.456 kebutuhan, 6.772 formasi natural.
- Dashboard utama memakai API BKN. PDF ini menjadi arsip verifikasi, bukan
  sumber angka tambahan. Total API dan PDF sama; ada reklasifikasi 5 kebutuhan
  dari LULUSAN TERBAIK ke UMUM.
- Data 2026 ada di `data/formasi_2026_grup.csv` dan `data/cpns2026.db`.
- Rilis pelamar per instansi 1 Desember 2026 belum mencakup Kemdiktisaintek.
  Pelamar per formasi juga belum dirilis BKN.

## Catatan instansi yang belum ada PDF

| Instansi | Kondisi | Tindakan |
|---|---|---|
| Kemenkop | Situs `pengumuman-cpns2026.kop.go.id` dilindungi WAF dan menolak akses otomatis (403). | Buka manual di browser. |
| Kemenpora | Belum ada pengumuman CPNS 2026 di halaman pengumuman resmi per 7 Desember 2026; pengumuman terbaru 28 November 2026 tentang seleksi jabatan pimpinan tinggi. | Cek berkala. |
| Kemenimipas | Halaman "Informasi CPNS" mengembalikan 404 saat snapshot. | Cek SSCASN; formasi sudah tayang di sana. |
| Kemendukbangga | PDF disimpan di Nextcloud `kkbdrive.bkkbn.go.id`; host tidak bisa dihubungi dari jaringan ini. | Unduh manual lewat tautan di `sumber.json`. |
| BIN | Pengumuman lewat Instagram resmi, tidak ada PDF di situs. | Buka Instagram `@officialbin_ri`. |
| Polri | `penerimaan.polri.go.id` timeout dari jaringan ini. | Buka manual. |

## Cara refresh

Jalankan dari folder induk proyek:

```bash
# unduh dokumen baru / yang belum ada
.venv/bin/python harvest_pengumuman.py

# paksa unduh ulang semua
.venv/bin/python harvest_pengumuman.py --force

# hanya bangun ulang index dari file yang sudah ada
.venv/bin/python harvest_pengumuman.py --index
```

Script akan:

1. Mengunduh PDF dengan retry dan User-Agent browser.
2. Memvalidasi header `%PDF-`.
3. Mencatat ukuran, jumlah halaman (`pdfinfo`), dan SHA-256.
4. Menulis ulang `00-index.csv`, `00-index.json`, dan `00-index.html`.

Kalau ada URL baru, tambahkan di daftar `AGENCIES` pada `harvest_pengumuman.py`,
lalu jalankan ulang.

## Verifikasi

- 30 file PDF, semuanya lolos cek header `%PDF-` dan bisa dibuka `pdfinfo`.
- Tidak ada file duplikat (SHA-256 unik).
- Halaman pertama sampel diperiksa visual: Kemenag, Kemlu, Kemenkes, Kemenhut,
  BGN, MA, BSSN, dan Kemdiktisaintek benar berisi pengumuman CPNS 2026.
- Total kebutuhan formasi di SSCASN per 7 Desember 2026: 142.954 dari 23
  instansi (28.683 baris formasi), sudah termasuk Kemdiktisaintek. PDF Kemdik
  tetap diarsipkan untuk verifikasi; tidak ditambahkan lagi ke total.

## Disclaimer

Folder ini bukan situs resmi BKN. PDF disimpan apa adanya dari sumber resmi.
Selalu cek ulang pengumuman dan jadwal di `https://sscasn.bkn.go.id/` sebelum
mendaftar. Nama file dilokalkan untuk memudahkan pencarian, bukan mengubah isi.
