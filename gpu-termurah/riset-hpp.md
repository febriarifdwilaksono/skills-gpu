# Riset HPP (wajib sebelum menyewa)

Pemilik, 6 Des 2026: "wajib riset terlebih dahulu, misalkan voice butuh nya apa aja, misalkan hanya butuh VGA, VGA berapa yang bisa meminimalisir harga jadi nya, terus per batch ini berapa banyak dan jatuh satuannya hitungannya berapa. begitu pun yang lain, harus menghitung dengan detail untuk meminimalisir harga hpp".

Sebelum memakai jalur baru, mengubah setelan jalur, atau memilih GPU untuk pekerjaan yang belum diriset: jawab lima pertanyaan ini dengan angka. Tidak ada angka = ukur dulu dengan satu uji kecil, bukan tebakan.

## 1. Lima pertanyaan riset

1. **Butuh apa saja?** VGA saja, atau CPU juga? Berapa VRAM, inti CPU, disk, versi CUDA/driver? Berapa GB diunduh tiap batch?
2. **Apa yang membatasi kecepatan?** GPU, CPU pengumpan, internet, atau disk? Di atas kelas GPU mana kecepatan tidak naik lagi (plafon)?
3. **VGA mana yang paling menekan harga jadi?** Untuk tiap jenis VGA yang siap: harga satuan = rumus bagian 2, termasuk pasang dan tarif unduhan host. Bukan harga per jam.
4. **Per batch berapa banyak?** Kurva harga satuan menurut isi batch (1, 5, 10, 20, 30, 50, 100, 200). Batas = produksi per hari x lama video boleh menunggu.
5. **Jatuhnya satuan berapa?** Rincian satu satuan: pasang (dibagi isi batch) + kerja + unduhan (dibagi isi batch), dalam $ dan Rp (kurs 18.400). Plus per hari dan per bulan.

## 2. Rumus

```
kerja_per_satuan = menit kerja satu video/klip di VGA itu (dari ukuran nyata, dibatasi plafon jalur)
menit_pasang     = pasang_jalur + unduhGB * 8000 / internet_Mbps / 60
harga_satuan(n)  = harga_per_jam * (menit_pasang / n + kerja_per_satuan) / 60 + unduhGB * tarif_unduhan / n
batas_bawah      = harga_per_jam * kerja_per_satuan / 60          (batch sangat besar)
porsi_pasang(n)  = (bagian pasang + unduhan) / harga_satuan(n)
```

## 3. Memilih isi batch

- Makin besar batch makin murah per satuan, karena pasang dan unduhan dibagi lebih banyak. Tapi video makin lama menunggu.
- Saran = isi terkecil yang kalau digandakan hemat kurang dari 10%.
- Paling banyak `produksi_per_hari x lama_tunggu_maksimal`. Kalau batas tunggu tercapai lebih dulu, ambil isi terbesar yang masih boleh.
- Porsi pasang tinggi (> 50%) = batch terlalu kecil untuk jalur itu. Porsi pasang < 5% = batch lebih besar hampir tidak menghemat; perkecil supaya video tidak menunggu.

## 4. Hasil riset YT-Motion (6 Des 2026, katalog Vast.ai, host terverifikasi)

Produksi nyata 26 Nov-5 Des 2026: ±20 video tegak per hari (semua kanal), Teknik 3D ±2,7 per hari. Narasi nyata 1,1-1,2 menit per video (batch 30 klip = 33 menit narasi; batch 11 klip = 13 menit).

### suara-tts (VoxCPM2)

