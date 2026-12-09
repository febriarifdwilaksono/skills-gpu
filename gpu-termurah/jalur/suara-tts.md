# Jalur: `suara-tts`

Membuat suara narasi (TTS) di GPU sewaan. Dipakai: YT-Motion "suara RunPod".

## Ciri pekerjaan

- Penentu utama: VRAM cukup untuk model. Hampir semua GPU cocok.
- **Waktu pasang (unduh model) lebih besar dari waktu kerja.** Kumpulkan banyak klip per pod, jangan satu pod per klip.
- Jangan pakai saringan CPU jalur `blender-cycles`.

## Saringan khusus jalur ini

| Cek | Tolak bila |
|---|---|
| VRAM | kurang dari kebutuhan model |
| Pasang + muat model | melewati batas waktu |

Saringan umum ada di `SKILL.md` bagian 3.

## Ketentuan akhir (YT-Motion, 9 Des 2026, sore)

Ketentuan ini menggantikan patokan di bawahnya.

- **Batas keras:** biaya di bawah Rp20 per 1 menit suara (kurs 18.400), dihitung per video dari panjang narasinya.
- **Otomatis:** tidak ada mesin yang memenuhi berarti aplikasi menunggu dan mencoba lagi tiap 15 menit. Setelah 24 jam, pemilik dikabari lewat peringatan dashboard.
- **Saringan wajib:**
  - Vast.ai saja, on-demand (tanpa sewa tawar), mesin terverifikasi, keandalan ≥99%.
  - Unduh ≥800 Mb/s dan unggah ≥800 Mb/s, tarif unduhan ≤$0,1/TB.
  - VRAM ≥12 GB (12 GB dihitung kerja +30%), GPU Ampere ke atas, CPU ≥6 inti, di luar CN.
- **Batch:** 500 video per batch, umur mesin minimal 8 jam.
- **Transfer:** semua alat, bahan, dan hasil wajib lewat Google Drive (folder `suara/` per batch); tidak ada scp langsung PC ke mesin.
  - Tiap video yang selesai langsung diunggah ke Drive, jadi hasil tidak hilang kalau mesin rusak.
  - Berkas di Drive dihapus setelah diambil.
- **Riset 9 Des sore** (filter di atas tanpa syarat unggah, batch 500, per menit suara):

  | GPU | Harga | Per menit | Lolos unggah 800? |
  |---|---|---|---|
  | RTX 3090, Taiwan | $0,220/jam | Rp16,2 | tidak (unggah 139 Mb/s) |
  | RTX 5060 Ti, Taiwan | $0,116/jam | Rp18,0 | tidak |
  | RTX 3090, Irlandia | $0,252/jam | Rp18,1 | ya |

## Patokan wajib (YT-Motion, 9 Des 2026)

Keputusan pemilik: render suara wajib memakai spesifikasi ini dan tidak boleh lebih mahal. GPU lain boleh dipakai hanya kalau perkiraan biaya per suaranya lebih rendah dari patokan.

- **Patokan:** RTX 3090 24 GB (804 GB/s), $0,191/jam, tarif unduhan $0/TB, internet 821 Mb/s, 6 inti, keandalan 99,8% (Vast.ai, on-demand).
- **Perkiraan:** ±Rp20 per suara pada batch 100. Hitungannya sudah termasuk sewa selama pasang dan kerja, unduhan model 14 GB, dan upload hasil. Kurs 18.400.
- **Saringan wajib Vast:** keandalan ≥99%, internet ≥500 Mb/s, unduhan ≤$0,1/TB, VRAM ≥16 GB, CPU ≥6 inti, GPU Ampere ke atas, mesin terverifikasi, tanpa sewa tawar.
  - Tarif unduhan $0,1/TB itu batas pemilik. Di katalog 9 Des, 37 mesin lolos batas ini, dan kebanyakan unduhannya gratis.
  - Mesin murah per jam bertarif unduhan $39-53/TB jadi ±Rp400 per suara.
- **Peringkat 9 Des** (per suara, batch 100):

  | # | GPU | Harga | Per suara |
  |---|---|---|---|
  | 1 | RTX 3090 | $0,191/jam | Rp20 |
  | 2 | RTX 5060 Ti | $0,109/jam | Rp22 |
  | 3 | RTX 3090 | $0,218/jam | Rp23 |
  | 4 | RTX 3090 | $0,220/jam | Rp23 |
  | 5 | RTX 5060 Ti | $0,116/jam | Rp24 |
- **Sumber daya:** pembacaan VoxCPM2 dibatasi lebar pita memori GPU. CPU hanya sibuk saat pasang, dan RAM ±8-12 GB hanya saat model dimuat.
  - Karena itu RTX 3090 (936 GB/s) mengalahkan RTX 5060 Ti (448 GB/s) walau harga per jamnya hampir 2 kali lipat.
  - Pemakaian nyata GPU, CPU, dan RAM sekarang dicatat tiap batch di `kinerja.json` (field `pakai`).
- **Kualitas tidak diturunkan untuk HPP:**
  - tetap 3 seed per kalimat, langkah dan cfg sama;
  - penghematan datang dari konkurensi penuh sesuai VRAM (16 GB: 32 kalimat, 24 GB: 64, 40 GB: 96) dan image dengan torch bawaan.

