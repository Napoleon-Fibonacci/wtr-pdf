# wtr-pdf

Export novel dari [WTR-Lab](https://wtr-lab.com) menjadi **PDF novel A5 aesthetic**, sekaligus fitur **Search** & **Detail Novel**, lengkap dengan resolver glossary otomatis, pembersih token/simbol aneh, warna cover adaptif, dan translate multi-bahasa via Google Translate API.

## Fitur Utama

- **Search & Detail Novel**:
  - Mode `--search` (`-s`): cari novel di WTR-Lab (output JSON rapi berisi `raw_id`, judul asli/EN, author, sinopsis, cover, view, dan jumlah chapter; bisa sekalian diterjemahkan dengan `--to`).
  - Mode `--detail` (`-d`): ambil metadata lengkap + statistik chapter (`total`, `unlocked`, `locked`) + daftar chapter dari kata kunci, URL WTR-Lab, atau `raw_id`.
- **Fetch & Export PDF Otomatis**: cari novel berdasarkan kata kunci, URL WTR-Lab, atau daftar dari file `.txt`, ambil daftar chapter terurut, dan baca isinya lengkap dengan retry otomatis.
- **Pembersih Simbol & Glossary**:
  - Resolve placeholder glossary WTR-Lab (`※n⛬`, `※n〓`) memakai `glossary_data.terms`.
  - Bersihkan token `%{...|...}`, escape `\uXXXX`, HTML entities, zero-width chars, serta konversi `[part:...]` menjadi scene-break ornament dan `[image]` menjadi figure.
  - Fallback font Unicode lengkap (termasuk CJK, Arab/RTL, Thailand, simbol, dan kaomoji).
- **Layout Novel A5 Editorial**:
  - Cover full-bleed A5 dengan warna & aksen adaptif dari gambar cover asli.
  - Backdrop cover di-bake menjadi JPEG sRGB opaque via `<canvas>` agar warna konsisten di semua PDF viewer (Pdfium, PDF.js, Chrome, Adobe, Preview).
  - Halaman pembuka (*About This Edition* + sinopsis + *Table of Contents* bertitik), header judul berjalan, nomor halaman, drop cap, anti-overflow cover, dan hapus gambar rusak otomatis.
- **Translate Multi-Bahasa Google API**:
  - Mendukung endpoint publik `translate.googleapis.com` tanpa API key (default) maupun Google Cloud Translation API v2 (`GOOGLE_TRANSLATE_API_KEY`).
  - Batching hemat request, cache kalimat berulang, retry `429`/`5xx`, fallback pecah-baris agar urutan paragraf tetap presisi, serta dukungan teks RTL (`ar`, `fa`, `he`, `ur`).

## Persyaratan

- **Node.js >= 20**
- Browser **Chrome / Chromium / Microsoft Edge** terpasang di sistem (terdeteksi otomatis di Windows/macOS/Linux), atau set `CHROME_PATH`.

## Instalasi

```bash
npm install
```

## Cara Pakai

### 1. Search Novel (JSON)

```bash
# Cari 5 novel teratas
node wtr-pdf.mjs --search -l 5 "ninja"

# Cari sambil translate judul & sinopsis ke Bahasa Indonesia
node wtr-pdf.mjs --search --to=id -l 3 "soul land"
```

### 2. Cek Detail Novel & Daftar Chapter (JSON)

```bash
# Dari kata kunci (tampilkan 10 chapter pertama)
node wtr-pdf.mjs --detail -c 10 "ninja"

# Dari URL WTR-Lab langsung (semua chapter + terjemahan Indonesia)
node wtr-pdf.mjs --detail --to=id "https://wtr-lab.com/id/novel/124549/ninja-world-i-survived-until-the-end-of-the-series-thanks-to-my-divine-skills"

# Dari raw_id (daftar chapter langsung)
node wtr-pdf.mjs --detail 124549
```

### 3. Generate PDF (bahasa asli dari WTR-Lab)

```bash
node wtr-pdf.mjs "ninja"

# Bisa juga langsung dari URL WTR-Lab
node wtr-pdf.mjs -c 3 "https://wtr-lab.com/id/novel/124549/ninja-world-i-survived-until-the-end-of-the-series-thanks-to-my-divine-skills"
```

### 4. Dengan Translate ke Bahasa Lain

```bash
# Bahasa Indonesia, 2 chapter
node wtr-pdf.mjs --to=id -c 2 "ninja"

# Bahasa Jepang, 1 chapter
node wtr-pdf.mjs --to=ja -c 1 "soul land"

# Bahasa Korea / Arab / Inggris / dll
node wtr-pdf.mjs --lang=ko -c 3 "one piece"
node wtr-pdf.mjs --to=ar -c 2 "bad women"
```

### 5. Batch dari File Teks

Buat file `keywords.txt` (satu kata kunci / URL per baris), lalu jalankan:

```bash
node wtr-pdf.mjs --to=id -c 5 keywords.txt
```

### 6. Cek Daftar Bahasa Populer & Alias

```bash
node wtr-pdf.mjs --list-langs
```

## Opsi CLI

| Flag | Deskripsi | Contoh |
| --- | --- | --- |
| `--search`, `-s` | Mode search novel (keluaran JSON tanpa render PDF, default `-l 10`) | `--search -l 5 "ninja"` |
| `--detail`, `-d` | Mode detail novel + daftar chapter (kata kunci, URL WTR-Lab, atau `raw_id`) | `--detail -c 20 "ninja"` |
| `--to=<kode>`, `-t <kode>`, `--lang=<kode>` | Bahasa target Google Translate (semua kode ISO/BCP-47 didukung + alias seperti `indo`, `jepang`, `korea`, `arab`) | `--to=id`, `-t ja` |
| `--from=<kode>` | Bahasa sumber (default: `auto`) | `--from=en` |
| `--chapters=<n>`, `-c <n>` | Jumlah chapter untuk PDF / batas daftar chapter di `--detail` | `-c 5` |
| `--limit=<n>`, `-l <n>` | Jumlah novel dari hasil search (default: `1` untuk PDF/detail, `10` untuk `--search`) | `-l 2` |
| `--google-key=<key>` | Opsional: API key Google Cloud Translation v2 | `--google-key=AIza...` |
| `--list-langs` | Tampilkan daftar bahasa populer beserta alias dalam JSON | `node wtr-pdf.mjs --list-langs` |

## Environment Variables

| Variabel | Default | Keterangan |
| --- | --- | --- |
| `WTR_CHAPTERS` | `1` | Jumlah chapter per novel |
| `WTR_LIMIT` | `1` | Jumlah hasil search per kata kunci |
| `WTR_LOCALE` | `id` | Locale URL WTR-Lab (`id` / `en`) |
| `WTR_SERVICE` | `ai` | Layanan baca WTR-Lab |
| `WTR_COOKIE` | `""` | Cookie opsional jika diperlukan |
| `OUT_DIR` | `./output/wtr-pdf` | Folder output file PDF |
| `DELAY_MS` | `1500` | Jeda antar request chapter (ms) |
| `TRANSLATE_TO` / `TARGET_LANG` | `""` | Bahasa target translate default |
| `TRANSLATE_FROM` | `auto` | Bahasa sumber translate |
| `GOOGLE_TRANSLATE_API_KEY` | `""` | API key resmi Google Cloud Translation v2 |
| `TRANSLATE_DELAY_MS` | `250` | Jeda antar request batch translate (ms) |
| `CHROME_PATH` | `""` | Path custom executable Chrome/Chromium/Edge |

**Contoh di PowerShell (Windows):**

```powershell
$env:WTR_CHAPTERS="5"; $env:TRANSLATE_TO="id"; node wtr-pdf.mjs "one piece"
```

## Format Output JSON

Script mencetak ringkasan hasil ke `stdout`:

```json
{
  "status": true,
  "code": 200,
  "input": "--to=id -c 2 ninja",
  "result": [
    {
      "title": "...",
      "author": "...",
      "url": "https://wtr-lab.com/id/novel/...",
      "pdf": "...\\output\\wtr-pdf\\...-ch1-2-id.pdf",
      "translation": {
        "from": "en",
        "to": "id",
        "provider": "google-gtx",
        "translatedSegments": 106,
        "failedSegments": 0
      },
      "theme": {
        "coverBg": "hsl(24, 42%, 18%)",
        "coverAccent": "hsl(24, 45%, 76%)",
        "paperAccent": "hsl(24, 45%, 38%)"
      },
      "checks": {
        "weirdSymbolsRemaining": 0,
        "coverOverflowFixed": false,
        "brokenImagesRemoved": 0
      },
      "chapters": [
        { "chapter": 1, "title": "...", "error": null }
      ]
    }
  ]
}
```

## Lisensi

MIT