| Pertanyaan | Jawaban |
|---|---|
| Butuh apa | VGA saja. VRAM 16 GB (model ±5 GB + cache 16 kalimat bersamaan), Ampere ke atas (flash-attn butuh compute 8.0+), CPU 6 inti cukup, disk 60 GB, unduhan ±14 GB per batch |
| Pembatas | Bukan kecepatan GPU: kerja hanya ±0,2-0,4 menit per klip. Yang menentukan biaya pasang (±5 menit + waktu unduh) dan tarif unduhan host |
| VGA terbaik | VGA 16 GB termurah per jam dengan tarif unduhan ±$0/GB dan internet >= 800 Mb/s. Katalog 6 Des: RTX 5060 Ti 16 GB $0,123/jam, RTX 4060 Ti 16 GB $0,143/jam. VGA 24 GB atau lebih kencang tidak menurunkan harga satuan |
| Isi batch | Kurva RTX 5060 Ti: batch 10 Rp42, 20 Rp28, 30 Rp24, 48 Rp20, 100 Rp17, 200 Rp16 per klip. Saran 48 (19 per hari x 2,5 hari tunggu). Porsi pasang+unduhan 29% di batch 48 |
| Harga satuan | ±$0,0011 (Rp20) per klip = pasang $0,0003 + kerja $0,0008 + unduhan $0. Batas bawah ±Rp16. ±Rp400 per hari, ±Rp11.500 per bulan untuk 19 klip per hari |

Pembanding nyata RunPod Community (5 Des): RTX 5080 30 klip $0,139 ($0,0046 = Rp85 per klip); RTX A5000 11 klip $0,031 ($0,0028 = Rp52).

### blender-cycles

| Pertanyaan | Jawaban |
|---|---|
| Butuh apa | CPU pengumpan kencang: 10 inti efektif ke atas, EPYC Zen3/Zen4. VGA sedang, VRAM 16 GB, driver 580+, CUDA 13, disk 80 GB, unduhan ±3 GB |
| Pembatas | CPU. Di atas kelas RTX 2000 Ada (±12 TF) hampir tidak lebih cepat (RTX 2000 Ada 103 bingkai/menit, RTX 4080 SUPER 108). Jatah 5 inti turun ke 65 |
| VGA terbaik | VGA 16 GB termurah per jam dengan CPU >= 10 inti. Katalog 6 Des: RTX 5060 Ti 16 GB $0,169/jam, RTX 4060 Ti 16 GB $0,142/jam |
| Isi batch | Kerja ±32 menit per video jauh di atas pasang ±6,5 menit: batch 1 Rp2.104, 5 Rp1.735, 6 Rp1.719, 10 Rp1.689, 200 Rp1.645. **Batch 5-6 sudah cukup** (hanya ±2% lebih mahal dari 10, video menunggu setengahnya) |
| Harga satuan | ±$0,093 (Rp1.719) per video di batch 6; porsi pasang+unduhan 4%. Yang menekan HPP di sini harga per jam dan CPU, bukan isi batch |

### webgl-chrome

| Pertanyaan | Jawaban |
|---|---|
| Butuh apa | VGA GeForce kelas RTX 3060-3070, VRAM 8 GB, CPU 8 inti berclock tinggi, disk 20 GB, unduhan ±2 GB |
| Pembatas | CPU/clock: di atas RTX 3070 (22 TF) tidak lebih cepat; kartu kerja (A5000/A4000) lebih lambat |
| VGA terbaik | RTX 3070 8 GB $0,076/jam (katalog 6 Des) |
| Isi batch | Pasang setara 2-3 video: batch 5 Rp79, 9 Rp61, 10 Rp58, 20 Rp48, 30 Rp44, 50 Rp41. Saran dibatasi produksi (±3 per hari x 3 hari = 9). Kalau produksi WebGL naik, batch 20-30 hemat 20-30% |
| Harga satuan | ±$0,0033 (Rp61) per video di batch 9 = pasang $0,0007 + kerja $0,0020 + unduhan $0,0006 |

Angka di atas berubah tiap hari mengikuti katalog. Riset terbaru dihitung ulang otomatis tiap hari oleh YT-Motion dan ditulis di `pelajaran-otomatis/yt-motion.md` bagian "Riset HPP terakhir".

