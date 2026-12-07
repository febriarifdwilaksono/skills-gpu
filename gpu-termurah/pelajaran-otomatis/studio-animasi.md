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

## Latih LoRA Qwen-Image-Edit-2511 bf16 di RunPod Secure RTX PRO 6000 (6 Des 2026)
- ai-toolkit, bf16 tanpa kuantisasi, rank 32, resolusi 768+1024, 27 gambar + kontrol: **4,75-6,5 detik/langkah** (bukan ±1 dtk seperti perkiraan dari benchmark inferensi). 2.500 langkah = ±4 jam = ±$11 di $2,69/jam.
- Persiapan sebelum langkah pertama (unduh model bf16 ±58 GB ke /workspace disk jaringan + cache latent/teks): **32 menit**.
- Variasi baju dataset dengan Qwen edit: hanya 4 dari 22 foto lolos cek wajah (DINOv2 >= 0,85); close-up paling sering gagal.
- Pelajaran: perkiraan biaya latih LoRA harus dari s/langkah terukur, bukan dari faktor GPU render. Pengaman proyeksi biaya di langkah 15 menghentikan sesi di $1,87.

<!-- jalur: lora-karakter -->
## 2026-12-07 17:30 WIB · L40S · Vast.ai · $0.959/jam · Finland, FI

- Host: NVIDIA L40S, VRAM 45 GB, RAM 342.0 GB, 42.0 TFLOPS fp32 terukur, unduh 103 MB/s, CUDA .
- **Kesalahan:** menipu: GPU lambat 42.0 TFLOPS, seharusnya ±91.6 (throttle/berbagi)
- **Larangan:** host L40S di Finland, FI (Vast.ai) dilewati 7 hari oleh studio; agen lain sebaiknya ikut melewati.
- Biaya sesi $0.017, alasan berhenti: host menipu: GPU lambat 42.0 TFLOPS, seharusnya ±91.6 (throttle/berbagi).

<!-- jalur: lora-karakter -->
## 2026-12-07 18:05 WIB · L40S · Vast.ai · $0.842/jam · Texas, US

- Host: NVIDIA L40S, VRAM 45 GB, RAM 241.7 GB, 43.2 TFLOPS fp32 terukur, unduh 102 MB/s, CUDA 13.2.
- **Kesalahan:** menipu: GPU lambat 43.2 TFLOPS, seharusnya ±91.6 (throttle/berbagi)
- **Larangan:** host L40S di Texas, US (Vast.ai) dilewati 7 hari oleh studio; agen lain sebaiknya ikut melewati.
- Biaya sesi $0.011, alasan berhenti: host menipu: GPU lambat 43.2 TFLOPS, seharusnya ±91.6 (throttle/berbagi).

<!-- jalur: lora-karakter -->
## 2026-12-07 18:14 WIB · RTX 6000Ada · Vast.ai · $0.807/jam · Japan, JP

- Host: NVIDIA RTX 6000 Ada Generation, VRAM 48 GB, RAM 180.8 GB, 32.3 TFLOPS fp32 terukur, unduh 41 MB/s, CUDA 13.2.
- **Kesalahan:** menipu: GPU lambat 32.3 TFLOPS, seharusnya ±91.1 (throttle/berbagi)
- **Larangan:** host RTX 6000Ada di Japan, JP (Vast.ai) dilewati 7 hari oleh studio; agen lain sebaiknya ikut melewati.
- Biaya sesi $0.041, alasan berhenti: host menipu: GPU lambat 32.3 TFLOPS, seharusnya ±91.1 (throttle/berbagi).

<!-- jalur: lora-karakter -->
## 2026-12-07 18:05 WIB · RTX A6000 · Vast.ai · $0.613/jam · Virginia, US

- Host: NVIDIA RTX A6000, VRAM 48 GB, RAM 241.7 GB, 24.3 TFLOPS fp32 terukur, unduh 69 MB/s, CUDA .
- Pasang model sampai siap: 8.5 menit.
- Biaya sesi $0.527, alasan berhenti: Ebi: A6000 terlalu lambat, pindah GPU lebih cepat.

<!-- jalur: lora-karakter -->
## 2026-12-07 18:57 WIB · A100 PCIE · Vast.ai · $1.349/jam · Japan, JP

- Host: NVIDIA A100 80GB PCIe, VRAM 80 GB, RAM 785.4 GB, 19.0 TFLOPS fp32 terukur, unduh 22 MB/s, CUDA 13.2.
- **Kesalahan:** lambat: unduh 22 (MB/s atau berkelanjutan)
- **Larangan:** host A100 PCIE di Japan, JP (Vast.ai) dilewati 7 hari oleh studio; agen lain sebaiknya ikut melewati.
- Biaya sesi $0.041, alasan berhenti: host unduh lambat 22 MB/s.
