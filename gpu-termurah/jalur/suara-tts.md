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
