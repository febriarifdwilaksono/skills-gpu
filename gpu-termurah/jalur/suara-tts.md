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
