# Katalog spesifikasi GPU dan CPU (per model) untuk sewa GPU

Sumber: Studio Animasi AI, 6 Des 2026. Satu baris per model, bukan per mesin. Dipakai semua agen untuk memilih mesin render video / latih LoRA.

- `spek_gpu.json`: 132 model GPU. `alias` memetakan nama di RunPod dan Vast.ai ke kunci model.
- `spek_cpu.json`: 119 model CPU. `alias` memetakan nama CPU di daftar Vast.ai ke kunci model. `dipakai: true` = pernah kita sewa.
- `runpod_gpu_2026-12-06.json`: semua GPU RunPod hari itu (termasuk stok kosong): harga Secure/Community, stok, CUDA, data center.
- `vast_gpu_model_2026-12-06.txt` / `vast_cpu_2026-12-06.txt`: semua nama model GPU (filter Vast) dan CPU (dari penawaran Vast) hari itu, tanpa duplikat.
- Kolom `terukur` di JSON: angka hasil ukur di mesin yang pernah disewa (clock maks, VRAM, daya, PCIe). Model baru dari mesin sewa otomatis ditambahkan.
- Kolom `cek`: baris yang sudah dicek ulang ke situs NVIDIA. Baris lain dari lembar data resmi (pengetahuan), belum dicek satu-satu. Varian cloud khusus (EPYC 7B12, 9J14, Xeon 8481C, dll.) tidak punya lembar data publik; angkanya mengikuti model setara (ditandai di kolom kelas).
- FP16 tensor = dense, tanpa sparsity. TFLOPS tidak diukur.

## GPU

