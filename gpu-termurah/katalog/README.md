# Katalog spesifikasi GPU dan CPU untuk sewa GPU

Sumber: Studio Animasi AI, 6 Des 2026. Untuk dipakai semua agen saat memilih mesin render video atau latih LoRA.

- `spek_gpu.json`: spesifikasi referensi tiap GPU (lembar data resmi). `alias` memetakan nama di RunPod/Vast ke kunci tabel.
- `spek_cpu.json`: spesifikasi referensi CPU yang sering ada di mesin sewa. `dipakai: true` = pernah kita sewa.
- `runpod_gpu_2026-12-06.json`: semua GPU RunPod hari itu, termasuk yang stok kosong: harga Secure/Community, stok, CUDA, data center.
- Per model, bukan per mesin. Model yang pernah disewa punya kolom `terukur` di JSON (clock, VRAM, daya, PCIe hasil ukur nvidia-smi/lscpu). Model baru dari mesin sewa otomatis ditambahkan.
- Kolom `cek` di spek_gpu.json = baris yang sudah dicek ulang ke situs NVIDIA / diukur nvidia-smi. Baris lain dari pengetahuan lembar data, belum dicek satu-satu.
- Vast.ai: belum ada snapshot daftar penawaran (kuota pencarian harian habis, 6 Des 2026). Ditambahkan setelah kuota reset.

## GPU (spesifikasi + harga RunPod 6 Des 2026)

