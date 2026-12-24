# Workspace Rules: Persiapan SKD CPNS 2026

Ikuti [DESIGN.md](./DESIGN.md) sebagai spesifikasi desain visual, taksonomi CAT BKN, dan konvensi UX lintas seluruh portal (`index.html`, `skd-lengkap.html`, `hots-2026.html`, `twk-100.html`, `tiu-100.html`, `tiu-numerik-50.html`, `tkp-100.html`).

## 1. Kontrak Rendering HTML & Pembahasan (Wajib)
- **Inline HTML Aman pada Teks Soal (`skd-lengkap.html` & `hots-2026.html`):** Jangan pernah mengisi `qText` atau `.rev-q` dengan `.textContent` jika data soal mengandung `<i>`, `<b>`, `<code>`, `<sup>`, `<sub>`, atau entitas `&lt;`/`&gt;`. Gunakan `safeInlineHtml(str)` (atau `formatMathPromptHtml(q.q)` untuk soal TIU non-figural).
- **Tata Letak Matematis Offline-Safe (`tiu-numerik-50.html`, `tiu-100.html`, `skd-lengkap.html`, `hots-2026.html`):** Pecahan bertumpuk (`.m-frac`), akar berpalang (`.m-sqrt`), pangkat (`.m-sup`), dan kotak rumus (`.math-block`) dirender melalui `formatMathSegment()` / `formatPromptHtml()` / `formatMathPromptHtml()` tanpa CDN eksternal (mematuhi `connect-src 'none'`) dan menjaga satuan (`km/jam`, `/kg`), kata ber-garis miring, nomor regulasi, tanggal, serta SVG figural tetap aman.
- **Format Pembahasan Ringkas Seragam (Semua 6 Portal):** `formatExpHtml()` (4 portal mandiri) dan `formatExp()` (`skd-lengkap.html`, `hots-2026.html`) menampilkan **Cara Penyelesaian** (`[Analisis Soal]`) dan **Trik Cepat** (`q.trick` / `[Jebakan & Trik CAT]`) di tampilan awal, serta melipat `[Konsep/Dasar]` dan `[Bedah Opsi Lain]` / `[Pemeringkatan Skor 5 → 1]` di dalam `<details class="exp-more">` sambil tetap mempertahankan struktur data 4 bagian lengkap.
- **Format 4 Bagian Pembahasan:**
  - **TWK/TIU:** `<b>Jawaban: X</b><br><b>[Konsep/Dasar]</b> ...<br><b>[Analisis Soal]</b> ...<br><b>[Bedah Opsi Lain]</b>...<br><b>[Jebakan & Trik CAT]</b> ...`
  - **TKP:** `<b>Poin 5: X</b><br><b>[Konsep/Dasar]</b> ...<br><b>[Analisis Soal]</b> ...<br><b>[Pemeringkatan Skor 5 → 1]</b>...<br><b>[Jebakan & Trik CAT]</b> ...`
- **Anti-Bocor Acak Opsi:** Jangan menulis referensi huruf statis (`Opsi A–E`, `pilihan B`, `A=5`) di dalam badan pembahasan soal non-figural karena opsi diacak saat *runtime*.

## 2. Integritas Bank Soal (2.110 Soal Unik — KepmenPANRB No. 674 Tahun 2026)
- **Kuota Tryout Penuh (`skd-lengkap.html` 8 modul & `hots-2026.html` 5 modul):** Wajib tepat **110 soal/modul** (`TWK: 30`, `TIU: 35`, `TKP: 45`). Bank subtes mandiri: `twk-100.html` (**175**, 35/kisi), `tiu-100.html` (**265**, +15 di semua 11 subkisi), `tkp-100.html` (**190**, +15 di semua 6 aspek), `tiu-numerik-50.html` (**50**). Sinkronkan angka dengan `PORTAL_CATALOG` di `index.html`.
- **Skema TKP vs TWK/TIU:** Soal `TKP` wajib memiliki array `scores` (permutasi `[1,2,3,4,5]`) dan **dilarang memiliki kunci `"ans"`**.
- **Rasio Panjang Opsi:** Untuk soal non-figural, panjang karakter jawaban terbaik tidak boleh melebihi **1,45×** rata-rata 4 pengecoh lainnya.
- **Standar TIU Modern (2026):** Verbal mencakup **Penalaran Induktif** (pengganti analogi kata murni) & Analogi Kalimat; Numerik mencakup **Perbandingan 2–3 Data (P, Q, R)** & **Kecukupan Data** (5 opsi baku tetap A–E melalui `isFixedKecukupanOptions(q)` — tidak pernah diacak di `createOptionOrder` maupun `getOptionOrder`, termasuk saat memulihkan sesi lama); Figural mencakup **Penalaran Matriks 3×3** (pengganti ketidaksamaan gambar) serta mempertahankan `opts = ["Gambar A".."Gambar E"]` pada tryout `skd-lengkap`/`hots-2026` agar kompatibel dengan `isFixedImageOptions(q)`.
- **Nol Duplikasi:** Pastikan 0 duplikat eksak maupun *near-duplicate* lintas ke-6 portal (`2.110` soal).

## 3. State Lokal, Rute Belajar, & Backup Progres
- Jangan menambahkan layanan *cloud* eksternal (Firebase/Supabase) atau mengubah skema key `skd2026_*` tanpa persetujuan eksplisit pengguna.
- Pertahankan daftar `BACKUP_KEYS` / `ALLOWED_BACKUP_SET` pada fitur Ekspor/Impor JSON & Kode Backup (`SKD2026:...`) di `index.html`, serta parameter deep-link `?view=materi&cat=...` dan `?resume=1&mod=...` di `skd-lengkap.html`.

## 4. Verifikasi Wajib Sebelum Selesai
- **Cek Sintaks JS:** Ekstrak semua tag `<script>` HTML lalu jalankan `export PATH="/opt/homebrew/bin:$PATH" && node --check <file.js>`.
- **Uji Runtime & Audit:** Jalankan pengujian Node `vm` untuk fungsi render/roadmap/backup dan audit 2.110 soal setelah edit terakhir sebelum melaporkan lulus.
- **Catatan Lingkungan Python:** Lingkungan sistem menjalankan Python `< 3.12` — jangan menaruh karakter backslash (`\`) di dalam ekspresi `{...}` f-string.
- **Memori Proyek Obsidian:** Gunakan skill `obsidian-memory` (`/Users/bidang4/ObsidianVault/10-Projects/persiapan_skd_2026/`) untuk memuat konteks awal dan mencatat ADR/log sesi di akhir pekerjaan besar.
