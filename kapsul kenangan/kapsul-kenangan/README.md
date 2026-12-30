# Arsip Kenangan Kita — Digital Time Capsule

Paket lengkap halaman web **Digital Time Capsule** bergaya **Luxury Dark Gold** yang siap langsung dijalankan atau di-upload ke hosting (Netlify / Vercel / GitHub Pages).

## Isi Paket
- `index.html` — Halaman utama (otomatis terbuka saat di-hosting atau lewat Live Server)
- `kapsul-kenangan.html` — Salinan file halaman yang sama
- `foto/foto-berdua.jpg` — Foto utama (Hero Card)
- `foto/momen-1.jpg` — Galeri 1 (*Empat Versi Manismu* — otomatis putar lagu *Typeku*)
- `foto/momen-2.jpg` — Galeri 2 (*Kita di Satu Bingkai*)
- `foto/momen-3.jpg` — Galeri 3 (*Senyum Paling Hangat* — otomatis putar lagu *Typeku*)
- `README.md` — Panduan ini

## Cara Menjalankan
1. **Ekstrak** seluruh isi `kapsul-kenangan.zip` ke satu folder (jangan pisahkan file HTML dari folder `foto/`).
2. Buka folder tersebut di **VS Code**, lalu klik kanan `index.html` -> **Open with Live Server** (disarankan agar pemutar YouTube berjalan lancar).
3. Pastikan perangkat terhubung ke internet agar lagu YouTube dapat diputar.

## Lagu yang Terpasang
- **Lagu Utama:** *2001x — Adrian Khalif* (`uf721kddxuM`)
- **Lagu Spesial:** *Typeku — Fani Rahmansyah* (`zdFehPTR2hs`) — otomatis aktif saat bingkai **Foto Kita Berdua** diklik atau saat **foto sendiri** di galeri dibuka.

## Cara Mengedit Sendiri
Buka `index.html` di editor teks/VS Code, lalu tekan `Ctrl + F` dan cari kata **EDIT DI SINI** untuk mengganti:
- Judul tab & judul halaman
- Teks layar pembuka (*Welcome Overlay*)
- Pesan utama (*typewriter effect*)
- Caption foto berdua & 3 foto galeri
- Isi surat kejutan di tombol **Buka Pesan Terakhir**
- ID video YouTube (MAIN_YOUTUBE_ID dan SPECIAL_YOUTUBE_ID)

## Cara Online-kan Gratis
Kamu bisa langsung drag-and-drop folder hasil ekstrak ke **Netlify Drop** (https://app.netlify.com/drop) atau upload ke repository **GitHub Pages** — karena `index.html` sudah tersedia, link website akan langsung aktif!
