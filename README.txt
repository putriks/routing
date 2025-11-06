
# Routing Challenge – Skor & Timer (Topologi Bu Putri)

Game HTML interaktif untuk materi Routing Statis 2 Router (MikroTik). 
Fitur: timer, skor otomatis, input nama/kelas, dan download nilai (CSV).

## Struktur Berkas
- `index.html`  → game utama
- `topologi.png` → gambar topologi

## Cara Main (Offline)
1. Buka `index.html` di Chrome/Edge.
2. Isi `Nama`, klik **Mulai**.
3. Seret kartu routing ke **Router R1** dan **Router R2**, klik **Periksa Routing**.
4. Jawab **Bonus Konsep** (opsional), lalu klik **Selesai & Hitung Nilai**.
5. Klik **Download CSV** untuk unduh nilai.

> Tip: Ganti durasi lewat URL param, mis. `index.html?t=420` (7 menit).

---

## Hosting Gratis (Online)

### Opsi A — GitHub Pages
1. Buat repository baru di GitHub (misal: `routing-challenge`).
2. Upload dua berkas: `index.html` dan `topologi.png` ke repo tersebut.
3. Buka **Settings → Pages**.
4. **Source:** pilih `Deploy from a branch` → `branch: main` → `/ (root)` → **Save**.
5. Tunggu 1–2 menit, akan muncul URL GitHub Pages, mis. `https://username.github.io/routing-challenge/`.
6. Bagikan URL ke siswa. Bisa tambahkan `?t=300` untuk set timer.

### Opsi B — Netlify (drag-and-drop)
1. Buka `https://app.netlify.com/drop`.
2. **Drag & drop** folder ini (`routing_challenge_online_bundle/`) ke halaman tersebut.
3. Netlify akan memberi URL publik (mis. `https://routing-challenge-abc123.netlify.app`).
4. Selesai! Bagikan URL ke siswa.

### Opsi C — Vercel
1. Buat repo berisi `index.html` & `topologi.png`.
2. Buka **Vercel** → **Add New Project** → pilih repo → **Deploy**.
3. Dapatkan URL publik dari Vercel.

---

## Catatan Penilaian
- Routing benar: **+60 poin**
- Bonus konsep benar: **+40 poin**
- Total maksimal: **100 poin**
- Nilai diekspor sebagai **CSV**: `nama, kelas, skor, waktu_detik, percobaan_routing, jawaban_mcq, timestamp`

## Kustomisasi Cepat
- Ubah distractor routing di bagian HTML (kelas `.chip` bertipe `wrongA` s.d. `wrongD`).
- Ganti durasi default di skrip: `initTime = 300`.

Selamat menggunakan, semoga pembelajaran makin seru! 🎉
