# Jalur: `game-engine-realtime`

Jenis: **Game Engine Real-Time** (Unreal Engine 5, Unity). Render sinematik (Movie Render Queue / Recorder) di GPU sewaan.

## Ciri pekerjaan

- Penentu: GPU (raster/Lumen/ray tracing) dan VRAM. Proyek besar butuh VRAM >= 16-24 GB.
- Pasang dan muat proyek berat (puluhan GB): internet dan disk host sangat menentukan. Simpan engine + proyek di network volume supaya tidak diunduh ulang tiap pod.
- Linux headless: jalankan tanpa layar (UE `-RenderOffscreen`, Unity `-batchmode` dengan GPU). Pastikan Vulkan memakai GPU NVIDIA, bukan lavapipe/llvmpipe.
- Lisensi: cek syarat Unreal/Unity untuk pemakaian komersial.

## Saringan khusus jalur ini

| Cek | Tolak bila |
|---|---|
| `vulkaninfo` / log engine | perangkat Vulkan bukan NVIDIA (lavapipe/llvmpipe) |
| VRAM | kurang dari kebutuhan proyek |
| Disk kosong | kurang dari engine + proyek + cache shader |
| Internet | terlalu lambat untuk ukuran proyek (lihat batas umum) |

## Data riset

Belum ada. Isi dari uji pertama: GPU, awan, menit pasang, menit render per detik video, biaya.
