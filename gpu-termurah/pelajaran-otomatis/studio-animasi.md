# Pelajaran otomatis: Studio Animasi AI

Ditulis otomatis tiap sesi GPU selesai (`core/skills_gpu.py` di Studio Animasi AI): angka terukur, kesalahan, dan larangan. Hanya ditambah di akhir. Jalur `video-ai-comfyui` dan `lora-karakter`; rumus dan filter di `../vastai.md` bagian 8.

<!-- jalur: video-ai-comfyui -->
## 2026-12-06 08:44 WIB · RTX PRO 4000 · Vast.ai · $0.269/jam

- Host: NVIDIA RTX PRO 4000 Blackwell, VRAM 24 GB, RAM 85.3 GB, 20.5 TFLOPS fp32 terukur, unduh 84 MB/s, CUDA 13.2.
- Pasang model sampai siap: 28.2 menit.
- **Kesalahan:** galat_studio: model sudah terpasang (±28 menit, unduhan host turun dari 84 ke ±25 MB/s), lalu restart ComfyUI gagal: endpoint reboot Vast salah (PUT /instances/{id}/reboot/ = 404; yang benar PUT /instances/reboot/{id}/). Mesin dihapus tanpa hasil, terbuang ±$0,29 (GPU $0,13 + unduhan)
- Biaya sesi $0.127, alasan berhenti: uji banding.

<!-- jalur: video-ai-comfyui -->
## 2026-12-06 09:46 WIB · RTX PRO 4500 · Vast.ai · $0.417/jam · Switzerland, CH

- Host: NVIDIA RTX PRO 4500 Blackwell, VRAM 32 GB, RAM 120.4 GB, 31.0 TFLOPS fp32 terukur, unduh 334 MB/s, CUDA .
- Pasang model sampai siap: 10.7 menit.
- `keyframe_qwen_edit_lora`: dingin 35.0 s
- `rife_interp`: dingin 10.0 s
- `upscale_esrgan`: dingin 29.0 s
- `wan22_flf2v_draft`: hangat 29.0 s (n=1), dingin 41.0 s
- Pembelajaran: RTX PRO 4500 = 0.39x kecepatan RTX 3090 (1 job hangat), ±251 detik/klip, HPP GPU $0.0291/klip (tanpa biaya pasang).
- Biaya sesi $0.111, alasan berhenti: uji banding.

<!-- jalur: video-ai-comfyui -->
## 2026-12-06 10:40 WIB · Koreksi catatan RTX PRO 4500 di atas (ditulis tangan)

- "Pasang 10.7 menit" salah: yang benar 6,0 menit. Angka 10,7 tercatat dua kali karena restart ComfyUI percobaan pertama gagal (venv tidak aktif di shell SSH: "nohup: failed to run"), dicoba ulang 4,7 menit kemudian. Sudah diperbaiki: pasang dicatat sekali per mesin.
- "0.39x kecepatan RTX 3090, ±251 detik/klip" salah: rumus lama menskalakan semua dari satu job draft hangat. Klip nyata 69,6 dtk (draft 29 + RIFE 8,5 + upscale 24,6 + keyframe 29,8/4), 1,4x lebih cepat dari 3090. Rumus baru: `../vastai.md` bagian 8g.

<!-- jalur: lora-karakter -->
## 2026-12-06 11:57 WIB · RTX PRO 6000 (secure) · RunPod · $2.690/jam

- Host: NVIDIA RTX PRO 6000 Blackwell Server Edition, VRAM 96 GB, RAM 116.4 GB, 72.4 TFLOPS fp32 terukur, unduh 103 MB/s, CUDA 13.2.
- Pasang model sampai siap: 7.5 menit.
- `keyframe_qwen_edit_lora`: hangat 7.0 s (n=57), dingin 56.0 s
- Biaya sesi $1.873, alasan berhenti: uji banding.
