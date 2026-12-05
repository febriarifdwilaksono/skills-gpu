# Jalur: `video-ai-comfyui`

Tipe rendering: **Jalur 5, AI 3D Asset & World Generator** (lihat `SKILL.md` bagian 1a).

Membuat video animasi dengan model AI generatif di ComfyUI pada GPU sewaan: gambar kunci (Qwen-Image-Edit 2511), gerak gambar ke video (Wan 2.2 I2V 14B), interpolasi RIFE, dan upscale. Dipakai: Studio Animasi AI. Cocok untuk semua video sejenis: kartun, iklan pendek, klip karakter, apa pun yang dibuat dari prompt dan gambar referensi lewat ComfyUI.

## Ciri pekerjaan

- **Penentu kecepatan: GPU (TFLOPS) dan VRAM.** CPU hampir tidak berpengaruh, jadi saringan CPU jalur `blender-cycles` tidak dipakai.
- **VRAM menentukan set model:**
  - >= 24 GB: model fp8 (kualitas penuh, semua langkah jalan).
  - 16 GB: GGUF Q4_K_M. Video (Wan 2.2) jalan. **Gambar kunci Qwen-Image-Edit kehabisan memori (OOM)**, jadi gambar kunci harus dibuat di GPU >= 24 GB.
  - 12 GB: GGUF Q3_K_M (belum ada host yang lolos uji).
  - Latih LoRA karakter: >= 48 GB.
- **Waktu pasang besar:** unduh model ±66 GB (fp8) atau lebih kecil (GGUF). Kecepatan unduh host menentukan ongkos pasang. Kumpulkan banyak klip per pod; jangan satu pod per klip.
- ComfyUI menyimpan hasil prompt yang sama persis. Uji "hangat" wajib memakai seed berbeda, kalau tidak waktunya palsu (±10 detik).

## Saringan khusus jalur ini

Jalankan sekali per pod setelah boot, sebelum unduh model besar. Gagal = hapus pod saat itu juga, catat, lewati GPU|awan itu 24 jam.

| Cek | Cara | Tolak bila |
|---|---|---|
| Nama GPU | `nvidia-smi --query-gpu=name` | tidak sama dengan yang disewa (host menipu) |
| VRAM | `nvidia-smi` memory.total | < 90% dari VRAM iklan |
| Alokasi VRAM | torch alokasi 85% VRAM | gagal (VRAM rusak/terpakai proses lain) |
| Kecepatan GPU | matmul fp32 torch, TFLOPS | < 50% dari spesifikasi GPU |
| RAM | kuota cgroup | < 16 GB |
| Internet | unduh berkas model, MB/s | < 50 MB/s (pasang jadi > 20 menit) |
| CUDA | `cudaVersions` katalog / `minCudaVersion` | < 12.8 (template ComfyUI CUDA 12.8) |

## Rumus biaya per klip (HPP)

`detik_per_klip = draft_dingin + rife + upscale + keyframe/4`, lalu `HPP = harga_per_jam * detik_per_klip / 3600`. Klip = 49 bingkai (±3 detik). Ongkos pasang dihitung terpisah dan dibagi jumlah klip per pod.

## Data riset

### Studio Animasi AI, 6 Des 2026 (uji berjalan, baris lain menyusul)

Kondisi: template ComfyUI CUDA 12.8, tanpa network volume, disk pod 200 GB. Klip 49 bingkai, Wan 2.2 I2V, 4 gambar kunci per uji, RIFE 2x, upscale. Identitas = kemiripan wajah karakter dengan gambar referensi (0-1).

| GPU | Awan | $/jam | VRAM / set | Gambar kunci (4) | Draft klip | RIFE | Upscale | Identitas | HPP/klip | Catatan |
|---|---|---|---|---|---|---|---|---|---|---|
| RTX 3090 | Community | 0,22 | 24 GB / fp8 | 60 s | 91,6 s | 20,2 s | 51,4 s | 0,909 | **$0,0109 (Rp200)** | semua langkah jalan; EPYC 7663, unduh 107 MB/s, pasang 11,4 menit |
| RTX 4080 SUPER | Community | 0,28 | 16 GB / Q4 | OOM | 72,5 s | 11,9 s | 35,8 s | 0,901 | **$0,0093 (Rp172)** tanpa gambar kunci | termurah untuk video; gambar kunci di GPU lain; pasang 12,7 menit |
| RTX 5080 | Community | 0,39 | 16 GB / Q4 | OOM | 80,5 s | 13,6 s | 45,4 s | 0,892 | $0,0151 (Rp278) | lebih mahal dan lebih lambat dari 4080 SUPER |
| RTX A4500 | Community | 0,19 | 20 GB / Q4 | 107 s | 142,5 s | 11,6 s | 71,3 s | 0,927 | $0,0133 (Rp245) | semua langkah jalan di 20 GB; PC rumahan i7-8700, 15,2 TFLOPS, unduh 77 MB/s, pasang 17,3 menit |
| RTX 4090 | Community | 0,34 | 24 GB / fp8 | - | - | - | - | - | - | ditolak: unduh 25 MB/s (lolos cek GPU, 54 TFLOPS); terbuang $0,005 |
| RTX 4070 Ti | Community | 0,19 | 12 GB / Q3 | - | - | - | - | - | - | ditolak: unduh 44 MB/s; terbuang $0,0015 |
| RTX 4000 Ada | Community | - | 20 GB | - | - | - | - | - | - | stok habis saat uji |
| RTX A5000 | Community | - | 24 GB | - | - | - | - | - | - | stok habis saat uji |
| RTX A4000, 3080 Ti, 3080, 3070 | Community | <= 0,20 | 10-16 GB | - | - | - | - | - | - | stok habis saat uji (6 Des 2026, ±02.13 WIB) |
| A40 | Secure | - | 48 GB / fp8 | - | 193 s | - | - | - | - | uji M5 sebelumnya, hanya draft |

Kesimpulan sementara:

- Video: RTX 4080 SUPER Community (Q4) paling murah per klip. Kualitas identitas setara fp8 (0,901 vs 0,909).
- Gambar kunci: butuh >= 20 GB. RTX 3090 Community paling murah yang menjalankan semua langkah. RTX A4500 (20 GB, $0,19) juga jalan, tapi lebih lambat.
- Di bawah $0,20: hanya RTX A4500 yang dapat dan lolos. Hasilnya $0,0133/klip, lebih mahal dari 4080 SUPER karena lambat.
- Harga per jam lebih mahal belum tentu lebih cepat: RTX 5080 kalah dari 4080 SUPER di semua langkah.
- Host murah yang paling sering merugikan di jalur ini: **internet lambat**, bukan CPU. Cek unduh sebelum unduh model.

## Rujukan implementasi

Studio Animasi AI: `core/gpu_pilih.py` (tabel GPU, skor biaya, reputasi host), `core/gpu.py` (`periksa_host`, `cek_host`), `scripts/setup_volume.sh` (cek host, unduh set model), `scripts/bench_gpu.py` (uji jalur ini).