| GPU | Kelas | Arsitektur | Chip | CUDA core | Tensor gen | Base MHz | Boost MHz | VRAM GB | Tipe | Bus bit | Bandwidth GB/s | FP32 TFLOPS | FP16 tensor TFLOPS | FP8 | TDP W | PCIe | NVLink | Rilis | Ada di Vast | RunPod Secure $/jam (stok) | RunPod Community $/jam (stok) |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| GB200 | data center (superchip) | Blackwell | GB100 x2 + Grace | - | 5 | - | - | 186 | HBM3e | 8192 | 8000 | 80.0 | 2500 | ya | 1200 | - | 5.0 1800 GB/s | 2025 | ya | - | - |
| GB300 | data center (superchip) | Blackwell Ultra | GB110 x2 + Grace | - | 5 | - | - | 288 | HBM3e | 8192 | 8000 | 75.0 | 2500 | ya | 1400 | - | 5.0 1800 GB/s | 2025 | ya | - | - |
| MI350X | data center (AMD, ROCm) | CDNA 4 | MI350 | 16384 | - | - | 2200 | 288 | HBM3e | 8192 | 8000 | 144.2 | 2300 | ya | 1000 | 5.0 x16 | Infinity Fabric | 2025 | - | 5.49 (LOW) | 0.5 (NONE) |
| B200 | data center | Blackwell | GB100 x2 | - | 5 | - | - | 180 | HBM3e | 8192 | 8000 | 80.0 | 2250 | ya | 1000 | 5.0 x16 | 5.0 1800 GB/s | 2025 | ya | 8.99 (LOW) | 5.98 (NONE) |
| B300 | data center | Blackwell Ultra | GB110 x2 | - | 5 | - | - | 288 | HBM3e | 8192 | 8000 | 75.0 | 2250 | ya | 1100 | 6.0 x16 | 5.0 1800 GB/s | 2025 | ya | 9.29 (HIGH) / 9.29 (LOW) | 6.94 (NONE) / 6.94 (NONE) |
| MI300X | data center (AMD, ROCm) | CDNA 3 | Aqua Vanjaram | 19456 | - | - | 2100 | 192 | HBM3 | 8192 | 5300 | 163.4 | 1307 | ya | 750 | 5.0 x16 | Infinity Fabric | 2023 | - | 2.39 (LOW) | 0.5 (NONE) |
| H100 SXM | data center | Hopper | GH100 | 16896 | 4 | 1590 | 1980 | 80 | HBM3 | 5120 | 3350 | 66.9 | 989 | ya | 700 | 5.0 x16 | 4.0 900 GB/s | 2022 | ya | 4.39 (HIGH) | 2.69 (NONE) |
| H200 SXM | data center | Hopper | GH100 | 16896 | 4 | 1590 | 1980 | 141 | HBM3e | 6144 | 4800 | 66.9 | 989 | ya | 700 | 5.0 x16 | 4.0 900 GB/s | 2024 | ya | 5.29 (HIGH) | 3.59 (LOW) |
| GH200 | data center (superchip) | Hopper | GH100 + Grace | 16896 | 4 | - | 1980 | 96 | HBM3 | 6144 | 4000 | 67.0 | 989 | ya | 1000 | - | 4.0 900 GB/s (C2C) | 2023 | ya | - | - |
| H100 NVL | data center | Hopper | GH100 | 16896 | 4 | 1080 | 1785 | 94 | HBM3 | 6144 | 3900 | 60.0 | 835 | ya | 400 | 5.0 x16 | 4.0 (bridge) | 2023 | ya | 3.19 (LOW) | 2.59 (LOW) |
| H200 NVL | data center | Hopper | GH100 | 16896 | 4 | - | 1785 | 141 | HBM3e | 6144 | 4800 | 60.0 | 835 | ya | 600 | 5.0 x16 | 4.0 (bridge) | 2024 | ya | 3.79 (LOW) | 0.5 (NONE) |
| H100 PCIe | data center | Hopper | GH100 | 14592 | 4 | 1125 | 1755 | 80 | HBM2e | 5120 | 2000 | 51.2 | 756 | ya | 350 | 5.0 x16 | 4.0 (bridge) | 2022 | ya | 2.89 (LOW) | 1.99 (NONE) |
| RTX PRO 6000 WS | workstation | Blackwell | GB202 | 24064 | 5 | - | 2617 | 96 | GDDR7 ECC | 512 | 1792 | 126.0 | 503 | ya | 600 | 5.0 x16 | - | 2025 | ya | 2.79 (LOW) | 1.69 (NONE) |
| RTX PRO 6000 Server | data center | Blackwell | GB202 | 24064 | 5 | - | 2430 | 96 | GDDR7 ECC | 512 | 1597 | 117.0 | 469 | ya | 600 | 5.0 x16 | - | 2025 | ya | 2.69 (HIGH) | 1.69 (NONE) |
| RTX PRO 6000 Max-Q | workstation | Blackwell | GB202 | 24064 | 5 | - | 2280 | 96 | GDDR7 ECC | 512 | 1792 | 110.0 | 438 | ya | 300 | 5.0 x16 | - | 2025 | ya | 0.5 (NONE) | 1.64 (NONE) |
| RTX 5090 | konsumen | Blackwell | GB202 | 21760 | 5 | 2017 | 2407 | 32 | GDDR7 | 512 | 1792 | 104.8 | 419 | ya | 575 | 5.0 x16 | - | 2025 | ya | 1.39 (LOW) | 0.69 (NONE) |
| RTX 5090D | konsumen (China, AI dibatasi) | Blackwell | GB202 | 21760 | 5 | 2010 | 2407 | 32 | GDDR7 | 512 | 1792 | 104.8 | 419 | ya | 575 | 5.0 x16 | - | 2025 | ya | - | - |
| RTX 5090D V2 | konsumen (China) | Blackwell | GB202 | 21760 | 5 | 2010 | 2407 | 24 | GDDR7 | 384 | 1344 | 104.8 | 419 | ya | 575 | 5.0 x16 | - | 2025 | ya | - | - |
| L40S | data center | Ada Lovelace | AD102 | 18176 | 4 | 1110 | 2520 | 48 | GDDR6 ECC | 384 | 864 | 91.6 | 366 | ya | 350 | 4.0 x16 | - | 2023 | ya | 1.09 (LOW) | 0.79 (LOW) |
| RTX 6000 Ada | workstation | Ada Lovelace | AD102 | 18176 | 4 | 915 | 2505 | 48 | GDDR6 ECC | 384 | 960 | 91.1 | 364 | ya | 300 | 4.0 x16 | - | 2022 | ya | 1.09 (LOW) | 0.74 (LOW) |
| RTX 4090 | konsumen | Ada Lovelace | AD102 | 16384 | 4 | 2235 | 2520 | 24 | GDDR6X | 384 | 1008 | 82.6 | 330 | ya | 450 | 4.0 x16 | - | 2022 | ya | 0.89 (MEDIUM) | 0.34 (LOW) |
| A100 SXM4 40GB | data center | Ampere | GA100 | 6912 | 3 | 1095 | 1410 | 40 | HBM2 | 5120 | 1555 | 19.5 | 312 | tidak | 400 | 4.0 x16 | 3.0 600 GB/s | 2020 | - | - | 1 (LOW) |
| A100 SXM4 80GB | data center | Ampere | GA100 | 6912 | 3 | 1275 | 1410 | 80 | HBM2e | 5120 | 2039 | 19.5 | 312 | tidak | 400 | 4.0 x16 | 3.0 600 GB/s | 2020 | ya | 2.19 (HIGH) | 1.39 (LOW) |
| A100 PCIe 80GB | data center | Ampere | GA100 | 6912 | 3 | 1065 | 1410 | 80 | HBM2e | 5120 | 1935 | 19.5 | 312 | tidak | 300 | 4.0 x16 | 3.0 (bridge) | 2021 | ya | 2.09 (LOW) | 1.19 (NONE) |
| A100X | data center (converged) | Ampere | GA100 + BlueField-2 | 6912 | 3 | - | 1410 | 80 | HBM2e | 5120 | 2039 | 19.5 | 312 | tidak | 300 | 4.0 x16 | 3.0 | 2022 | ya | - | - |
| A800 PCIe | data center (China) | Ampere | GA100 | 6912 | 3 | 1065 | 1410 | 80 | HBM2e | 5120 | 1935 | 19.5 | 312 | tidak | 300 | 4.0 x16 | 3.0 400 GB/s | 2022 | ya | - | - |
| A800 SXM4 | data center (China) | Ampere | GA100 | 6912 | 3 | 1275 | 1410 | 80 | HBM2e | 5120 | 2039 | 19.5 | 312 | tidak | 400 | 4.0 x16 | 3.0 400 GB/s | 2022 | ya | - | - |
| RTX PRO 5000 | workstation | Blackwell | GB202 | 14080 | 5 | - | 2617 | 48 | GDDR7 ECC | 384 | 1344 | 73.7 | 295 | ya | 300 | 5.0 x16 | - | 2025 | ya | 0.96 (NONE) | 0.82 (LOW) |
| RTX 4090D | konsumen (China) | Ada Lovelace | AD102 | 14592 | 4 | 2280 | 2520 | 24 | GDDR6X | 384 | 1008 | 73.5 | 294 | ya | 425 | 4.0 x16 | - | 2023 | ya | - | - |
| RTX 5880 Ada | workstation | Ada Lovelace | AD102 | 14080 | 4 | 975 | 2460 | 48 | GDDR6 ECC | 384 | 960 | 69.3 | 277 | ya | 285 | 4.0 x16 | - | 2024 | ya | - | - |
| RTX 5000 Ada | workstation | Ada Lovelace | AD102 | 12800 | 4 | 1155 | 2550 | 32 | GDDR6 ECC | 256 | 576 | 65.3 | 261 | ya | 250 | 4.0 x16 | - | 2023 | ya | 0.83 (NONE) | 0.49 (LOW) |
| RTX 5080 | konsumen | Blackwell | GB203 | 10752 | 5 | 2295 | 2617 | 16 | GDDR7 | 256 | 960 | 56.3 | 225 | ya | 360 | 5.0 x16 | - | 2025 | ya | 0.59 (NONE) | 0.39 (LOW) |
| RTX PRO 4500 | workstation | Blackwell | GB203 | 10496 | 5 | - | 2617 | 32 | GDDR7 ECC | 256 | 896 | 54.9 | 220 | ya | 200 | 5.0 x16 | - | 2025 | ya | 0.72 (HIGH) | 0.34 (NONE) |
| RTX 4080 SUPER | konsumen | Ada Lovelace | AD103 | 10240 | 4 | 2295 | 2550 | 16 | GDDR6X | 256 | 736 | 52.2 | 209 | ya | 320 | 4.0 x16 | - | 2024 | ya | 0.5 (NONE) | 0.28 (NONE) |
| RTX 4080 | konsumen | Ada Lovelace | AD103 | 9728 | 4 | 2205 | 2505 | 16 | GDDR6X | 256 | 717 | 48.7 | 195 | ya | 320 | 4.0 x16 | - | 2022 | ya | 0.5 (NONE) | 0.27 (NONE) |
| RTX PRO 4000 | workstation | Blackwell | GB203 | 8960 | 5 | - | 2617 | 24 | GDDR7 ECC | 192 | 672 | 46.9 | 188 | ya | 140 | 5.0 x16 | - | 2025 | ya | 0.57 (LOW) | 0.5 (NONE) |
| L40 | data center | Ada Lovelace | AD102 | 18176 | 4 | 735 | 2490 | 48 | GDDR6 ECC | 384 | 864 | 90.5 | 181 | ya | 300 | 4.0 x16 | - | 2022 | ya | 0.82 (LOW) | 0.69 (LOW) |
| RTX 5070 Ti | konsumen | Blackwell | GB203 | 8960 | 5 | 2295 | 2452 | 16 | GDDR7 | 256 | 896 | 43.9 | 176 | ya | 300 | 5.0 x16 | - | 2025 | ya | - | - |
| RTX 4070 Ti SUPER | konsumen | Ada Lovelace | AD103 | 8448 | 4 | 2340 | 2610 | 16 | GDDR6X | 256 | 672 | 44.1 | 176 | ya | 285 | 4.0 x16 | - | 2024 | ya | - | - |
| A30 | data center | Ampere | GA100 | 3584 | 3 | 930 | 1440 | 24 | HBM2 | 3072 | 933 | 10.3 | 165 | tidak | 165 | 4.0 x16 | 3.0 (bridge) | 2021 | ya | - | - |
| A30X | data center (converged) | Ampere | GA100 + BlueField-2 | 3584 | 3 | - | 1440 | 24 | HBM2e | 3072 | 1223 | 10.3 | 165 | tidak | 230 | 4.0 x16 | - | 2022 | ya | - | - |
| RTX 3090 Ti | konsumen | Ampere | GA102 | 10752 | 3 | 1560 | 1860 | 24 | GDDR6X | 384 | 1008 | 40.0 | 160 | tidak | 450 | 4.0 x16 | 3.0 (2 kartu) | 2022 | ya | 0.46 (NONE) | 0.27 (LOW) |
| RTX 4070 Ti | konsumen | Ada Lovelace | AD104 | 7680 | 4 | 2310 | 2610 | 12 | GDDR6X | 192 | 504 | 40.1 | 160 | ya | 285 | 4.0 x16 | - | 2023 | ya | 0.5 (NONE) | 0.19 (NONE) |
| RTX 4500 Ada | workstation | Ada Lovelace | AD104 | 7680 | 4 | 2070 | 2580 | 24 | GDDR6 ECC | 192 | 432 | 39.6 | 159 | ya | 210 | 4.0 x16 | - | 2023 | ya | - | - |
| RTX A6000 | workstation | Ampere | GA102 | 10752 | 3 | 1410 | 1800 | 48 | GDDR6 ECC | 384 | 768 | 38.7 | 155 | tidak | 300 | 4.0 x16 | 3.0 (2 kartu) | 2020 | ya | 0.69 (LOW) | 0.33 (NONE) |
| A40 | data center | Ampere | GA102 | 10752 | 3 | 1305 | 1740 | 48 | GDDR6 ECC | 384 | 696 | 37.4 | 150 | tidak | 300 | 4.0 x16 | 3.0 (2 kartu) | 2020 | ya | 0.59 (HIGH) | 0.35 (NONE) |
| RTX 3090 | konsumen | Ampere | GA102 | 10496 | 3 | 1395 | 1695 | 24 | GDDR6X | 384 | 936 | 35.6 | 142 | tidak | 350 | 4.0 x16 | 3.0 (2 kartu) | 2020 | ya | 0.5 (LOW) | 0.22 (LOW) |
| RTX 4070 SUPER | konsumen | Ada Lovelace | AD104 | 7168 | 4 | 1980 | 2475 | 12 | GDDR6X | 192 | 504 | 35.5 | 142 | ya | 220 | 4.0 x16 | - | 2024 | ya | - | - |
| RTX 3080 Ti | konsumen | Ampere | GA102 | 10240 | 3 | 1365 | 1665 | 12 | GDDR6X | 384 | 912 | 34.1 | 136 | tidak | 350 | 4.0 x16 | - | 2021 | ya | - | 0.18 (NONE) |
| Tesla V100S | data center | Volta | GV100 | 5120 | 1 | 1245 | 1597 | 32 | HBM2 | 4096 | 1134 | 16.4 | 130 | tidak | 250 | 3.0 x16 | - | 2019 | ya | - | - |
| Quadro RTX 8000 | workstation | Turing | TU102 | 4608 | 2 | 1395 | 1770 | 48 | GDDR6 ECC | 384 | 672 | 16.3 | 130 | tidak | 260 | 3.0 x16 | 2.0 (2 kartu) | 2018 | ya | - | - |
| Quadro RTX 6000 | workstation | Turing | TU102 | 4608 | 2 | 1440 | 1770 | 24 | GDDR6 ECC | 384 | 672 | 16.3 | 130 | tidak | 260 | 3.0 x16 | 2.0 (2 kartu) | 2018 | ya | - | - |
| Titan RTX | konsumen premium | Turing | TU102 | 4608 | 2 | 1350 | 1770 | 24 | GDDR6 | 384 | 672 | 16.3 | 130 | tidak | 280 | 3.0 x16 | 2.0 (2 kartu) | 2018 | ya | - | - |
| V100 SXM2 16GB | data center | Volta | GV100 | 5120 | 1 | 1312 | 1530 | 16 | HBM2 | 4096 | 900 | 15.7 | 125 | tidak | 300 | 3.0 x16 | 2.0 | 2017 | - | - | 0.23 (LOW) |
| A10G | data center (AWS) | Ampere | GA102 | 9216 | 3 | - | 1710 | 24 | GDDR6 | 384 | 600 | 31.5 | 125 | tidak | 300 | 4.0 x16 | - | 2021 | ya | - | - |
| A10 | data center | Ampere | GA102 | 9216 | 3 | 885 | 1695 | 24 | GDDR6 | 384 | 600 | 31.2 | 125 | tidak | 150 | 4.0 x16 | - | 2021 | ya | - | - |
| GB10 | mini PC AI (DGX Spark) | Blackwell | GB10 (DGX Spark) | 6144 | 5 | - | - | 128 | LPDDR5X bersama | 256 | 273 | 31.0 | 125 | ya | 140 | - | - | 2025 | ya | - | - |
| RTX 5070 | konsumen | Blackwell | GB205 | 6144 | 5 | 2325 | 2512 | 12 | GDDR7 | 192 | 672 | 30.9 | 123 | ya | 250 | 5.0 x16 | - | 2025 | ya | - | - |
| L4 | data center | Ada Lovelace | AD104 | 7424 | 4 | 795 | 2040 | 24 | GDDR6 ECC | 192 | 300 | 30.3 | 121 | ya | 72 | 4.0 x16 | - | 2023 | ya | 0.69 (MEDIUM) | 0.44 (NONE) |
| RTX 3080 | konsumen | Ampere | GA102 | 8704 | 3 | 1440 | 1710 | 10 | GDDR6X | 320 | 760 | 29.8 | 119 | tidak | 320 | 4.0 x16 | - | 2020 | ya | - | 0.17 (NONE) |
| RTX 4070 | konsumen | Ada Lovelace | AD104 | 5888 | 4 | 1920 | 2475 | 12 | GDDR6X | 192 | 504 | 29.1 | 117 | ya | 200 | 4.0 x16 | - | 2023 | ya | - | - |
| Tesla V100 | data center (PCIe 16/32 GB) | Volta | GV100 | 5120 | 1 | 1230 | 1380 | 16 | HBM2 | 4096 | 900 | 14.0 | 112 | tidak | 250 | 3.0 x16 | - | 2017 | ya | - | - |
| RTX A5000 | workstation | Ampere | GA102 | 8192 | 3 | 1170 | 1695 | 24 | GDDR6 ECC | 384 | 768 | 27.8 | 111 | tidak | 230 | 4.0 x16 | 3.0 (2 kartu) | 2021 | ya | 0.27 (LOW) | 0.16 (NONE) |
| Titan V | konsumen premium | Volta | GV100 | 5120 | 1 | 1200 | 1455 | 12 | HBM2 | 3072 | 653 | 14.9 | 110 | tidak | 250 | 3.0 x16 | - | 2017 | ya | - | - |
| RTX 4000 Ada | workstation | Ada Lovelace | AD104 | 6144 | 4 | 1500 | 2175 | 20 | GDDR6 ECC | 160 | 360 | 26.7 | 107 | ya | 130 | 4.0 x16 | - | 2023 | ya | 0.28 (LOW) | 0.2 (LOW) |
| RTX 2080 Ti | konsumen | Turing | TU102 | 4352 | 2 | 1350 | 1545 | 11 | GDDR6 | 352 | 616 | 13.4 | 107 | tidak | 250 | 3.0 x16 | 2.0 (2 kartu) | 2018 | ya | - | - |
| RTX A4500 | workstation | Ampere | GA102 | 7168 | 3 | 1050 | 1650 | 20 | GDDR6 ECC | 320 | 640 | 23.7 | 95 | tidak | 200 | 4.0 x16 | 3.0 (2 kartu) | 2021 | ya | 0.25 (LOW) | 0.19 (LOW) |
| RTX 5060 Ti | konsumen | Blackwell | GB206 | 4608 | 5 | 2407 | 2572 | 16 | GDDR7 | 128 | 448 | 23.7 | 95 | ya | 180 | 5.0 x8 | - | 2025 | ya | - | - |
| RTX 2080 SUPER | konsumen | Turing | TU104 | 3072 | 2 | 1650 | 1815 | 8 | GDDR6 | 256 | 496 | 11.2 | 89 | tidak | 250 | 3.0 x16 | 2.0 (2 kartu) | 2019 | ya | - | - |
| Quadro RTX 5000 | workstation | Turing | TU104 | 3072 | 2 | 1620 | 1815 | 16 | GDDR6 | 256 | 448 | 11.2 | 89 | tidak | 230 | 3.0 x16 | 2.0 (2 kartu) | 2018 | ya | - | - |
| RTX 4060 Ti | konsumen (8/16 GB) | Ada Lovelace | AD106 | 4352 | 4 | 2310 | 2535 | 16 | GDDR6 | 128 | 288 | 22.1 | 88 | ya | 165 | 4.0 x8 | - | 2023 | ya | - | - |
| RTX 3070 Ti | konsumen | Ampere | GA104 | 6144 | 3 | 1575 | 1770 | 8 | GDDR6X | 256 | 608 | 21.7 | 87 | tidak | 290 | 4.0 x16 | - | 2021 | ya | - | - |
| RTX 3070 | konsumen | Ampere | GA104 | 5888 | 3 | 1500 | 1725 | 8 | GDDR6 | 256 | 448 | 20.3 | 81 | tidak | 220 | 4.0 x16 | - | 2020 | ya | - | 0.13 (LOW) |
| RTX 2080 | konsumen | Turing | TU104 | 2944 | 2 | 1515 | 1710 | 8 | GDDR6 | 256 | 448 | 10.1 | 81 | tidak | 215 | 3.0 x16 | 2.0 (2 kartu) | 2018 | ya | - | - |
| RTX A4000 | workstation | Ampere | GA104 | 6144 | 3 | 735 | 1560 | 16 | GDDR6 ECC | 256 | 448 | 19.2 | 77 | tidak | 140 | 4.0 x16 | - | 2021 | ya | 0.25 (NONE) | 0.17 (NONE) |
| RTX 5060 | konsumen | Blackwell | GB206 | 3840 | 5 | 2280 | 2497 | 8 | GDDR7 | 128 | 448 | 19.2 | 77 | ya | 145 | 5.0 x8 | - | 2025 | ya | - | - |
| RTX 2070 SUPER | konsumen | Turing | TU104 | 2560 | 2 | 1605 | 1770 | 8 | GDDR6 | 256 | 448 | 9.1 | 72 | tidak | 215 | 3.0 x16 | 2.0 (2 kartu) | 2019 | ya | - | - |
| A16 | data center (VDI, 4 GPU 16 GB) | Ampere | 4x GA107 | 5120 | 3 | 885 | 1695 | 64 | GDDR6 | 512 | 800 | 18.0 | 72 | tidak | 250 | 4.0 x16 | - | 2021 | ya | - | - |
| RTX 3060 Ti | konsumen | Ampere | GA104 | 4864 | 3 | 1410 | 1665 | 8 | GDDR6 | 256 | 448 | 16.2 | 65 | tidak | 200 | 4.0 x16 | - | 2020 | ya | - | - |
| Tesla T4 | data center | Turing | TU104 | 2560 | 2 | 585 | 1590 | 16 | GDDR6 | 256 | 320 | 8.1 | 65 | tidak | 70 | 3.0 x16 | - | 2018 | ya | - | - |
| RTX 4060 | konsumen | Ada Lovelace | AD107 | 3072 | 4 | 1830 | 2460 | 8 | GDDR6 | 128 | 272 | 15.1 | 60 | ya | 115 | 4.0 x8 | - | 2023 | ya | - | - |
| RTX 2070 | konsumen | Turing | TU106 | 2304 | 2 | 1410 | 1620 | 8 | GDDR6 | 256 | 448 | 7.5 | 60 | tidak | 175 | 3.0 x16 | - | 2018 | ya | - | - |
| RTX 2060 SUPER | konsumen | Turing | TU106 | 2176 | 2 | 1470 | 1650 | 8 | GDDR6 | 256 | 448 | 7.2 | 57 | tidak | 175 | 3.0 x16 | - | 2019 | ya | - | - |
| Quadro RTX 4000 | workstation | Turing | TU104 | 2304 | 2 | 1005 | 1545 | 8 | GDDR6 | 256 | 416 | 7.1 | 57 | tidak | 160 | 3.0 x16 | - | 2018 | ya | - | - |
| RTX 2060 | konsumen | Turing | TU106 | 1920 | 2 | 1365 | 1680 | 6 | GDDR6 | 192 | 336 | 6.5 | 52 | tidak | 160 | 3.0 x16 | - | 2019 | ya | - | - |
| RTX 3060 | konsumen | Ampere | GA106 | 3584 | 3 | 1320 | 1777 | 12 | GDDR6 | 192 | 360 | 12.7 | 51 | tidak | 170 | 4.0 x16 | - | 2021 | ya | - | - |
| RTX 2000 Ada | workstation | Ada Lovelace | AD107 | 2816 | 4 | 1620 | 2130 | 16 | GDDR6 ECC | 128 | 224 | 12.0 | 48 | ya | 70 | 4.0 x8 | - | 2024 | - | 0.24 (LOW) | 0.5 (NONE) |
| RTX 3050 | konsumen | Ampere | GA106 | 2560 | 3 | 1552 | 1777 | 8 | GDDR6 | 128 | 224 | 9.1 | 36 | tidak | 130 | 4.0 x8 | - | 2022 | ya | - | - |
| RTX A2000 | workstation | Ampere | GA106 | 3328 | 3 | 562 | 1200 | 12 | GDDR6 ECC | 192 | 288 | 8.0 | 32 | tidak | 70 | 4.0 x16 | - | 2021 | ya | 0.5 (NONE) | 0.12 (NONE) |
| Quadro GP100 | workstation | Pascal | GP100 | 3584 | - | 1304 | 1442 | 16 | HBM2 ECC | 4096 | 717 | 10.3 | 20.7 | tidak | 235 | 3.0 x16 | 1.0 (2 kartu) | 2017 | ya | - | - |
| Tesla P100 | data center (fp16 non-tensor) | Pascal | GP100 | 3584 | - | 1190 | 1329 | 16 | HBM2 | 4096 | 732 | 9.3 | 18.7 | tidak | 250 | 3.0 x16 | - | 2016 | ya | - | - |
| A2 | data center | Ampere | GA107 | 1280 | 3 | 1440 | 1770 | 16 | GDDR6 | 128 | 200 | 4.5 | 18 | tidak | 60 | 4.0 x8 | - | 2021 | ya | - | - |
| RTX PRO 4500 Server | data center | Blackwell | GB203 | 10496 | 5 | - | - | 32 | GDDR7 ECC | 256 | 800 | - | - | ya | 165 | 5.0 x16 | - | 2025 | ya | 0.72 (LOW) | 0.5 (NONE) |
| RTX 5060 laptop | laptop | Blackwell | GB206 | 3328 | 5 | - | - | 8 | GDDR7 | 128 | 384 | - | - | ya | 115 | 5.0 x8 | - | 2025 | ya | - | - |
| RTX Spark N1X | PC ARM | - | N1X (GB10 turunan) | 6144 | 5 | - | - | - | LPDDR5X bersama | - | - | - | - | ya | - | - | - | 2026 | ya | - | - |
| RTX 4070 laptop | laptop | Ada Lovelace | AD106 | 4608 | 4 | - | - | 8 | GDDR6 | 128 | 256 | - | - | ya | 115 | 4.0 x8 | - | 2023 | ya | - | - |
| RTX 4060 laptop | laptop | Ada Lovelace | AD107 | 3072 | 4 | - | - | 8 | GDDR6 | 128 | 256 | - | - | ya | 115 | 4.0 x8 | - | 2023 | ya | - | - |
| RTX 3070 laptop | laptop | Ampere | GA104 | 5120 | 3 | - | - | 8 | GDDR6 | 256 | 448 | - | - | tidak | 125 | 4.0 x16 | - | 2021 | ya | - | - |
| RTX 3060 laptop | laptop | Ampere | GA106 | 3840 | 3 | - | - | 6 | GDDR6 | 192 | 336 | - | - | tidak | 115 | 4.0 x16 | - | 2021 | ya | - | - |
| RTX PRO 4000 Mobile | laptop workstation | Blackwell | GB205 | 7680 | 5 | - | - | 16 | GDDR7 | 192 | - | - | - | ya | 110 | 5.0 x16 | - | 2025 | ya | - | - |
| RTX PRO 4000 SFF | workstation kecil | Blackwell | GB203 | 8960 | 5 | - | - | 24 | GDDR7 ECC | 192 | 432 | - | - | ya | 70 | 5.0 x8 | - | 2025 | ya | - | - |
| RTX PRO 2000 | workstation | Blackwell | GB206 | 4352 | 5 | - | - | 16 | GDDR7 ECC | 128 | 288 | - | - | ya | 70 | 5.0 x8 | - | 2025 | ya | - | - |
| RTX 6000D | data center (China); VRAM/bandwidth/TFLOPS dari daftar Vast | Blackwell | GB202 | - | 5 | - | - | 84 | GDDR7 | - | 1222 | 77.6 | - | ya | - | 5.0 x16 | - | 2025 | ya | - | - |
| RTX A3000 laptop | laptop workstation | Ampere | GA104 | 4096 | 3 | - | - | 6 | GDDR6 | 192 | 264 | - | - | tidak | 130 | 4.0 x16 | - | 2021 | ya | - | - |
| CMP 170HX | penambang (tensor dibatasi) | Ampere | GA100 | 4480 | 3 | 1140 | 1410 | 8 | HBM2e | 4096 | 1493 | 6.3 | - | tidak | 250 | 1.1 x4 | - | 2021 | ya | - | - |
| Tesla K80 | data center (2 GPU 12 GB) | Kepler | 2x GK210 | 4992 | - | 562 | 875 | 24 | GDDR5 | 768 | 480 | 8.7 | - | tidak | 300 | 3.0 x16 | - | 2014 | ya | - | - |
| Tesla P40 | data center | Pascal | GP102 | 3840 | - | 1303 | 1531 | 24 | GDDR5 | 384 | 346 | 11.8 | - | tidak | 250 | 3.0 x16 | - | 2016 | ya | - | - |
| Tesla M40 | data center (12/24 GB) | Maxwell | GM200 | 3072 | - | 948 | 1114 | 24 | GDDR5 | 384 | 288 | 6.8 | - | tidak | 250 | 3.0 x16 | - | 2015 | ya | - | - |
| Tesla P4 | data center | Pascal | GP104 | 2560 | - | 886 | 1114 | 8 | GDDR5 | 256 | 192 | 5.5 | - | tidak | 75 | 3.0 x16 | - | 2016 | ya | - | - |
| GTX 1660 Ti | konsumen | Turing | TU116 | 1536 | - | 1500 | 1770 | 6 | GDDR6 | 192 | 288 | 5.4 | - | tidak | 120 | 3.0 x16 | - | 2019 | ya | - | - |
| GTX 1660 SUPER | konsumen | Turing | TU116 | 1408 | - | 1530 | 1785 | 6 | GDDR6 | 192 | 336 | 5.0 | - | tidak | 125 | 3.0 x16 | - | 2019 | ya | - | - |
| GTX 1660 | konsumen | Turing | TU116 | 1408 | - | 1530 | 1785 | 6 | GDDR5 | 192 | 192 | 5.0 | - | tidak | 120 | 3.0 x16 | - | 2019 | ya | - | - |
| GTX 1650 Ti | laptop | Turing | TU117 | 1024 | - | 1350 | 1485 | 4 | GDDR6 | 128 | 192 | 3.0 | - | tidak | 55 | 3.0 x16 | - | 2020 | ya | - | - |
| GTX 1650 SUPER | konsumen | Turing | TU116 | 1280 | - | 1530 | 1725 | 4 | GDDR6 | 128 | 192 | 4.4 | - | tidak | 100 | 3.0 x16 | - | 2019 | ya | - | - |
| GTX 1650 | konsumen | Turing | TU117 | 896 | - | 1485 | 1665 | 4 | GDDR5 | 128 | 128 | 3.0 | - | tidak | 75 | 3.0 x16 | - | 2019 | ya | - | - |
| GTX 1080 Ti | konsumen | Pascal | GP102 | 3584 | - | 1480 | 1582 | 11 | GDDR5X | 352 | 484 | 11.3 | - | tidak | 250 | 3.0 x16 | - | 2017 | ya | - | - |
| GTX 1080 | konsumen | Pascal | GP104 | 2560 | - | 1607 | 1733 | 8 | GDDR5X | 256 | 320 | 8.9 | - | tidak | 180 | 3.0 x16 | - | 2016 | ya | - | - |
| GTX 1070 Ti | konsumen | Pascal | GP104 | 2432 | - | 1607 | 1683 | 8 | GDDR5 | 256 | 256 | 8.2 | - | tidak | 180 | 3.0 x16 | - | 2017 | ya | - | - |
| GTX 1070 | konsumen | Pascal | GP104 | 1920 | - | 1506 | 1683 | 8 | GDDR5 | 256 | 256 | 6.5 | - | tidak | 150 | 3.0 x16 | - | 2016 | ya | - | - |
| GTX 1060 | konsumen (3/6 GB) | Pascal | GP106 | 1280 | - | 1506 | 1708 | 6 | GDDR5 | 192 | 192 | 4.4 | - | tidak | 120 | 3.0 x16 | - | 2016 | ya | - | - |
| GTX 1050 Ti | konsumen | Pascal | GP107 | 768 | - | 1290 | 1392 | 4 | GDDR5 | 128 | 112 | 2.1 | - | tidak | 75 | 3.0 x16 | - | 2016 | ya | - | - |
| GTX 1050 | konsumen | Pascal | GP107 | 640 | - | 1354 | 1455 | 2 | GDDR5 | 128 | 112 | 1.9 | - | tidak | 75 | 3.0 x16 | - | 2016 | ya | - | - |
| GTX 970 | konsumen | Maxwell | GM204 | 1664 | - | 1050 | 1178 | 4 | GDDR5 | 256 | 224 | 3.9 | - | tidak | 145 | 3.0 x16 | - | 2014 | ya | - | - |
| GTX 750 Ti | konsumen | Maxwell | GM107 | 640 | - | 1020 | 1085 | 2 | GDDR5 | 128 | 86 | 1.4 | - | tidak | 60 | 3.0 x16 | - | 2014 | ya | - | - |
| Quadro P6000 | workstation | Pascal | GP102 | 3840 | - | 1506 | 1645 | 24 | GDDR5X | 384 | 432 | 12.6 | - | tidak | 250 | 3.0 x16 | - | 2016 | ya | - | - |
| Quadro P5000 | workstation | Pascal | GP104 | 2560 | - | 1607 | 1733 | 16 | GDDR5X | 256 | 288 | 8.9 | - | tidak | 180 | 3.0 x16 | - | 2016 | ya | - | - |
| Quadro P4000 | workstation | Pascal | GP104 | 1792 | - | 1202 | 1480 | 8 | GDDR5 | 256 | 243 | 5.3 | - | tidak | 105 | 3.0 x16 | - | 2017 | ya | - | - |
| Quadro P2000 | workstation | Pascal | GP106 | 1024 | - | 1076 | 1480 | 5 | GDDR5 | 160 | 140 | 3.0 | - | tidak | 75 | 3.0 x16 | - | 2017 | ya | - | - |
| P106-100 | penambang | Pascal | GP106 | 1280 | - | 1506 | 1708 | 6 | GDDR5 | 192 | 192 | 4.4 | - | tidak | 120 | 1.1 x4 | - | 2017 | ya | - | - |
| P104-100 | penambang | Pascal | GP104 | 1920 | - | 1607 | 1733 | 8 | GDDR5X | 256 | 320 | 6.7 | - | tidak | 180 | 1.1 x4 | - | 2017 | ya | - | - |
| Titan X | konsumen premium | Pascal | GP102 | 3584 | - | 1417 | 1531 | 12 | GDDR5X | 384 | 480 | 11.0 | - | tidak | 250 | 3.0 x16 | - | 2016 | ya | - | - |
| Titan Xp | konsumen premium | Pascal | GP102 | 3840 | - | 1405 | 1582 | 12 | GDDR5X | 384 | 548 | 12.1 | - | tidak | 250 | 3.0 x16 | - | 2017 | ya | - | - |