## Data riset

### YT-Motion, 4-5 Des 2026

| GPU | Awan | Pasang | Kerja | Biaya |
|---|---|---|---|---|
| RTX 5080 | Community | - | 30 klip dalam 33 menit total | $0,139 (±$0,0046/klip) |
| RTX A5000 | Community | 8,6 menit | 3,1 menit untuk 11 klip | $0,031 (±$0,0028/klip) |

- Batas pemilik: <= $0,5/jam, <= Rp60 per menit audio.
- Kunci API tanpa `billing:read`, jadi biaya dihitung dari lama pod x harga.
- Pod bisa tertinggal kalau proses agen dibunuh (pernah 55 menit, ±$0,52). Selalu cek `GET /pods` setelah selesai.

### Vast.ai (YT-Motion, 6 Des 2026)

Rumus umum dan filter lengkap: [../vastai.md](../vastai.md). Angka jalur ini:

- Pasang tanpa unduhan ±5 menit. Unduhan ±14 GB per batch (model ±5 GB, paket torch ±8 GB): waktu unduh = 14 x 8000 / internet Mb/s / 60 menit, biaya = 14 x tarif $/GB host.
- Kerja per video = menit narasi x 7,5 / min(TF, 90). Dasar: RTX A5000 0,24 menit kerja per menit narasi (27,8 TF, batch nyata 5 Des), RTX 4090 0,1 (82,6 TF, uji).
- Menit narasi per video nyata ±1,2 (13 menit untuk 11 klip). Isi batch perkiraan 30; saat batch jalan dipakai isi dan menit narasi batch nyata.
- Filter: VRAM >= 16 GB, Ampere ke atas (`compute_cap >= 800`), CPU >= 6 inti, CUDA >= 12,8, keandalan >= 0,98, harga <= $0,6/jam, internet >= 300 Mb/s, tarif unduhan <= $0,05/GB, tersedia >= 3 jam, tolak CN.
- Karena kerja per klip kecil (±0,2-0,4 menit), **tarif unduhan dan internet host paling menentukan.** Katalog 6 Des: RTX 4060 Ti $0,144/jam (tarif $0,0039/GB) = $0,0033/klip; RTX 4080S $0,257/jam (tarif $0,001/GB, 812 Mb/s) = $0,0022/klip.

### Penjaga suara (YT-Motion, 8 Des 2026)

GPU termurah tidak ada artinya kalau suara narator berubah. Klip yang suaranya lain harus dibuat ulang, dan itu menambah HPP.

- **Kunci versi model dan mesin.**
  - VoxCPM2 diunduh dengan revisi tetap: `resolve/<sha>/` dan `snapshot_download(revision=...)`. Sha yang dipakai `7936080b41163874f38610f46f438e2c0757f9fd` (9 Nov 2026).
  - `nano-vllm-voxcpm==2.0.5`, `voxcpm==2.0.3`, torch 2.8.0.
  - Tanpa kunci (`resolve/main`), pembaruan model dari pembuatnya diam-diam mengganti suara semua video berikutnya.
- **Pembanding suara tidak boleh nilai tengah video itu sendiri.** Kalau seluruh video bergeser, nilai tengahnya ikut bergeser. Pakai sidik tetap per profil: rekaman contoh, ditambah video yang sudah lolos.
- **Nada (f0) dan zero-crossing tidak cukup.** Dua pria bernada mirip lolos. Rata-rata MFCC juga terlalu kasar: jarak kalimat ke contohnya sendiri 0,02-0,17, padahal jarak antar suara berbeda bisa hanya 0,03.
- **Pengenal pembicara ECAPA-TDNN (SpeechBrain `spkrec-ecapa-voxceleb`) tajam dan jalan di CPU PC (±0,3-0,4 detik per klip), jadi tanpa biaya GPU.** Kalibrasi kosinus dari 18 suara contoh dan rekaman VoxCPM2 nyata:
  - Kalimat vs contoh profilnya sendiri: 0,58-0,87. Contohnya hanya 3-5 detik.
  - Kalimat vs nilai tengah videonya, kalau satu suara: 0,918-0,961.
  - Video yang tercampur dua profil: 0,70-0,83 vs nilai tengah, dan antar kalimat paling rendah 0,22. Kasus nyata ini ketahuan.
  - Antar profil berbeda: median 0,29. Profil "kembar" (pembicara sama, gaya beda) sampai 0,92.
  - Ambang dipakai: kalimat vs profil >= 0,55, kalimat vs tengah video >= 0,85, tengah video vs profil >= 0,70, tengah video vs riwayat >= 0,80. Kalimat < 1,5 detik tidak dinilai sendiri.
- **Urutan hemat.**
  1. Sidik pilihan seed pertama.
  2. Calon seed lain hanya untuk kalimat yang bermasalah.
  3. Gagal: buat ulang dengan seed baru, maksimal 2 kali, di batch berikutnya.
  4. Lalu tahan video dengan peringatan. Jangan tayang dengan suara beda.
- Model ECAPA juga dikunci revisinya (`0f99f2d0ebe89ac095bcc5903c4dd8f72b367286`) supaya penjaganya sendiri tidak berubah.
