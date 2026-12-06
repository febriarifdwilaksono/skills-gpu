# Catatan spesifikasi mesin GPU yang pernah disewa

Diisi otomatis tiap mesin baru (core/spek.py). Data mentah: data/gpu/spek_mesin.jsonl.
TFLOPS dari lembar data NVIDIA (bukan diukur). Unduh uji = 1 berkas kecil, hanya indikasi.

| Tanggal | Penyedia | Cloud | GPU | VRAM MiB | TFLOPS fp32 | TFLOPS fp16 tensor | Clock GPU maks MHz | Clock memori MHz | Daya W | PCIe gen | PCIe x | CUDA | Driver | CPU | CPU maks MHz | vCPU didapat | RAM didapat GB | RAM host GB | Disk tulis MB/s | Unduh uji MB/s | Lokasi | Jaringan | Harga $/jam | Dipakai untuk | Catatan |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2026-12-06T12:04:16 | runpod | SECURE | NVIDIA RTX PRO 6000 Blackwell Server Edition | 97887 | 117.0 | 469 | 2430 | 12481 | 600.00 | 5 | 16 | 13.2 | 595.112.07 | AMD EPYC 9554 64-Core Processor | 3764 | 27.2 | 116.4 | 1007 | 536.0 | 0.0 | Dublin, IE | Inter.link GmbH | 2.69 | latih LoRA | /workspace = disk jaringan MooseFS |
| 2026-12-06T00:47:58 | runpod | COMMUNITY | NVIDIA GeForce RTX 3090 | 24576 | 35.6 | 142 |  |  |  |  |  | 13.0 |  | AMD EPYC 7663 56-Core Processor |  | 23.8 | 57.7 |  |  | 107 |  |  | 0.22 | uji render (bench) | dari host.json bench; clock/disk/lokasi belum dicatat waktu  |
| 2026-12-06T01:15:26 | runpod | COMMUNITY | NVIDIA GeForce RTX 4080 SUPER | 16376 | 52.2 | 209 |  |  |  |  |  | 12.8 |  | AMD EPYC 7443P 24-Core Processor |  | 48 | 251.5 |  |  | 70 |  |  | 0.28 | uji render (bench) | dari host.json bench; clock/disk/lokasi belum dicatat waktu  |
| 2026-12-06T01:32:04 | runpod | COMMUNITY | NVIDIA GeForce RTX 5080 | 16303 | 56.3 | 225 |  |  |  |  |  | 13.0 |  | AMD EPYC 7663 56-Core Processor |  | 112 | 125.6 |  |  | 110 |  |  | 0.39 | uji render (bench) | dari host.json bench; clock/disk/lokasi belum dicatat waktu  |
| 2026-12-06T01:45:56 | runpod | COMMUNITY | NVIDIA RTX A4500 | 20470 | 23.7 | 95 |  |  |  |  |  | 13.0 |  | Intel(R) Core(TM) i7-8700 CPU @ 3.20GHz |  | 12 | 31.3 |  |  | 77 |  |  | 0.19 | uji render (bench) | dari host.json bench; clock/disk/lokasi belum dicatat waktu  |