## 5. Jalur baru: isi tabel ini dulu

| Pertanyaan | Jawaban (angka + sumber + tanggal) |
|---|---|
| Butuh apa | |
| Pembatas | |
| VGA terbaik | |
| Isi batch | |
| Harga satuan | |

## Rujukan implementasi

YT-Motion `server/vastai.mjs`: `riset`, `saranBatch`, `rincianSatuan`, `JALUR[...].kebutuhan`, `PRODUKSI`. Tampilan: menu GPU Cloud, tab Vast.ai, panel "Riset HPP".

## 6. Riset ulang Vast.ai (YT-Motion, 8 Des 2026): forum + katalog live + data nyata

Permintaan pemilik: semua GPU pindah ke Vast.ai; riset ulang GPU paling menguntungkan HPP untuk suara, 3D WebGL, 3D Blender. Katalog publik `POST /bundles/` 8 Des 2026: 471 mesin terverifikasi, 1 GPU, 36 jenis GPU. Bagian 1-5 tidak diubah; ini tambahan.

### 6a. Koreksi model (dari data nyata dan forum)

| Jalur | Model lama (aplikasi 6 Des) | Data nyata / forum | Koreksi |
|---|---|---|---|
| blender-cycles | 3.171 bingkai per video, 100 bingkai/menit -> kerja 31,7 menit | 6 video nyata 5 Des: rata-rata 1.952 bingkai. Antrean nyata RTX 4080 SUPER + EPYC 7443P jatah 10,2 inti: 137-150 bingkai/menit (uji 120 bingkai hanya 108: uji meremehkan antrean x1,3). GPU terpakai 26-50% | kerja = 1.950 / min(13,7 x min(vCPU, 10) x kelasCPU, 330 x skorOptiX/8000) menit. Kerja ±14 menit, bukan 31,7: **HPP Blender ±separuh perkiraan lama** |
| blender-cycles | GPU di atas 12 TF tidak mempercepat | Forum (iRender, tiket Blender): sampel rendah = tiap bingkai habis di CPU (sinkron adegan, BVH, simpan); GPU menganggur. Satu proses Blender per bagian bingkai menumpuk kerja CPU dan GPU | kelas CPU paling menentukan: Zen3/Zen4/Zen5, Intel 12-14 gen, Core Ultra = 1,0; Intel gen 8-11, tak dikenal = 0,8; Zen2 (EPYC 7xx2, Ryzen 3000), Xeon E5 v2-v4, Xeon Gold/Silver gen 1-3 = 0,55 (nyata 65-78 vs 140) |
| suara-tts | kerja = narasi x 7,5 / min(TF, 90) | VoxCPM2 resmi: RTF RTX 4090 ±0,30 (PyTorch), ±0,13 (Nano-vLLM). Nyata A5000 (mesin nano, 16 kalimat bersamaan): 0,236 menit kerja per menit narasi. Dekode autoregresif dibatasi **bandwidth memori**, bukan TFLOPS | kerja = narasi x 0,236 x 768 / min(bandwidth GB/s, 1000). RTX 4060 Ti (288 GB/s) ±2,7x lebih lambat dari A5000, bukan ±1,3x seperti model TFLOPS |
| webgl-chrome | menit film = 1 | film uji nyata 996-1.136 bingkai = ±0,6 menit | kerja = 0,6 x 1,6 x 20,3 / min(TF, 22) menit, dibagi kelas CPU |
| semua | `dph_total` = harga | `dph_total` hanya memuat disk bawaan ±8 GB | harga = `dph_base` + `storage_cost` x disk / 730 |
| semua | unduh = internet iklan | Studio Animasi AI: iklan 16 Gb/s, nyata 2,7 Gb/s; forum: iklan 1.500, nyata ±100 Mb/s di host tak terverifikasi | unduh nyata = min(iklan x 0,5, 2.700 Mb/s) |

