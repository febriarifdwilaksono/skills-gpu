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