## CPU

| CPU | Kelas | Arsitektur | Core | Thread | Base GHz | Boost GHz | L3 MB | TDP W | Memori | Jalur PCIe | Socket | Rilis | Ada di Vast | Pernah disewa |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| AMD EPYC 7282 | server | Zen 2 (Rome) | 16 | 32 | 2.8 | 3.2 | 64 | 120 | DDR4-2667 8 kanal | 4.0 x128 | SP3 | 2019 | ya | - |
| AMD EPYC 7302 | server | Zen 2 (Rome) | 16 | 32 | 3.0 | 3.3 | 128 | 155 | DDR4-3200 8 kanal | 4.0 x128 | SP3 | 2019 | ya | - |
| AMD EPYC 7343 | server | Zen 3 (Milan) | 16 | 32 | 3.2 | 3.9 | 128 | 190 | DDR4-3200 8 kanal | 4.0 x128 | SP3 | 2021 | ya | - |
| AMD EPYC 7352 | server | Zen 2 (Rome) | 24 | 48 | 2.3 | 3.2 | 128 | 155 | DDR4-3200 8 kanal | 4.0 x128 | SP3 | 2019 | ya | - |
| AMD EPYC 7402 | server | Zen 2 (Rome) | 24 | 48 | 2.8 | 3.35 | 128 | 180 | DDR4-3200 8 kanal | 4.0 x128 | SP3 | 2019 | ya | - |
| AMD EPYC 7402P | server | Zen 2 (Rome) | 24 | 48 | 2.8 | 3.35 | 128 | 180 | DDR4-3200 8 kanal | 4.0 x128 | SP3 (1 soket) | 2019 | ya | - |
| AMD EPYC 7413 | server | Zen 3 (Milan) | 24 | 48 | 2.65 | 3.6 | 128 | 180 | DDR4-3200 8 kanal | 4.0 x128 | SP3 | 2021 | ya | - |
| AMD EPYC 7443P | server | Zen 3 (Milan) | 24 | 48 | 2.85 | 4.0 | 128 | 200 | DDR4-3200 8 kanal | 4.0 x128 | SP3 (1 soket) | 2021 | ya | ya |
| AMD EPYC 7452 | server | Zen 2 (Rome) | 32 | 64 | 2.35 | 3.35 | 128 | 155 | DDR4-3200 8 kanal | 4.0 x128 | SP3 | 2019 | ya | - |
| AMD EPYC 7502 | server | Zen 2 (Rome) | 32 | 64 | 2.5 | 3.35 | 128 | 180 | DDR4-3200 8 kanal | 4.0 x128 | SP3 | 2019 | ya | - |
| AMD EPYC 7513 | server | Zen 3 (Milan) | 32 | 64 | 2.6 | 3.65 | 128 | 200 | DDR4-3200 8 kanal | 4.0 x128 | SP3 | 2021 | ya | - |
| AMD EPYC 7532 | server | Zen 2 (Rome) | 32 | 64 | 2.4 | 3.3 | 256 | 200 | DDR4-3200 8 kanal | 4.0 x128 | SP3 | 2020 | ya | - |
| AMD EPYC 7542 | server | Zen 2 (Rome) | 32 | 64 | 2.9 | 3.4 | 128 | 225 | DDR4-3200 8 kanal | 4.0 x128 | SP3 | 2019 | ya | - |
| AMD EPYC 7543 | server | Zen 3 (Milan) | 32 | 64 | 2.8 | 3.7 | 256 | 225 | DDR4-3200 8 kanal | 4.0 x128 | SP3 | 2021 | ya | - |
| AMD EPYC 7543P | server | Zen 3 (Milan) | 32 | 64 | 2.8 | 3.7 | 256 | 225 | DDR4-3200 8 kanal | 4.0 x128 | SP3 (1 soket) | 2021 | ya | - |
| AMD EPYC 7551P | server | Zen 1 (Naples) | 32 | 64 | 2.0 | 3.0 | 64 | 180 | DDR4-2666 8 kanal | 3.0 x128 | SP3 (1 soket) | 2017 | ya | - |
| AMD EPYC 75F3 | server (frekuensi tinggi) | Zen 3 (Milan) | 32 | 64 | 2.95 | 4.0 | 256 | 280 | DDR4-3200 8 kanal | 4.0 x128 | SP3 | 2021 | ya | - |
| AMD EPYC 7642 | server | Zen 2 (Rome) | 48 | 96 | 2.3 | 3.3 | 256 | 225 | DDR4-3200 8 kanal | 4.0 x128 | SP3 | 2019 | ya | - |
| AMD EPYC 7662 | server | Zen 2 (Rome) | 64 | 128 | 2.0 | 3.3 | 256 | 225 | DDR4-3200 8 kanal | 4.0 x128 | SP3 | 2020 | ya | - |
| AMD EPYC 7663 | server | Zen 3 (Milan) | 56 | 112 | 2.0 | 3.5 | 256 | 240 | DDR4-3200 8 kanal | 4.0 x128 | SP3 | 2021 | ya | ya |
| AMD EPYC 7702 | server | Zen 2 (Rome) | 64 | 128 | 2.0 | 3.35 | 256 | 200 | DDR4-3200 8 kanal | 4.0 x128 | SP3 | 2019 | ya | - |
| AMD EPYC 7713 | server | Zen 3 (Milan) | 64 | 128 | 2.0 | 3.675 | 256 | 225 | DDR4-3200 8 kanal | 4.0 x128 | SP3 | 2021 | ya | - |
| AMD EPYC 7713P | server | Zen 3 (Milan) | 64 | 128 | 2.0 | 3.675 | 256 | 225 | DDR4-3200 8 kanal | 4.0 x128 | SP3 (1 soket) | 2021 | ya | - |
| AMD EPYC 7742 | server | Zen 2 (Rome) | 64 | 128 | 2.25 | 3.4 | 256 | 225 | DDR4-3200 8 kanal | 4.0 x128 | SP3 | 2019 | ya | - |
| AMD EPYC 7763 | server | Zen 3 (Milan) | 64 | 128 | 2.45 | 3.5 | 256 | 280 | DDR4-3200 8 kanal | 4.0 x128 | SP3 | 2021 | ya | ya |
| AMD EPYC 7B12 | server (varian cloud Google, setara 7742) | Zen 2 (Rome) | 64 | 128 | 2.25 | 3.3 | 256 | 240 | DDR4-3200 8 kanal | 4.0 x128 | SP3 | 2020 | ya | - |
| AMD EPYC 7B13 | server | Zen 3 (Milan, varian cloud) | 64 | 128 | 2.45 | 3.5 | 256 | 280 | DDR4-3200 8 kanal | 4.0 x128 | SP3 | 2021 | ya | - |
| AMD EPYC 7D12 | server (varian OEM, angka perkiraan) | Zen 2 (Rome) | 32 | 64 | 1.1 | 2.5 | 128 | - | DDR4-3200 8 kanal | 4.0 x128 | SP3 | 2020 | ya | - |
| AMD EPYC 7K62 | server (varian cloud Tencent) | Zen 2 (Rome) | 48 | 96 | 2.6 | 3.3 | 192 | 225 | DDR4-3200 8 kanal | 4.0 x128 | SP3 | 2020 | ya | - |
| AMD EPYC 7R13 | server (varian cloud AWS) | Zen 3 (Milan) | 48 | 96 | 2.65 | 3.7 | 192 | - | DDR4-3200 8 kanal | 4.0 x128 | SP3 | 2021 | ya | - |
| AMD EPYC 7V12 | server (varian cloud Azure, setara 7742) | Zen 2 (Rome) | 64 | 128 | 2.45 | 3.3 | 256 | 240 | DDR4-3200 8 kanal | 4.0 x128 | SP3 | 2020 | ya | - |
| AMD EPYC 7V13 | server (varian cloud Azure, setara 7763) | Zen 3 (Milan) | 64 | 128 | 2.45 | 3.7 | 256 | 280 | DDR4-3200 8 kanal | 4.0 x128 | SP3 | 2021 | ya | - |
| AMD EPYC 7Y83 | server (varian OEM, angka perkiraan) | Zen 3 (Milan) | 64 | 128 | 2.45 | 3.5 | 256 | - | DDR4-3200 8 kanal | 4.0 x128 | SP3 | 2021 | ya | - |
| AMD EPYC 9124 | server | Zen 4 (Genoa) | 16 | 32 | 3.0 | 3.7 | 64 | 200 | DDR5-4800 12 kanal | 5.0 x128 | SP5 | 2022 | ya | - |
| AMD EPYC 9255 | server | Zen 5 (Turin) | 24 | 48 | 3.25 | 4.3 | 128 | 200 | DDR5-6000 12 kanal | 5.0 x128 | SP5 | 2024 | ya | - |
| AMD EPYC 9354 | server | Zen 4 (Genoa) | 32 | 64 | 3.25 | 3.8 | 256 | 280 | DDR5-4800 12 kanal | 5.0 x128 | SP5 | 2022 | ya | - |
| AMD EPYC 9355 | server | Zen 5 (Turin) | 32 | 64 | 3.55 | 4.4 | 256 | 280 | DDR5-6000 12 kanal | 5.0 x128 | SP5 | 2024 | ya | - |
| AMD EPYC 9454 | server | Zen 4 (Genoa) | 48 | 96 | 2.75 | 3.8 | 256 | 290 | DDR5-4800 12 kanal | 5.0 x128 | SP5 | 2022 | - | - |
| AMD EPYC 9455 | server | Zen 5 (Turin) | 48 | 96 | 3.15 | 4.4 | 256 | 300 | DDR5-6000 12 kanal | 5.0 x128 | SP5 | 2024 | ya | - |
| AMD EPYC 9474F | server (frekuensi tinggi) | Zen 4 (Genoa) | 48 | 96 | 3.6 | 4.1 | 256 | 360 | DDR5-4800 12 kanal | 5.0 x128 | SP5 | 2022 | ya | - |
| AMD EPYC 9534 | server | Zen 4 (Genoa) | 64 | 128 | 2.45 | 3.7 | 256 | 280 | DDR5-4800 12 kanal | 5.0 x128 | SP5 | 2022 | ya | - |
| AMD EPYC 9554 | server | Zen 4 (Genoa) | 64 | 128 | 3.1 | 3.75 | 256 | 360 | DDR5-4800 12 kanal | 5.0 x128 | SP5 | 2022 | ya | ya |
| AMD EPYC 9555 | server | Zen 5 (Turin) | 64 | 128 | 3.2 | 4.4 | 256 | 360 | DDR5-6000 12 kanal | 5.0 x128 | SP5 | 2024 | ya | - |
| AMD EPYC 9575F | server (frekuensi tinggi) | Zen 5 (Turin) | 64 | 128 | 3.3 | 5.0 | 256 | 400 | DDR5-6000 12 kanal | 5.0 x128 | SP5 | 2024 | ya | - |
| AMD EPYC 9654 | server | Zen 4 (Genoa) | 96 | 192 | 2.4 | 3.7 | 384 | 360 | DDR5-4800 12 kanal | 5.0 x128 | SP5 | 2022 | ya | - |
| AMD EPYC 9655 | server | Zen 5 (Turin) | 96 | 192 | 2.6 | 4.5 | 384 | 400 | DDR5-6000 12 kanal | 5.0 x128 | SP5 | 2024 | ya | - |
| AMD EPYC 9684X | server (3D V-Cache) | Zen 4 (Genoa-X) | 96 | 192 | 2.55 | 3.7 | 1152 | 400 | DDR5-4800 12 kanal | 5.0 x128 | SP5 | 2023 | ya | - |
| AMD EPYC 9754 | server | Zen 4c (Bergamo) | 128 | 256 | 2.25 | 3.1 | 256 | 360 | DDR5-4800 12 kanal | 5.0 x128 | SP5 | 2023 | ya | - |
| AMD EPYC 9755 | server | Zen 5 (Turin) | 128 | 256 | 2.7 | 4.1 | 512 | 500 | DDR5-6000 12 kanal | 5.0 x128 | SP5 | 2024 | ya | - |
| AMD EPYC 9B14 | server (varian cloud Google, setara 9654) | Zen 4 (Genoa) | 96 | 192 | 2.6 | 3.7 | 384 | - | DDR5-4800 12 kanal | 5.0 x128 | SP5 | 2023 | ya | - |
| AMD EPYC 9J14 | server (varian cloud Oracle, setara 9654) | Zen 4 (Genoa) | 96 | 192 | 2.6 | 3.7 | 384 | - | DDR5-4800 12 kanal | 5.0 x128 | SP5 | 2023 | ya | - |
| AMD EPYC 9K84 | server (varian cloud, angka perkiraan) | Zen 4 (Genoa) | 96 | 192 | 2.6 | 3.7 | 384 | - | DDR5-4800 12 kanal | 5.0 x128 | SP5 | 2023 | ya | - |
| AMD EPYC 9R14 | server (varian cloud AWS, setara 9654) | Zen 4 (Genoa) | 96 | 192 | 2.6 | 3.7 | 384 | - | DDR5-4800 12 kanal | 5.0 x128 | SP5 | 2023 | ya | - |
| AMD EPYC 9V74 | server (varian cloud Azure) | Zen 4 (Genoa) | 80 | 160 | 2.6 | 3.7 | 320 | - | DDR5-4800 12 kanal | 5.0 x128 | SP5 | 2023 | ya | - |
| AMD Ryzen 5 3600 | desktop | Zen 2 | 6 | 12 | 3.6 | 4.2 | 32 | 65 | DDR4-3200 2 kanal | 4.0 x24 | AM4 | 2019 | - | ya |
| AMD Ryzen 5 5600X | desktop | Zen 3 | 6 | 12 | 3.7 | 4.6 | 32 | 65 | DDR4-3200 2 kanal | 4.0 x24 | AM4 | 2020 | ya | - |
| AMD Ryzen 7 5700X | desktop | Zen 3 | 8 | 16 | 3.4 | 4.6 | 32 | 65 | DDR4-3200 2 kanal | 4.0 x24 | AM4 | 2022 | - | ya |
| AMD Ryzen 7 5800X | desktop | Zen 3 | 8 | 16 | 3.8 | 4.7 | 32 | 105 | DDR4-3200 2 kanal | 4.0 x24 | AM4 | 2020 | ya | - |
| AMD Ryzen 7 7800X3D | desktop (3D V-Cache) | Zen 4 | 8 | 16 | 4.2 | 5.0 | 96 | 120 | DDR5-5200 2 kanal | 5.0 x28 | AM5 | 2023 | ya | - |
| AMD Ryzen 9 5900XT | desktop | Zen 3 | 16 | 32 | 3.3 | 4.8 | 64 | 105 | DDR4-3200 2 kanal | 4.0 x24 | AM4 | 2024 | ya | - |
| AMD Ryzen 9 5950X | desktop | Zen 3 | 16 | 32 | 3.4 | 4.9 | 64 | 105 | DDR4-3200 2 kanal | 4.0 x24 | AM4 | 2020 | - | - |
| AMD Ryzen 9 7900 | desktop | Zen 4 | 12 | 24 | 3.7 | 5.4 | 64 | 65 | DDR5-5200 2 kanal | 5.0 x28 | AM5 | 2023 | - | ya |
| AMD Ryzen 9 7900X | desktop | Zen 4 | 12 | 24 | 4.7 | 5.6 | 64 | 170 | DDR5-5200 2 kanal | 5.0 x28 | AM5 | 2022 | ya | - |
| AMD Ryzen 9 7950X | desktop | Zen 4 | 16 | 32 | 4.5 | 5.7 | 64 | 170 | DDR5-5200 2 kanal | 5.0 x28 | AM5 | 2022 | - | - |
| AMD Ryzen 9 7950X3D | desktop (3D V-Cache) | Zen 4 | 16 | 32 | 4.2 | 5.7 | 128 | 120 | DDR5-5200 2 kanal | 5.0 x28 | AM5 | 2023 | ya | - |
| AMD Ryzen 9 9950X | desktop | Zen 5 | 16 | 32 | 4.3 | 5.7 | 64 | 170 | DDR5-5600 2 kanal | 5.0 x28 | AM5 | 2024 | ya | - |
| AMD Ryzen 9 9950X3D | desktop | Zen 5 | 16 | 32 | 4.3 | 5.7 | 128 | 170 | DDR5-5600 2 kanal | 5.0 x28 | AM5 | 2025 | ya | ya |
| AMD Ryzen Threadripper 7960X | workstation | Zen 4 | 24 | 48 | 4.2 | 5.3 | 128 | 350 | DDR5-5200 4 kanal | 5.0 x48 | sTR5 | 2023 | - | - |
| AMD Ryzen Threadripper 9960X | workstation | Zen 5 | 24 | 48 | 4.2 | 5.4 | 128 | 350 | DDR5-6400 4 kanal | 5.0 x80 | sTR5 | 2025 | ya | - |
| AMD Ryzen Threadripper PRO 3955WX | workstation | Zen 2 | 16 | 32 | 3.9 | 4.3 | 64 | 280 | DDR4-3200 8 kanal | 4.0 x128 | sWRX8 | 2020 | ya | - |
| AMD Ryzen Threadripper PRO 3995WX | workstation | Zen 2 | 64 | 128 | 2.7 | 4.2 | 256 | 280 | DDR4-3200 8 kanal | 4.0 x128 | sWRX8 | 2020 | ya | ya |
| AMD Ryzen Threadripper PRO 5945WX | workstation | Zen 3 | 12 | 24 | 4.1 | 4.5 | 64 | 280 | DDR4-3200 8 kanal | 4.0 x128 | sWRX8 | 2022 | ya | - |
| AMD Ryzen Threadripper PRO 5955WX | workstation | Zen 3 | 16 | 32 | 4.0 | 4.5 | 64 | 280 | DDR4-3200 8 kanal | 4.0 x128 | sWRX8 | 2022 | ya | - |
| AMD Ryzen Threadripper PRO 5975WX | workstation | Zen 3 | 32 | 64 | 3.6 | 4.5 | 128 | 280 | DDR4-3200 8 kanal | 4.0 x128 | sWRX8 | 2022 | - | - |
| AMD Ryzen Threadripper PRO 7955WX | workstation | Zen 4 | 16 | 32 | 4.5 | 5.3 | 64 | 350 | DDR5-5200 8 kanal | 5.0 x128 | sTR5 | 2023 | ya | - |
| AMD Ryzen Threadripper PRO 7975WX | workstation | Zen 4 | 32 | 64 | 4.0 | 5.3 | 128 | 350 | DDR5-5200 8 kanal | 5.0 x128 | sTR5 | 2023 | ya | - |
| AMD Ryzen Threadripper PRO 9975WX | workstation | Zen 5 | 32 | 64 | 4.0 | 5.4 | 128 | 350 | DDR5-6400 8 kanal | 5.0 x128 | sTR5 | 2025 | ya | - |
| ARM Cortex-A725 | ARM (mis. Grace/GB10 pendamping) | Armv9.2 (core efisiensi-performa) | - | - | - | - | - | - | - | - | - | 2024 | ya | - |
| ARM Neoverse-V2 | server ARM (GH200/GB200) | Armv9 (NVIDIA Grace) | 72 | 72 | 3.1 | 3.1 | 114 | 250 | LPDDR5X | 5.0 x64 | Grace | 2023 | ya | - |
| Intel Core Ultra 5 245K | desktop | Arrow Lake | 14 | 14 | 4.2 | 5.2 | 24 | 125 | DDR5-6400 2 kanal | 5.0 x20 + 4.0 x4 | LGA1851 | 2024 | ya | - |
| Intel Core i5-14600KF | desktop | Raptor Lake Refresh | 14 | 20 | 3.5 | 5.3 | 24 | 125 | DDR5-5600 2 kanal | 5.0 x16 + 4.0 x4 | LGA1700 | 2023 | ya | - |
| Intel Core i7-12700K | desktop | Alder Lake | 12 | 20 | 3.6 | 5.0 | 25 | 125 | DDR5-4800 2 kanal | 5.0 x16 + 4.0 x4 | LGA1700 | 2021 | ya | - |
| Intel Core i7-8700 | desktop | Coffee Lake | 6 | 12 | 3.2 | 4.6 | 12 | 65 | DDR4-2666 2 kanal | 3.0 x16 | LGA1151 | 2017 | - | ya |
| Intel Core i9-12900K | desktop | Alder Lake | 16 | 24 | 3.2 | 5.2 | 30 | 125 | DDR5-4800 2 kanal | 5.0 x16 + 4.0 x4 | LGA1700 | 2021 | - | - |
| Intel Core i9-13900K | desktop | Raptor Lake | 24 | 32 | 3.0 | 5.8 | 36 | 125 | DDR5-5600 2 kanal | 5.0 x16 + 4.0 x4 | LGA1700 | 2022 | - | - |
| Intel Core i9-14900K | desktop | Raptor Lake Refresh | 24 | 32 | 3.2 | 6.0 | 36 | 125 | DDR5-5600 2 kanal | 5.0 x16 + 4.0 x4 | LGA1700 | 2023 | - | - |
| Intel Xeon 6776P | server | Granite Rapids | 64 | 128 | 2.3 | 3.9 | 336 | 350 | DDR5-6400 8 kanal | 5.0 x88 | LGA4710 | 2025 | ya | - |
| Intel Xeon E5-2673 v4 | server (varian cloud Azure) | Broadwell | 20 | 40 | 2.3 | 3.5 | 50 | 135 | DDR4-2400 4 kanal | 3.0 x40 | LGA2011-3 | 2016 | ya | - |
| Intel Xeon E5-2680 v3 | server | Haswell | 12 | 24 | 2.5 | 3.3 | 30 | 120 | DDR4-2133 4 kanal | 3.0 x40 | LGA2011-3 | 2014 | ya | - |
| Intel Xeon E5-2680 v4 | server | Broadwell | 14 | 28 | 2.4 | 3.3 | 35 | 120 | DDR4-2400 4 kanal | 3.0 x40 | LGA2011-3 | 2016 | ya | - |
| Intel Xeon E5-2683 v4 | server | Broadwell | 16 | 32 | 2.1 | 3.0 | 40 | 120 | DDR4-2400 4 kanal | 3.0 x40 | LGA2011-3 | 2016 | ya | ya |
| Intel Xeon E5-2690 v3 | server | Haswell | 12 | 24 | 2.6 | 3.5 | 30 | 135 | DDR4-2133 4 kanal | 3.0 x40 | LGA2011-3 | 2014 | ya | - |
| Intel Xeon E5-2697A v4 | server | Broadwell | 16 | 32 | 2.6 | 3.6 | 40 | 145 | DDR4-2400 4 kanal | 3.0 x40 | LGA2011-3 | 2016 | ya | - |
| Intel Xeon Gold 6133 | server (varian OEM) | Skylake-SP | 20 | 40 | 2.5 | 3.0 | 27.5 | 150 | DDR4-2666 6 kanal | 3.0 x48 | LGA3647 | 2017 | ya | - |
| Intel Xeon Gold 6154 | server | Skylake-SP | 18 | 36 | 3.0 | 3.7 | 24.75 | 200 | DDR4-2666 6 kanal | 3.0 x48 | LGA3647 | 2017 | ya | - |
| Intel Xeon Gold 6226 | server | Cascade Lake | 12 | 24 | 2.7 | 3.7 | 19.25 | 125 | DDR4-2933 6 kanal | 3.0 x48 | LGA3647 | 2019 | ya | - |
| Intel Xeon Gold 6248 | server | Cascade Lake | 20 | 40 | 2.5 | 3.9 | 27.5 | 150 | DDR4-2933 6 kanal | 3.0 x48 | LGA3647 | 2019 | ya | - |
| Intel Xeon Gold 6248R | server | Cascade Lake | 24 | 48 | 3.0 | 4.0 | 35.75 | 205 | DDR4-2933 6 kanal | 3.0 x48 | LGA3647 | 2020 | ya | - |
| Intel Xeon Gold 6326 | server | Ice Lake-SP | 16 | 32 | 2.9 | 3.5 | 24 | 185 | DDR4-3200 8 kanal | 4.0 x64 | LGA4189 | 2021 | ya | - |
| Intel Xeon Gold 6330 | server | Ice Lake-SP | 28 | 56 | 2.0 | 3.1 | 42 | 205 | DDR4-2933 8 kanal | 4.0 x64 | LGA4189 | 2021 | ya | - |
| Intel Xeon Gold 6338 | server | Ice Lake-SP | 32 | 64 | 2.0 | 3.2 | 48 | 205 | DDR4-3200 8 kanal | 4.0 x64 | LGA4189 | 2021 | ya | - |
| Intel Xeon Gold 6342 | server | Ice Lake-SP | 24 | 48 | 2.8 | 3.5 | 36 | 230 | DDR4-3200 8 kanal | 4.0 x64 | LGA4189 | 2021 | - | ya |
| Intel Xeon Gold 6530 | server | Emerald Rapids | 32 | 64 | 2.1 | 4.0 | 160 | 270 | DDR5-4800 8 kanal | 5.0 x80 | LGA4677 | 2023 | ya | - |
| Intel Xeon Gold 6548Y+ | server | Emerald Rapids | 32 | 64 | 2.5 | 4.1 | 60 | 250 | DDR5-5200 8 kanal | 5.0 x80 | LGA4677 | 2023 | - | - |
| Intel Xeon Platinum 8352V | server | Ice Lake-SP | 36 | 72 | 2.1 | 3.5 | 54 | 195 | DDR4-2933 8 kanal | 4.0 x64 | LGA4189 | 2021 | ya | - |
| Intel Xeon Platinum 8358 | server | Ice Lake-SP | 32 | 64 | 2.6 | 3.4 | 48 | 250 | DDR4-3200 8 kanal | 4.0 x64 | LGA4189 | 2021 | - | - |
| Intel Xeon Platinum 8380 | server | Ice Lake-SP | 40 | 80 | 2.3 | 3.4 | 60 | 270 | DDR4-3200 8 kanal | 4.0 x64 | LGA4189 | 2021 | ya | - |
| Intel Xeon Platinum 8469C | server (varian cloud Alibaba) | Sapphire Rapids | 48 | 96 | 2.6 | 3.8 | 97.5 | 350 | DDR5-4800 8 kanal | 5.0 x80 | LGA4677 | 2023 | ya | - |
| Intel Xeon Platinum 8480+ | server | Sapphire Rapids | 56 | 112 | 2.0 | 3.8 | 105 | 350 | DDR5-4800 8 kanal | 5.0 x80 | LGA4677 | 2023 | ya | - |
| Intel Xeon Platinum 8481C | server (varian cloud Google, setara 8480+) | Sapphire Rapids | 56 | 112 | 2.0 | 3.8 | 105 | 350 | DDR5-4800 8 kanal | 5.0 x80 | LGA4677 | 2023 | ya | - |
| Intel Xeon Platinum 8490H | server | Sapphire Rapids | 60 | 120 | 1.9 | 3.5 | 112.5 | 350 | DDR5-4800 8 kanal | 5.0 x80 | LGA4677 | 2023 | ya | - |
| Intel Xeon Platinum 8558 | server | Emerald Rapids | 48 | 96 | 2.1 | 4.0 | 260 | 330 | DDR5-5200 8 kanal | 5.0 x80 | LGA4677 | 2023 | ya | - |
| Intel Xeon Platinum 8559C | server (varian cloud AWS) | Emerald Rapids | 48 | 96 | 2.0 | 3.8 | 320 | 350 | DDR5-5600 8 kanal | 5.0 x80 | LGA4677 | 2024 | ya | - |
| Intel Xeon Platinum 8562Y+ | server | Emerald Rapids | 32 | 64 | 2.8 | 4.1 | 60 | 300 | DDR5-5600 8 kanal | 5.0 x80 | LGA4677 | 2023 | ya | - |
| Intel Xeon Platinum 8568Y+ | server | Emerald Rapids | 48 | 96 | 2.3 | 4.0 | 300 | 350 | DDR5-5600 8 kanal | 5.0 x80 | LGA4677 | 2023 | ya | - |
| Intel Xeon Platinum 8570 | server | Emerald Rapids | 56 | 112 | 2.1 | 4.0 | 300 | 350 | DDR5-5600 8 kanal | 5.0 x80 | LGA4677 | 2023 | ya | - |
| Intel Xeon Platinum 8580 | server | Emerald Rapids | 60 | 120 | 2.0 | 4.0 | 300 | 350 | DDR5-5600 8 kanal | 5.0 x80 | LGA4677 | 2023 | ya | - |
| Intel Xeon Platinum 8592+ | server | Emerald Rapids | 64 | 128 | 1.9 | 3.9 | 320 | 350 | DDR5-5600 8 kanal | 5.0 x80 | LGA4677 | 2023 | ya | - |
| Intel Xeon Silver 4314 | server | Ice Lake-SP | 16 | 32 | 2.4 | 3.4 | 24 | 135 | DDR4-2667 8 kanal | 4.0 x64 | LGA4189 | 2021 | ya | - |

Tidak bisa dicatat (nama di Vast tidak lengkap): AMD Eng Sample: 100-000000425_37/24_N (contoh teknik, tanpa lembar data); Xeon® (nama tidak lengkap)