**WebGL di Vast.ai (forum Chromium, dokumen NVIDIA Container Toolkit):** Chrome headless di kontainer tanpa layar sering jatuh ke SwiftShader (CPU). Wajib: `NVIDIA_DRIVER_CAPABILITIES=compute,utility,graphics` (bawaan Docker hanya `compute,utility`, tanpa `graphics` tidak ada Vulkan/EGL), Chrome dengan `--use-angle=vulkan --enable-features=Vulkan --disable-vulkan-surface`, lalu periksa `WEBGL_debug_renderer_info` = NVIDIA. Chrome baru tidak lagi jatuh diam-diam ke SwiftShader kecuali `--enable-unsafe-swiftshader`; tanpa GPU, konteks WebGL gagal.

**Forum tentang Vast.ai (Trustpilot, ulasan 2025-2026):** host murah sering disk/jaringan lambat dan instans tidak stabil; tarif unduhan dan disk ditagih terpisah (disk tetap ditagih saat mesin berhenti); host tak terverifikasi ±20-40% lebih mahal efektif karena putus dan ulang. Sesuai filter bagian 3 vastai.md: terverifikasi wajib, keandalan >= 0,98, hapus (bukan hentikan).

### 6b. Rumus satuan

```
harga_jam   = dph_base + storage_cost * disk / 730
menit_pasang= pasang_jalur + unduhGB * 8000 / min(inet_down * 0,5, 2700) / 60
satuan(n)   = [harga_jam * (menit_pasang / n + kerja) / 60 + unduhGB * inet_down_cost / n] * (1 + 2 * (1 - reliability2))
```

Isi batch: Blender 10 (minimal batch aplikasi), suara 48, WebGL 10.

### 6c. Hasil katalog live 8 Des 2026 (per GPU, host terbaik masing-masing)

**blender-cycles** (lolos 183 dari 471; gugur: VRAM < 16 GB 127, keandalan 48, inti 43, CN 32)

| GPU | Host | $/jam | Bingkai/menit (batas) | Kerja/video | Satuan batch 10 |
|---|---|---|---|---|---|
| RTX 4060 Ti 16 GB | Ryzen 5 5600, 12 vCPU, KR | 0,155 | 137 (CPU) | 14,2 menit | $0,040 (Rp739) |
| RTX 5070 Ti | Ryzen 9 5950X, 16 vCPU, US | 0,231 | 137 (CPU) | 14,2 | $0,060 (Rp1.101) |
| RTX 5060 Ti 16 GB | Xeon E5-2698 v4, UA | 0,138 | 75 (CPU lemah) | 25,9 | $0,063 (Rp1.157) |
| RTX 5080 | Core Ultra 7 265K, JP | 0,248 | 137 (CPU) | 14,2 | $0,064 (Rp1.174) |
| RTX A4000 | EPYC 7C13, EE | 0,177 | 116 (GPU) | 16,9 | $0,064 (Rp1.179) |
| RTX 4080 SUPER | Core Ultra 7 265KF, TH | 0,289 | 137 (CPU) | 14,2 | $0,075 (Rp1.376) |

Urutan host: 739, 1.063, 1.101, 1.157, 1.174 ... ke-10 Rp1.207, ke-20 Rp1.325. Pembanding nyata RunPod 5 Des: $0,099 (Rp1.822) per video.

Kesimpulan: **VGA 16 GB termurah (RTX 4060 Ti / 5060 Ti) di host CPU Zen3 ke atas dengan >= 10 vCPU.** GPU lebih mahal tidak menambah kecepatan karena CPU membatasi; VGA yang sama di host Xeon E5 / Zen2 ±75% lebih mahal per video.

**suara-tts** (lolos 209)