| GPU | Arsitektur | Chip | CUDA core | Tensor gen | Base MHz | Boost MHz | VRAM | Tipe | Bus bit | Bandwidth GB/s | FP32 TFLOPS | FP16 tensor TFLOPS (dense) | FP8 | TDP W | PCIe | NVLink | Rilis | RunPod Secure $/jam (stok) | RunPod Community $/jam (stok) |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| RTX 3070 | Ampere | GA104 | 5888 | 3 | 1500 | 1725 | 8 | GDDR6 | 256 | 448 | 20.3 | 81 | tidak | 220 | 4.0 x16 | - | 2020 | - | 0.13 (LOW) |
| RTX 3080 | Ampere | GA102 | 8704 | 3 | 1440 | 1710 | 10 | GDDR6X | 320 | 760 | 29.8 | 119 | tidak | 320 | 4.0 x16 | - | 2020 | - | 0.17 (NONE) |
| RTX 3080 Ti | Ampere | GA102 | 10240 | 3 | 1365 | 1665 | 12 | GDDR6X | 384 | 912 | 34.1 | 136 | tidak | 350 | 4.0 x16 | - | 2021 | - | 0.18 (NONE) |
| RTX 3090 | Ampere | GA102 | 10496 | 3 | 1395 | 1695 | 24 | GDDR6X | 384 | 936 | 35.6 | 142 | tidak | 350 | 4.0 x16 | 3.0 (2 kartu) | 2020 | 0.5 (LOW) | 0.22 (LOW) |
| RTX 3090 Ti | Ampere | GA102 | 10752 | 3 | 1560 | 1860 | 24 | GDDR6X | 384 | 1008 | 40.0 | 160 | tidak | 450 | 4.0 x16 | 3.0 (2 kartu) | 2022 | 0.46 (NONE) | 0.27 (LOW) |
| RTX 4070 Ti | Ada Lovelace | AD104 | 7680 | 4 | 2310 | 2610 | 12 | GDDR6X | 192 | 504 | 40.1 | 160 | ya | 285 | 4.0 x16 | - | 2023 | 0.5 (NONE) | 0.19 (NONE) |
| RTX 4080 | Ada Lovelace | AD103 | 9728 | 4 | 2205 | 2505 | 16 | GDDR6X | 256 | 717 | 48.7 | 195 | ya | 320 | 4.0 x16 | - | 2022 | 0.5 (NONE) | 0.27 (NONE) |
| RTX 4080 SUPER | Ada Lovelace | AD103 | 10240 | 4 | 2295 | 2550 | 16 | GDDR6X | 256 | 736 | 52.2 | 209 | ya | 320 | 4.0 x16 | - | 2024 | 0.5 (NONE) | 0.28 (NONE) |
| RTX 4090 | Ada Lovelace | AD102 | 16384 | 4 | 2235 | 2520 | 24 | GDDR6X | 384 | 1008 | 82.6 | 330 | ya | 450 | 4.0 x16 | - | 2022 | 0.89 (MEDIUM) | 0.34 (LOW) |
| RTX 5080 | Blackwell | GB203 | 10752 | 5 | 2295 | 2617 | 16 | GDDR7 | 256 | 960 | 56.3 | 225 | ya | 360 | 5.0 x16 | - | 2025 | 0.59 (NONE) | 0.39 (LOW) |
| RTX 5090 | Blackwell | GB202 | 21760 | 5 | 2017 | 2407 | 32 | GDDR7 | 512 | 1792 | 104.8 | 419 | ya | 575 | 5.0 x16 | - | 2025 | 1.39 (LOW) | 0.69 (NONE) |
| RTX A2000 | Ampere | GA106 | 3328 | 3 | 562 | 1200 | 12 | GDDR6 ECC | 192 | 288 | 8.0 | 32 | tidak | 70 | 4.0 x16 | - | 2021 | 0.5 (NONE) | 0.12 (NONE) |
| RTX A4000 | Ampere | GA104 | 6144 | 3 | 735 | 1560 | 16 | GDDR6 ECC | 256 | 448 | 19.2 | 77 | tidak | 140 | 4.0 x16 | - | 2021 | 0.25 (NONE) | 0.17 (NONE) |
| RTX A4500 | Ampere | GA102 | 7168 | 3 | 1050 | 1650 | 20 | GDDR6 ECC | 320 | 640 | 23.7 | 95 | tidak | 200 | 4.0 x16 | 3.0 (2 kartu) | 2021 | 0.25 (LOW) | 0.19 (LOW) |
| RTX A5000 | Ampere | GA102 | 8192 | 3 | 1170 | 1695 | 24 | GDDR6 ECC | 384 | 768 | 27.8 | 111 | tidak | 230 | 4.0 x16 | 3.0 (2 kartu) | 2021 | 0.27 (LOW) | 0.16 (NONE) |
| RTX A6000 | Ampere | GA102 | 10752 | 3 | 1410 | 1800 | 48 | GDDR6 ECC | 384 | 768 | 38.7 | 155 | tidak | 300 | 4.0 x16 | 3.0 (2 kartu) | 2020 | 0.69 (LOW) | 0.33 (NONE) |
| RTX 2000 Ada | Ada Lovelace | AD107 | 2816 | 4 | 1620 | 2130 | 16 | GDDR6 ECC | 128 | 224 | 12.0 | 48 | ya | 70 | 4.0 x8 | - | 2024 | 0.24 (LOW) | 0.5 (NONE) |
| RTX 4000 Ada | Ada Lovelace | AD104 | 6144 | 4 | 1500 | 2175 | 20 | GDDR6 ECC | 160 | 360 | 26.7 | 107 | ya | 130 | 4.0 x16 | - | 2023 | 0.28 (LOW) | 0.2 (LOW) |
| RTX 5000 Ada | Ada Lovelace | AD102 | 12800 | 4 | 1155 | 2550 | 32 | GDDR6 ECC | 256 | 576 | 65.3 | 261 | ya | 250 | 4.0 x16 | - | 2023 | 0.83 (NONE) | 0.49 (LOW) |
| RTX 6000 Ada | Ada Lovelace | AD102 | 18176 | 4 | 915 | 2505 | 48 | GDDR6 ECC | 384 | 960 | 91.1 | 364 | ya | 300 | 4.0 x16 | - | 2022 | 1.09 (LOW) | 0.74 (LOW) |
| RTX PRO 4000 | Blackwell | GB203 | 8960 | 5 | - | 2617 | 24 | GDDR7 ECC | 192 | 672 | 46.9 | 188 | ya | 140 | 5.0 x16 | - | 2025 | 0.57 (LOW) | 0.5 (NONE) |
| RTX PRO 4500 | Blackwell | GB203 | 10496 | 5 | - | 2617 | 32 | GDDR7 ECC | 256 | 896 | 54.9 | 220 | ya | 200 | 5.0 x16 | - | 2025 | 0.72 (HIGH) | 0.34 (NONE) |
| RTX PRO 4500 Server | Blackwell | GB203 | 10496 | 5 | - | - | 32 | GDDR7 ECC | 256 | 800 | - | - | ya | 165 | 5.0 x16 | - | 2025 | 0.72 (LOW) | 0.5 (NONE) |
| RTX PRO 5000 | Blackwell | GB202 | 14080 | 5 | - | 2617 | 48 | GDDR7 ECC | 384 | 1344 | 73.7 | 295 | ya | 300 | 5.0 x16 | - | 2025 | 0.96 (NONE) | 0.82 (LOW) |
| RTX PRO 6000 WS | Blackwell | GB202 | 24064 | 5 | - | 2617 | 96 | GDDR7 ECC | 512 | 1792 | 126.0 | 503 | ya | 600 | 5.0 x16 | - | 2025 | 2.79 (LOW) | 1.69 (NONE) |
| RTX PRO 6000 Max-Q | Blackwell | GB202 | 24064 | 5 | - | 2280 | 96 | GDDR7 ECC | 512 | 1792 | 110.0 | 438 | ya | 300 | 5.0 x16 | - | 2025 | 0.5 (NONE) | 1.64 (NONE) |
| RTX PRO 6000 Server | Blackwell | GB202 | 24064 | 5 | - | 2430 | 96 | GDDR7 ECC | 512 | 1597 | 117.0 | 469 | ya | 600 | 5.0 x16 | - | 2025 | 2.69 (HIGH) | 1.69 (NONE) |
| V100 SXM2 16GB | Volta | GV100 | 5120 | 1 | 1312 | 1530 | 16 | HBM2 | 4096 | 900 | 15.7 | 125 | tidak | 300 | 3.0 x16 | 2.0 | 2017 | - | 0.23 (LOW) |
| L4 | Ada Lovelace | AD104 | 7424 | 4 | 795 | 2040 | 24 | GDDR6 ECC | 192 | 300 | 30.3 | 121 | ya | 72 | 4.0 x16 | - | 2023 | 0.69 (MEDIUM) | 0.44 (NONE) |
| A40 | Ampere | GA102 | 10752 | 3 | 1305 | 1740 | 48 | GDDR6 ECC | 384 | 696 | 37.4 | 150 | tidak | 300 | 4.0 x16 | 3.0 (2 kartu) | 2020 | 0.59 (HIGH) | 0.35 (NONE) |
| L40 | Ada Lovelace | AD102 | 18176 | 4 | 735 | 2490 | 48 | GDDR6 ECC | 384 | 864 | 90.5 | 181 | ya | 300 | 4.0 x16 | - | 2022 | 0.82 (LOW) | 0.69 (LOW) |
| L40S | Ada Lovelace | AD102 | 18176 | 4 | 1110 | 2520 | 48 | GDDR6 ECC | 384 | 864 | 91.6 | 366 | ya | 350 | 4.0 x16 | - | 2023 | 1.09 (LOW) | 0.79 (LOW) |
| A100 SXM4 40GB | Ampere | GA100 | 6912 | 3 | 1095 | 1410 | 40 | HBM2 | 5120 | 1555 | 19.5 | 312 | tidak | 400 | 4.0 x16 | 3.0 600 GB/s | 2020 | - | 1 (LOW) |
| A100 SXM4 80GB | Ampere | GA100 | 6912 | 3 | 1275 | 1410 | 80 | HBM2e | 5120 | 2039 | 19.5 | 312 | tidak | 400 | 4.0 x16 | 3.0 600 GB/s | 2020 | 2.19 (HIGH) | 1.39 (LOW) |
| A100 PCIe 80GB | Ampere | GA100 | 6912 | 3 | 1065 | 1410 | 80 | HBM2e | 5120 | 1935 | 19.5 | 312 | tidak | 300 | 4.0 x16 | 3.0 (bridge) | 2021 | 2.09 (LOW) | 1.19 (NONE) |
| H100 PCIe | Hopper | GH100 | 14592 | 4 | 1125 | 1755 | 80 | HBM2e | 5120 | 2000 | 51.2 | 756 | ya | 350 | 5.0 x16 | 4.0 (bridge) | 2022 | 2.89 (LOW) | 1.99 (NONE) |
| H100 SXM | Hopper | GH100 | 16896 | 4 | 1590 | 1980 | 80 | HBM3 | 5120 | 3350 | 66.9 | 989 | ya | 700 | 5.0 x16 | 4.0 900 GB/s | 2022 | 4.39 (HIGH) | 2.69 (NONE) |
| H100 NVL | Hopper | GH100 | 16896 | 4 | 1080 | 1785 | 94 | HBM3 | 6144 | 3900 | 60.0 | 835 | ya | 400 | 5.0 x16 | 4.0 (bridge) | 2023 | 3.19 (LOW) | 2.59 (LOW) |
| H200 SXM | Hopper | GH100 | 16896 | 4 | 1590 | 1980 | 141 | HBM3e | 6144 | 4800 | 66.9 | 989 | ya | 700 | 5.0 x16 | 4.0 900 GB/s | 2024 | 5.29 (HIGH) | 3.59 (LOW) |
| H200 NVL | Hopper | GH100 | 16896 | 4 | - | 1785 | 141 | HBM3e | 6144 | 4800 | 60.0 | 835 | ya | 600 | 5.0 x16 | 4.0 (bridge) | 2024 | 3.79 (LOW) | 0.5 (NONE) |
| B200 | Blackwell | GB100 x2 | - | 5 | - | - | 180 | HBM3e | 8192 | 8000 | 80.0 | 2250 | ya | 1000 | 5.0 x16 | 5.0 1800 GB/s | 2025 | 8.99 (LOW) | 5.98 (NONE) |
| B300 | Blackwell Ultra | GB110 x2 | - | 5 | - | - | 288 | HBM3e | 8192 | 8000 | 75.0 | 2250 | ya | 1100 | 6.0 x16 | 5.0 1800 GB/s | 2025 | 9.29 (HIGH) / 9.29 (LOW) | 6.94 (NONE) / 6.94 (NONE) |
| MI300X | CDNA 3 | Aqua Vanjaram | 19456 | - | - | 2100 | 192 | HBM3 | 8192 | 5300 | 163.4 | 1307 | ya | 750 | 5.0 x16 | Infinity Fabric | 2023 | 2.39 (LOW) | 0.5 (NONE) |
| MI350X | CDNA 4 | MI350 | 16384 | - | - | 2200 | 288 | HBM3e | 8192 | 8000 | 144.2 | 2300 | ya | 1000 | 5.0 x16 | Infinity Fabric | 2025 | 5.49 (LOW) | 0.5 (NONE) |

