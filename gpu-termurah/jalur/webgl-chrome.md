# Jalur: `webgl-chrome`

Merender film 3D WebGL (Three.js dan sejenisnya) lewat Chrome headless di GPU sewaan. Dipakai: YT-Motion "3D WebGL".

## Ciri pekerjaan

- Menurut pemilik (Des 2026), semua GPU yang disediakan kemungkinan besar cocok.
- Jangan pakai saringan CPU jalur `blender-cycles`.
- Pastikan Chrome benar-benar memakai GPU (WebGL tidak jatuh ke SwiftShader/CPU).

## Saringan khusus jalur ini

| Cek | Tolak bila |
|---|---|
| Renderer WebGL di Chrome | SwiftShader / llvmpipe (artinya tanpa GPU) |
| `nvidia-smi` saat render | GPU 0% terus-menerus |

Saringan umum ada di `SKILL.md` bagian 3.

## Data riset

### YT-Motion

Belum ada data biaya pod. Film uji: 996-1.136 bingkai pada 1080x1920. Isi bagian ini setelah render pertama: GPU, awan, menit, biaya, bingkai/menit.

### Vast.ai (YT-Motion, 6 Des 2026)

Rumus umum dan filter lengkap: [../vastai.md](../vastai.md). Angka jalur ini:

- Pasang tanpa unduhan ±4 menit. Unduhan ±2 GB per batch. Disk 20 GB.
- Kerja per video = menit film x 1,6 x 20,3 / min(TF, 22). Dasar uji YT-Motion 5 Des 2026: RTX 3070 merender 1,6x durasi film, RTX A5000 2,4x, RTX A4000 2,7x. Di atas kelas RTX 3070 (22 TF) tidak lebih cepat (CPU membatasi).
- Isi batch perkiraan 10 video, 1 menit film per video.
- Filter: VRAM >= 8 GB, GeForce saja, CPU >= 8 inti, CUDA >= 12,0, keandalan >= 0,98, harga <= $0,4/jam, internet >= 200 Mb/s, tarif unduhan <= $0,05/GB, tersedia >= 3 jam, tolak CN.
- Katalog 6 Des: RTX 3070 $0,091/jam = $0,0036/video (Rp67); RTX 3060 $0,072/jam (termurah per jam) = $0,0044.