| GPU | Host | $/jam | Tarif unduh $/GB | Kerja/klip | Satuan batch 48 |
|---|---|---|---|---|---|
| RTX 5060 Ti 16 GB | EPYC 7502, VN | 0,123 | 0 | 0,59 menit | $0,0016 (Rp30) |
| RTX 3090 | Ryzen 5 5600, CA | 0,217 | 0 | 0,27 | $0,0017 (Rp32) |
| RTX 4070 Ti SUPER | Xeon E5, HK | 0,148 | 0,0013 | 0,37 | $0,0019 (Rp35) |
| RTX 5080 | Ryzen 5 7600, US | 0,278 | 0,0013 | 0,28 | $0,0023 (Rp43) |
| RTX 4060 Ti 16 GB | Xeon E5, VN | 0,096 | 0,0026 | 0,92 | $0,0026 (Rp48) |

Batch 1 Rp400, 5 Rp98, 20 Rp41, 50 Rp30; batas bawah Rp18-22. Pembanding nyata RunPod: Rp52-85 per klip. Penentu: tarif unduhan 0 + bandwidth memori. RTX 3090 (936 GB/s) hampir sama murah dengan 5060 Ti walau 1,8x harga per jam, dan lebih tahan kalau batch kecil tidak terjadi (batas bawah Rp18 vs Rp22). Hindari host dengan tarif unduhan $0,05/GB: 14 GB = $0,75 per batch = +Rp287 per klip di batch 48.

**webgl-chrome** (lolos 235)

| GPU | Host | $/jam | Kerja/video | Satuan batch 10 |
|---|---|---|---|---|
| RTX 4060 Ti | Xeon E5, VN | 0,085 | 1,3 menit | $0,0031 (Rp57) |
| RTX 5060 Ti | EPYC 7502, VN | 0,112 | 1,3 | $0,0033 (Rp61) |
| RTX 3070 | Xeon E5, VN | 0,088 | 1,4 | $0,0034 (Rp62) |
| RTX 3060 | Xeon E5, VN | 0,072 | 2,3 | $0,0036 (Rp67) |

Selisih antar 20 host teratas kecil (Rp57-74). Risiko terbesar bukan harga tapi WebGL jatuh ke CPU (6a).

### 6d. Per bulan (produksi nyata 26 Nov-5 Des)

| Jalur | Produksi/bulan | HPP terbaik | Per bulan | Pembanding RunPod nyata |
|---|---|---|---|---|
| 3D Blender | ±81 video (2,7/hari) | Rp739-1.200 | Rp60.000-97.000 | ±Rp148.000 (Rp1.822/video) |
| Suara | ±570 klip (19/hari) | Rp30-32 | ±Rp18.000 | Rp30.000-48.000 |
| 3D WebGL | ±90 video (3/hari) | Rp57-62 | ±Rp5.500 | belum ada |

### 6e. Batas keyakinan

- Blender dan WebGL belum pernah dijalankan nyata di Vast.ai; angka kerja dari RunPod + kelas CPU. Batch pertama wajib dicatat (bingkai/menit per host) untuk mengganti perkiraan.
- Skor Blender OptiX per GPU dari sumber publik campuran (+-15%); hanya mempengaruhi GPU lemah (RTX 3060, A4000) yang bisa jadi pembatas.
- Unduh nyata 0,5 x iklan = anggapan. Kalau nyata 0,25 x, suara naik ±Rp3-6 per klip; Blender dan WebGL hampir tidak berubah.
- Katalog Vast berubah per jam; host Rp739 hanya satu. Pilih per hari dengan rumus 6b, bukan nama GPU.

Sumber forum: opendata.blender.org; irendering.net (Cycles low GPU usage); projects.blender.org issue #92601; huggingface.co/openbmb/VoxCPM2; developer.chrome.com/blog/supercharge-web-ai-testing; chromium docs gpu/swiftshader; docs.nvidia.com container-toolkit docker-specialized; trustpilot.com/review/vast.ai; gpunex.com/blog/vast-ai-review-2026.

