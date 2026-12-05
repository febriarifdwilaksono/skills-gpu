# Jalur: `lora-karakter`

Tipe rendering: **Jalur 5, AI 3D Asset & World Generator** (pendukung `video-ai-comfyui`).

Melatih LoRA karakter (wajah dan tubuh tokoh tetap sama di semua gambar) untuk model gambar AI. Alat: ai-toolkit (ostris, MIT). Dipakai: Studio Animasi AI, model Qwen-Image-Edit-2511. LoRA dilatih **satu kali per karakter**, disimpan, lalu dipakai ulang di semua episode.

## Ciri pekerjaan

- **Penentu kecepatan: daya hitung GPU (bf16/tensor), bukan VRAM saja.** Saat latih, GPU terpakai 100%, CPU hampir menganggur.
- VRAM: Qwen-Image-Edit 20B dengan kuantisasi qfloat8 memakai ±28 GB. Butuh GPU >= 48 GB, atau >= 32 GB dengan kuantisasi lebih rendah (uint3) dan `low_vram: true` (contoh resmi ai-toolkit, belum diuji di sini).
- **Waktu nganggur besar di awal, ±15 menit per pod baru:**
  - boot pod ±1 menit
  - unduh model ComfyUI ±5 menit
  - pasang ai-toolkit ±5 menit
  - unduh model dasar dari HuggingFace (±40 GB) ±3-5 menit
  - kuantisasi dan cache data ±3 menit

  Hemat: pod khusus latih tanpa model ComfyUI, network volume untuk ai-toolkit dan model dasar, latih beberapa karakter dalam satu pod.
- Model edit (Qwen-Image-Edit, `qwen_image_edit_plus`) **wajib punya gambar kontrol** untuk tiap gambar target, dengan nama file yang sama (`control_path`, daftar folder, maksimal 3). Kontrol yang paling sederhana adalah gambar referensi karakter.

## Saringan dan kesalahan yang merugikan

| Masalah | Akibat | Cegah dengan |
|---|---|---|
| ComfyUI di pod yang sama masih memegang model di VRAM (±27 GB) | latih OOM saat kuantisasi; pod terbuang ±$0,18 | `POST http://127.0.0.1:8188/free {"unload_models":true,"free_memory":true}` sebelum latih, plus `PYTORCH_ALLOC_CONF=expandable_segments:True` |
| Log latih ikut hilang saat pod dihapus otomatis | penyebab gagal tidak bisa dibaca; percobaan berikutnya buta | salin log ke PC sebelum hapus pod |
| Dataset model edit tanpa gambar kontrol | `ValueError: Missing control images for QwenImageEditPlusModel` setelah ±15 menit persiapan | buat folder kontrol otomatis dari gambar referensi |
| GPU lambat untuk model 20B | 1.000 langkah ±5,5 jam | ukur detik/langkah 5 menit pertama; hentikan kalau estimasi melewati biaya maks |

## Rumus biaya per karakter

`biaya = harga_per_jam * (menit_persiapan/60 + langkah * detik_per_langkah / 3600)`.

## Data riset

### Studio Animasi AI, 6 Des 2026

Kondisi: Qwen-Image-Edit-2511, ai-toolkit, LoRA rank 16, qfloat8 (model dan text encoder), resolusi [512, 768, 1024], batch 1, gradient checkpointing, adamw8bit, 24 gambar target + 24 kontrol. Tanpa network volume. RTX A6000 Community ($0,33) habis stok, jadi otomatis pindah ke Secure.

| GPU | Awan | $/jam | Persiapan | Detik/langkah | Estimasi 1.000 langkah | Estimasi biaya/karakter | Hasil |
|---|---|---|---|---|---|---|---|
| A40 48 GB | Secure | 0,59 | ±15 menit (setup 4,7 menit + pasang dan unduh ±10 menit) | 14-24 (7 langkah pertama, GPU 100%) | ±5,5 jam | ±$3,4 (±Rp63.000) | dihentikan; terlalu mahal untuk uji |

Percobaan dan biaya terbuang (total $0,80):

| Percobaan | Penyebab berhenti | Biaya |
|---|---|---|
| 1 | OOM: VRAM dipegang ComfyUI | $0,18 |
| 2 | sama (log baru tersimpan di percobaan ini) | $0,18 |
| 3 | gambar kontrol tidak ada | $0,20 |
| 4 | latih jalan, tapi lambat; dihentikan di langkah 7 | $0,23 |

Pembanding tanpa LoRA: Qwen-Image-Edit yang diberi gambar referensi sudah menghasilkan skor identitas 0,988 (4 gambar, seed sama). LoRA baru berguna untuk tokoh utama yang muncul di banyak pose dan sudut.

Belum diuji, layak dicoba berikutnya:

- GPU lebih kencang per dolar untuk bf16: RTX 6000 Ada / L40S 48 GB, H100.
- Resolusi [512, 768] saja dan 500 langkah.
- Kuantisasi uint3 + `low_vram` di GPU 32 GB.

## Rujukan implementasi

Studio Animasi AI: `scripts/train_lora.sh` (konfigurasi ai-toolkit, kosongkan VRAM), `core/lora.py` (dataset, kontrol otomatis, simpan LoRA ke PC), `scripts/uji_lora.py` (uji jalur ini, simpan log gagal).