## CPU

| CPU | Arsitektur | Core | Thread | Base GHz | Boost GHz | L3 MB | TDP W | Memori | Jalur PCIe | Socket | Rilis | Kelas | Pernah disewa |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| AMD EPYC 7443P | Zen 3 (Milan) | 24 | 48 | 2.85 | 4.0 | 128 | 200 | DDR4-3200 8 kanal | 4.0 x128 | SP3 (1 soket) | 2021 | server | ya |
| AMD EPYC 7542 | Zen 2 (Rome) | 32 | 64 | 2.9 | 3.4 | 128 | 225 | DDR4-3200 8 kanal | 4.0 x128 | SP3 | 2019 | server | - |
| AMD EPYC 7663 | Zen 3 (Milan) | 56 | 112 | 2.0 | 3.5 | 256 | 240 | DDR4-3200 8 kanal | 4.0 x128 | SP3 | 2021 | server | ya |
| AMD EPYC 7742 | Zen 2 (Rome) | 64 | 128 | 2.25 | 3.4 | 256 | 225 | DDR4-3200 8 kanal | 4.0 x128 | SP3 | 2019 | server | - |
| AMD EPYC 7763 | Zen 3 (Milan) | 64 | 128 | 2.45 | 3.5 | 256 | 280 | DDR4-3200 8 kanal | 4.0 x128 | SP3 | 2021 | server | ya |
| AMD EPYC 7B13 | Zen 3 (Milan, varian cloud) | 64 | 128 | 2.45 | 3.5 | 256 | 280 | DDR4-3200 8 kanal | 4.0 x128 | SP3 | 2021 | server | - |
| AMD EPYC 9354 | Zen 4 (Genoa) | 32 | 64 | 3.25 | 3.8 | 256 | 280 | DDR5-4800 12 kanal | 5.0 x128 | SP5 | 2022 | server | - |
| AMD EPYC 9454 | Zen 4 (Genoa) | 48 | 96 | 2.75 | 3.8 | 256 | 290 | DDR5-4800 12 kanal | 5.0 x128 | SP5 | 2022 | server | - |
| AMD EPYC 9554 | Zen 4 (Genoa) | 64 | 128 | 3.1 | 3.75 | 256 | 360 | DDR5-4800 12 kanal | 5.0 x128 | SP5 | 2022 | server | ya |
| AMD EPYC 9654 | Zen 4 (Genoa) | 96 | 192 | 2.4 | 3.7 | 384 | 360 | DDR5-4800 12 kanal | 5.0 x128 | SP5 | 2022 | server | - |
| AMD EPYC 9534 | Zen 4 (Genoa) | 64 | 128 | 2.45 | 3.7 | 256 | 280 | DDR5-4800 12 kanal | 5.0 x128 | SP5 | 2022 | server | - |
| AMD EPYC 9555 | Zen 5 (Turin) | 64 | 128 | 3.2 | 4.4 | 256 | 360 | DDR5-6000 12 kanal | 5.0 x128 | SP5 | 2024 | server | - |
| AMD Ryzen Threadripper PRO 3995WX | Zen 2 | 64 | 128 | 2.7 | 4.2 | 256 | 280 | DDR4-3200 8 kanal | 4.0 x128 | sWRX8 | 2020 | workstation | ya |
| AMD Ryzen Threadripper PRO 5975WX | Zen 3 | 32 | 64 | 3.6 | 4.5 | 128 | 280 | DDR4-3200 8 kanal | 4.0 x128 | sWRX8 | 2022 | workstation | - |
| AMD Ryzen Threadripper 7960X | Zen 4 | 24 | 48 | 4.2 | 5.3 | 128 | 350 | DDR5-5200 4 kanal | 5.0 x48 | sTR5 | 2023 | workstation | - |
| AMD Ryzen 5 3600 | Zen 2 | 6 | 12 | 3.6 | 4.2 | 32 | 65 | DDR4-3200 2 kanal | 4.0 x24 | AM4 | 2019 | desktop | ya |
| AMD Ryzen 7 5700X | Zen 3 | 8 | 16 | 3.4 | 4.6 | 32 | 65 | DDR4-3200 2 kanal | 4.0 x24 | AM4 | 2022 | desktop | ya |
| AMD Ryzen 9 5950X | Zen 3 | 16 | 32 | 3.4 | 4.9 | 64 | 105 | DDR4-3200 2 kanal | 4.0 x24 | AM4 | 2020 | desktop | - |
| AMD Ryzen 9 7900 | Zen 4 | 12 | 24 | 3.7 | 5.4 | 64 | 65 | DDR5-5200 2 kanal | 5.0 x28 | AM5 | 2023 | desktop | ya |
| AMD Ryzen 9 7950X | Zen 4 | 16 | 32 | 4.5 | 5.7 | 64 | 170 | DDR5-5200 2 kanal | 5.0 x28 | AM5 | 2022 | desktop | - |
| AMD Ryzen 9 9950X3D | Zen 5 | 16 | 32 | 4.3 | 5.7 | 128 | 170 | DDR5-5600 2 kanal | 5.0 x28 | AM5 | 2025 | desktop | ya |
| Intel Xeon E5-2683 v4 | Broadwell | 16 | 32 | 2.1 | 3.0 | 40 | 120 | DDR4-2400 4 kanal | 3.0 x40 | LGA2011-3 | 2016 | server | ya |
| Intel Xeon Gold 6342 | Ice Lake-SP | 24 | 48 | 2.8 | 3.5 | 36 | 230 | DDR4-3200 8 kanal | 4.0 x64 | LGA4189 | 2021 | server | ya |
| Intel Xeon Gold 6338 | Ice Lake-SP | 32 | 64 | 2.0 | 3.2 | 48 | 205 | DDR4-3200 8 kanal | 4.0 x64 | LGA4189 | 2021 | server | - |
| Intel Xeon Platinum 8358 | Ice Lake-SP | 32 | 64 | 2.6 | 3.4 | 48 | 250 | DDR4-3200 8 kanal | 4.0 x64 | LGA4189 | 2021 | server | - |
| Intel Xeon Platinum 8480+ | Sapphire Rapids | 56 | 112 | 2.0 | 3.8 | 105 | 350 | DDR5-4800 8 kanal | 5.0 x80 | LGA4677 | 2023 | server | - |
| Intel Xeon Gold 6530 | Emerald Rapids | 32 | 64 | 2.1 | 4.0 | 160 | 270 | DDR5-4800 8 kanal | 5.0 x80 | LGA4677 | 2023 | server | - |
| Intel Xeon Gold 6548Y+ | Emerald Rapids | 32 | 64 | 2.5 | 4.1 | 60 | 250 | DDR5-5200 8 kanal | 5.0 x80 | LGA4677 | 2023 | server | - |
| Intel Core i7-8700 | Coffee Lake | 6 | 12 | 3.2 | 4.6 | 12 | 65 | DDR4-2666 2 kanal | 3.0 x16 | LGA1151 | 2017 | desktop | ya |
| Intel Core i9-12900K | Alder Lake | 16 | 24 | 3.2 | 5.2 | 30 | 125 | DDR5-4800 2 kanal | 5.0 x16 + 4.0 x4 | LGA1700 | 2021 | desktop | - |
| Intel Core i9-13900K | Raptor Lake | 24 | 32 | 3.0 | 5.8 | 36 | 125 | DDR5-5600 2 kanal | 5.0 x16 + 4.0 x4 | LGA1700 | 2022 | desktop | - |
| Intel Core i9-14900K | Raptor Lake Refresh | 24 | 32 | 3.2 | 6.0 | 36 | 125 | DDR5-5600 2 kanal | 5.0 x16 + 4.0 x4 | LGA1700 | 2023 | desktop | - |