### 6f. Koreksi 8 Des 2026 (YT-Motion): harga disk

Baris "semua: `dph_total` = harga" di 6a hanya berlaku kalau kueri `/bundles/` **tanpa** `allocated_storage`. Dengan `allocated_storage: <disk GB>` (seperti YT-Motion), `dph_total` sudah memuat disk itu (dicek live: RTX 5060 Ti `dph_total` 0,1129 = `dph_base` + `storage_cost` x 80 / 730). Jadi: kirim `allocated_storage` lalu pakai `dph_total`, atau hitung sendiri dari `dph_base`. Studio Animasi AI (8g vastai.md) membaca `dph_total` tanpa `allocated_storage`, jadi rumusnya benar untuk caranya.

Rumus 6a-6b sudah dipasang di YT-Motion `server/vastai.mjs` (cabang `vast-hpp`): `kelasCpu`, `skorBlender`, `bwGpu`, `unduhNyataMbps`, `ENV_JALUR` (WebGL `NVIDIA_DRIVER_CAPABILITIES=all`).

### 6g. Racikan spek sendiri (YT-Motion, 8 Des 2026)

Data spek CPU/GPU diracik sendiri, tidak hanya memakai katalog Studio: [katalog/racikan_ytmotion_2026-12-08.json](katalog/racikan_ytmotion_2026-12-08.json). Ini tambahan; `spek_cpu.json`/`spek_gpu.json` tetap berlaku untuk yang memakainya.

- **Kelas CPU dari skor satu inti (st), bukan regex keluarga.** kelas = (st / 2600)^2 bila st <= 2600 (EPYC 7443P = 1). Di atasnya naik lurus st/2600, dibatasi 1,25. Paling rendah 0,35. Kuadrat cocok dengan data nyata: Zen2 (st ±2.000) diukur x0,50-0,55, dan rumus memberi 0,56-0,62. Batas 1,25 sengaja hati-hati karena belum ada ukuran nyata host yang lebih cepat dari 7443P.
- **Regex keluarga lama salah kelas.**
  - Xeon gen4/5 (Platinum 8480+/8558/8580, Gold 6530) dianggap lama, padahal kelasnya 0,78-1,16.
  - EPYC 7402P dan 7551P dianggap rata-rata, padahal kelasnya 0,62 dan 0,35.
  - Threadripper PRO 3955WX, Zen2 tetapi clock 4,3 GHz, kelasnya ±1,04.
  - Threadripper 9960X dan Xeon 6776P tidak dikenal.
- **CPU ARM (Cortex-A725 di DGX Spark GB10, Neoverse-V2 di GH200) wajib ditolak** bila image dan program x86-64. Cek `cpu_arch` dan nama CPU.
- **GPU di katalog Vast yang dulu gugur "tidak dikenal", padahal bisa murah:**
  - RTX 4090D, 5090D (termasuk V2), 5880 Ada.
  - RTX PRO 2000/4500/5000/6000 (WS/S/Max-Q), RTX 6000D.
  - A10G.
  - A30: Ampere 8.0, 24 GB, 933 GB/s. Cocok untuk suara VoxCPM2 yang dibatasi bandwidth.
- **Cek live 8 Des malam setelah racikan:**
  - Blender: RTX 4060 Ti $0,142/jam 8 vCPU, ±Rp801/video (batch 10).
  - Suara: ±Rp43/klip (batch 48).
  - WebGL: RTX 4060 Ti, ±Rp68/video.
- **Sisa 47 nama GPU sengaja ditolak:**
  - Pascal/Maxwell/Kepler: tidak ada flash-attn (compute < 8.0) dan tidak ada RT core.
  - Laptop dan Mobile.
  - Superchip ARM.
  - CMP 170HX (kartu tambang).

Implementasi: YT-Motion `server/spekcpu.mjs` dan `server/gpujalur.mjs` (cabang `racik-suara-hpp`).
