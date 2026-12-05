# Jalur: `ai-3d-generator`

Tipe rendering: **Jalur 5, AI 3D Asset & World Generator** (Tripo AI, Rodin, ComfyUI). Untuk video AI di ComfyUI (Wan 2.2, Qwen-Image-Edit) pakai jalur `video-ai-comfyui`; berkas ini untuk aset 3D dan layanan API per generasi.

## Ciri pekerjaan

- Dua cara bayar, bandingkan per aset/per detik video:
  - **API berbayar per generasi** (Tripo, Rodin, layanan video AI): tanpa pod. Biaya = harga kredit per hasil.
  - **Model sendiri di GPU sewaan** (ComfyUI, model open-source): biaya = jam pod. Murah bila banyak hasil per pod.
- Penentu di GPU sewaan: **VRAM** (model gambar/3D 12-24 GB, model video sering >= 24-48 GB) dan waktu unduh model (puluhan GB).
- Simpan model di network volume supaya tidak diunduh ulang. Kumpulkan banyak permintaan per pod (sama seperti jalur `suara-tts`).
- Aset 3D hasil AI lalu dirender lewat jalur lain (`blender-cycles`, `webgl-chrome`, `game-engine-realtime`).

## Saringan khusus jalur ini

| Cek | Tolak bila |
|---|---|
| VRAM | kurang dari kebutuhan model |
| Unduh model | melewati batas waktu (pakai network volume) |
| Generasi uji 1 hasil | gagal atau di atas biaya maks per hasil |

## Data riset

Belum ada. Isi: model, GPU, VRAM terpakai, detik per hasil, biaya per hasil; atau harga kredit API per hasil.
