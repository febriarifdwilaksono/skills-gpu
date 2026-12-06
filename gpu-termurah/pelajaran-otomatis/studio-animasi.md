# Pelajaran otomatis: Studio Animasi AI

Ditulis otomatis tiap sesi GPU selesai (`core/skills_gpu.py` di Studio Animasi AI): angka terukur, kesalahan, dan larangan. Hanya ditambah di akhir. Jalur `video-ai-comfyui` dan `lora-karakter`; rumus dan filter di `../vastai.md` bagian 8.

<!-- jalur: video-ai-comfyui -->
## 2026-12-06 08:44 WIB · RTX PRO 4000 · Vast.ai · $0.269/jam

- Host: NVIDIA RTX PRO 4000 Blackwell, VRAM 24 GB, RAM 85.3 GB, 20.5 TFLOPS fp32 terukur, unduh 84 MB/s, CUDA 13.2.
- Pasang model sampai siap: 28.2 menit.
- **Kesalahan:** galat_studio: model sudah terpasang (±28 menit, unduhan host turun dari 84 ke ±25 MB/s), lalu restart ComfyUI gagal: endpoint reboot Vast salah (PUT /instances/{id}/reboot/ = 404; yang benar PUT /instances/reboot/{id}/). Mesin dihapus tanpa hasil, terbuang ±$0,29 (GPU $0,13 + unduhan)
- Biaya sesi $0.127, alasan berhenti: uji banding.
