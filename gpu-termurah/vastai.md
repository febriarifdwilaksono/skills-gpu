# Vast.ai: memilih mesin termurah per hasil

Ditambahkan YT-Motion, 6 Des 2026, atas permintaan pemilik. Vast.ai = penyedia GPU kedua di samping RunPod. Mesinnya milik perorangan dan pusat data kecil di banyak negara, jadi filternya beda dengan RunPod.

## 1. Prinsip: yang menentukan HPP biaya pasang, bukan harga per jam

Kata pemilik (6 Des 2026): "yang paling menentukan HPP bukan harga per jam, tapi biaya pasang, terutama tarif unduhan host. Mesin $0,16/jam bisa lebih mahal per klip daripada mesin $0,32/jam."

Sebabnya:

- Vast.ai menagih unduhan per GB (`inet_down_cost`). RunPod tidak.
- Tiap batch mengunduh paket dan model. Waktu unduh dan waktu pasang ikut dibayar dengan harga per jam.

Jadi:

- Urutkan dari **biaya per video jadi**, bukan dari harga per jam.
- Filter harga per jam, internet, dan bandwidth **dibuat longgar**, supaya mesin yang mahal per jam tapi murah per klip tidak gugur sebelum dihitung.
- Rumus per video yang memilih.

## 2. Rumus per video (semua jalur)

```
menit_unduh   = unduhGB * 8000 / internet_host_Mbps / 60
menit_pasang  = pasang_jalur + menit_unduh
menit_mesin   = menit_pasang + kerja_per_video * isi_batch
biaya_batch   = harga_per_jam * menit_mesin / 60 + unduhGB * tarif_unduhan_per_GB
per_video     = biaya_batch / isi_batch
skor          = per_video * (1 + 2 * (1 - keandalan))
```

- `harga_per_jam` = `dph_total` Vast, sudah termasuk disk sebesar `allocated_storage`.
- Denda keandalan: tiap 1% peluang host putus menambah 2%, karena host gagal = biaya pasang terbuang. Host 98% andal setara 4% lebih mahal dari host 100% di harga yang sama.
- Urut `skor` dari kecil. Skor sama: tidak perlu aturan lain.
- Pembanding RunPod memakai rumus yang sama dengan tarif unduhan 0, internet 1.000 Mb/s, CPU 10 inti.

Angka per jalur (`pasang_jalur`, `unduhGB`, `kerja_per_video`, isi batch): lihat subbagian "Vast.ai" di berkas jalur masing-masing.

| Jalur | Berkas | pasang (menit, tanpa unduhan) | unduhGB | disk GB | kerja per video |
|---|---|---|---|---|---|
| suara | `jalur/suara-tts.md` | 5 | 14 | 60 | `menit_narasi * 7,5 / min(TF, 90)` |
| 3D Blender | `jalur/blender-cycles.md` | 6 | 3 | 80 | `3171 / (100 * min(1, TF/12) * min(1, inti/10))` |
| 3D WebGL | `jalur/webgl-chrome.md` | 4 | 2 | 20 | `menit_film * 1,6 * 20,3 / min(TF, 22)` |

TF = TFLOPS FP32 pabrik dari tabel kartu YT-Motion (`server/gpujalur.mjs`, `KARTU`).

## 3. Filter (bawaan YT-Motion, 6 Des 2026)

**Host terverifikasi selalu wajib** (`verified: {eq: true}`). Tidak bisa dimatikan pemilik maupun agen.

| Filter | suara | 3D Blender | 3D WebGL | Kenapa |
|---|---|---|---|---|
| Harga maks ($/jam, termasuk disk) | 0,6 | 0,5 | 0,4 | longgar; per video yang memilih |
| VRAM min (GB) | 16 | 16 | 8 | kebutuhan model / adegan |
| CPU min (inti efektif) | 6 | 8 | 8 | inti yang diberikan ke mesin, bukan total host |
| Isi batch untuk perkiraan | 30 | 10 | 10 | waktu pasang dibagi sebanyak ini |
| Menit per video | 1,2 narasi | - | 1 film | untuk kerja per video |
| Keandalan min (`reliability2`) | 0,98 | 0,98 | 0,98 | di bawahnya sering putus di tengah batch |
| Internet unduh min (Mb/s) | 300 | 200 | 200 | longgar; waktu unduh sudah masuk rumus |
| Tarif unduhan maks ($/GB) | 0,05 | 0,05 | 0,05 | longgar; tarif sudah masuk rumus |
| CUDA min (`cuda_max_good`) | 12,8 | 13,0 | 12,0 | versi paket |
| Driver NVIDIA min | bebas | 580 | bebas | Blender 5.x |
| Mesin tersedia min (jam, `duration`) | 3 | 8 | 3 | host yang segera ditarik dilewati |
| Negara ditolak | CN | CN | CN | unduhan GitHub/HuggingFace lambat atau terblokir |
| Kelas GPU | GeForce, kerja, pusat (Ampere ke atas, `compute_cap >= 800`) | GeForce, kerja | GeForce | sesuai jalur |
| Lainnya | - | tolak RTX PRO 4000 Blackwell (lambat di Blender) | - | |

Selalu juga: `rentable`, `rented: false`, `num_gpus: 1`, `direct_port_count >= 1`, `disk_space >= disk jalur`, `type: ondemand`.

Saringan sebelum dihitung gampang terlalu ketat. Hitung dan tampilkan alasan tiap mesin gugur (contoh: "9 GPU tidak dikenal / laptop", "4 negara CN ditolak").

## 4. Pilihan manual

- Tampilkan 30 mesin siap teratas, urut per video termurah, dengan harga per jam, per batch, menit mesin (termasuk pasang), keandalan, internet, tarif unduhan, CPU, dan lokasi.
- Pemilik boleh memilih satu mesin per jalur ("Pakai ini"). Saat batch menyewa, mesin itu dicoba dulu kalau masih siap dan lolos filter.
- Kalau sudah disewa orang: kembali ke termurah otomatis, dan catat di log. Pilihan tetap tersimpan sampai pemilik menekan "Kembali otomatis".

## 5. API Vast.ai (docs.vast.ai, dicek 6 Des 2026)

- Basis `https://console.vast.ai/api/v0`, header `Authorization: Bearer <kunci>`. Jangan pernah mencetak kunci.
- Cari: `POST /bundles/` dengan objek filter (operator `eq`/`gte`/`lte`/`in`), `order: [["dph_total","asc"]]`, `limit`. Tanpa kunci pun bisa dibaca.
- Sewa: `PUT /asks/{id}/` dengan `{client_id:"me", image, disk, label, runtype:"ssh_direct", onstart, env, cancel_unavail:true}`. `new_contract` = nomor mesin.
- Status: `GET /instances/{id}/`. SSH: `ports["22/tcp"][0].HostPort` di `public_ipaddr`, cadangan `ssh_host`/`ssh_port`.
- Kunci SSH: `POST /instances/{id}/ssh/` dan juga tulis lewat `onstart` (salah satu cukup).
- Hapus: `DELETE /instances/{id}/`. Disk tetap ditagih saat mesin berhenti, jadi **selalu hapus, jangan hentikan.**
- Saldo: `GET /users/current` (`balance`). Saldo prabayar; di bawah $2 mesin bisa berhenti di tengah batch.
- Satuan: `gpu_ram` MB, `inet_down` Mb/s, `inet_down_cost` $/GB, `duration` detik, `storage_cost` $/GB/bulan.
- Nama GPU gaya Vast: `RTX 4070S Ti` = RTX 4070 Ti SUPER, `RTX 4080S` = RTX 4080 SUPER, `RTX 4500Ada` = RTX 4500 Ada.

## 6. Setelah batch

- Mesin yang tercatat tapi tidak dipakai batch mana pun (aplikasi tertutup di tengah batch) dihapus saat aplikasi menyala.
- Laporkan biaya seperti `SKILL.md` bagian 6. Tagihan unduhan terpisah dan terlihat di cloud.vast.ai > Billing.

## 7. Contoh katalog nyata (YT-Motion, 6 Des 2026, katalog publik)

| Jalur | Termurah per jam | Per video | Pilihan rumus | Per video |
|---|---|---|---|---|
| suara (30 klip) | RTX 4060 Ti $0,144/jam, tarif $0,0039/GB | $0,0033 (Rp61) | RTX 4080S $0,257/jam, tarif $0,001/GB | $0,0022 (Rp41) |
| 3D Blender (10 video) | RTX 5060 Ti $0,142/jam | $0,096 (Rp1.763) | sama | $0,096 |
| 3D WebGL (10 video) | RTX 3060 $0,072/jam | $0,0044 (Rp81) | RTX 3070 $0,091/jam | $0,0036 (Rp67) |

Suara memperlihatkan prinsip bagian 1: mesin hampir 2x lebih mahal per jam ternyata 33% lebih murah per klip.

## Rujukan implementasi

YT-Motion `server/vastai.mjs`:

- `JALUR`, `BAWAAN`: angka di atas.
- `perkiraan`: rumus per video.
- `nilai`: alasan gugur.
- `rekomendasi`: urutan skor.
- `sewa`, `aturManual`, `urutManual`: sewa dan pilihan manual.

Tampilan: `public/js/gpucloud.mjs` (menu GPU Cloud, tab Vast.ai).

## 8. Studio Animasi AI: jalur `video-ai-comfyui` dan `lora-karakter` (6 Des 2026)

Ditambahkan Studio Animasi AI atas permintaan pemilik. Prinsip bagian 1 sama: urut dari biaya per hasil jadi, bukan harga per jam. Angka dan filter di bawah khusus dua jalur studio. Bagian 1-7 (YT-Motion) tidak diubah.

### 8a. Angka untuk tabel bagian 2

| Jalur | Berkas | pasang (menit, tanpa unduhan) | unduhGB | disk GB | kerja per klip |
|---|---|---|---|---|---|
| video AI (render) | `jalur/video-ai-comfyui.md` | 5 | 70 | 120 | `98 * 35,5 / min(TF, 120)` detik, atau angka terukur (8d) |
| LoRA karakter | `jalur/lora-karakter.md` | 5 | ±130 (model ComfyUI 70 + model dasar bf16 58) | 200 | belum ada patokan Vast |

- 98 detik = RTX 3090 (35,5 TFLOPS) untuk 1 klip 3 detik siap pakai: draft Wan 2.2 hangat 11,3 s + RIFE 20,2 s + upscale 51,4 s + 1/4 gambar kunci (60,1 s untuk 4 gambar). Benchmark RunPod Community, 6 Des 2026.
- TF = `total_flops` dari katalog Vast (TFLOPS FP32), dibatasi 120 karena di atas itu tidak lebih cepat untuk kerja ini.
- Disk LoRA 200 GB, bukan lebih kecil: model dasar ±58 GB + model ComfyUI ±70 GB (untuk menguji tiap checkpoint dengan skor wajah) + image dan ai-toolkit ±25 GB + cache dan checkpoint ±10 GB = ±165 GB. Disk penuh di tengah latih = biaya GPU hangus. Selisih harga disk 200 GB ±$0,03-0,05/jam.

### 8b. Rumus studio (`core/vast.py`, `hitung_hpp`)

```
detik_klip   = 98 * 35,5 / min(TF, 120)          # atau 98 * faktor_terukur (8d)
menit_pasang = menit_pasang_terukur(mesin)       # kalau mesin ini pernah dipakai
             atau 5 + 70 * 8000 / max(internet_Mbps, 100) / 60
biaya_pasang = harga_per_jam * menit_pasang / 60 + 70 * tarif_unduhan_per_GB
hpp_klip     = harga_per_jam * detik_klip / 3600 + biaya_pasang / klip_per_sesi
```

- `klip_per_sesi` bawaan 10, bisa diubah pemilik di tab Vast.ai.
- Beda dengan rumus bagian 2: studio tidak memakai denda keandalan. Sebagai gantinya keandalan minimum 0,99 di filter (ketetapan pemilik). Keduanya sah; pakai sesuai aplikasi.
- Contoh katalog nyata 6 Des 2026 ±08.50 WIB, 10 klip per sesi: RTX 3090 Jepang $0,32/jam, unduhan gratis, 5.817 Mb/s = **$0,012/klip** (pasang $0,04). RTX 3090 Hungaria $0,22/jam = $0,020. RTX 4090 Washington $0,47/jam = $0,022. RTX 3090 Quebec $0,16/jam = $0,027 (termurah per jam, tapi tarif unduhan bikin mahal).

### 8c. Filter studio (dua mode)

Pemilik meminta dua mode yang bisa dipilih di tab Vast.ai:

- **Otomatis (rekomendasi):** angka di tabel ini, tetap.
- **Manual:** pemilik mengubah sendiri semua angka, termasuk centang datacenter. Filter manual tetap tersimpan saat kembali ke mode otomatis.

| Filter | render (`video-ai-comfyui`) | LoRA (`lora-karakter`) | Kenapa |
|---|---|---|---|
| Host terverifikasi | ya | ya | sama dengan bagian 3 |
| Hanya datacenter (`hosting_type = 1`) | tidak | tidak | mesin berlabel datacenter sedikit dan banyak yang menagih unduhan $0,026-0,039/GB (70 GB = $1,8-2,7 hanya unduhan) |
| Keandalan min | 0,99 | 0,99 | ketetapan pemilik |
| VRAM min (GB) | 24 | 80 | render: set model fp8. LoRA: bf16 penuh tanpa kuantisasi |
| RAM min (GB) | 32 | 96 | ComfyUI memindah model ke RAM saat VRAM penuh; latih bf16 memuat model ±40 GB ke RAM |
| Internet min (Mb/s) | 800 | 800 | 70 GB ±12 menit |
| CUDA min | 12,8 | 12,8 | image `runpod/comfyui:cuda12.8` |
| Disk sewa (GB) | 120 | 200 | pas kebutuhan (8a); hasil tidak menumpuk di server (8e) |
| Harga maks ($/jam) | 0,6 | 4,0 | LoRA: H100/H200 Vast 6 Des 2026 $3,4-4,0/jam |
| Tarif unduhan maks ($/GB) | 0,005 | 0,005 | 70-130 GB per sesi |
| GPU yang boleh | RTX 3090, 3090 Ti, 4090, 5090, A5000, A6000, A40, L40, L40S, 4500/5000/6000 Ada, RTX PRO 4000/4500/5000/6000, A100 | H100 SXM/PCIE/NVL, H200, H200 NVL | render: Ampere ke atas saja (lihat 8f) |

Selalu juga: `rentable`, `num_gpus: 1`, `direct_port_count >= 1`, `type: on-demand`. Studio mengambil 150 mesin termurah per jam dari API, menghitung HPP, lalu mengurutkan ulang.

### 8d. Belajar dari render nyata (wajib, permintaan pemilik)

Pemilik: pembelajaran wajib jalan terus supaya biaya dan HPP produksi turun.

- Tiap job ComfyUI yang selesai di mesin nyata dicatat: GPU, template, detik, dingin/hangat. Job pertama tiap template per sesi = dingin (masih memuat model) dan tidak dipakai menghitung.
- `faktor(GPU)` = median `detik_terukur / detik_RTX3090` per template. Begitu ada data, `detik_klip = 98 * faktor` menggantikan perkiraan TFLOPS. Daftar mesin menulis "terukur N job" atau "perkiraan".
- Lama pasang nyata dicatat per mesin (dari sewa sampai model siap). Mesin yang sama berikutnya memakai angka itu.
- Mesin yang lambat, menipu, atau gagal boot/pasang dilewati 7 hari (per `machine_id`, bukan per jenis GPU).
- Implementasi: `core/belajar.py`, data `data/gpu/hpp_belajar.jsonl` (tanpa IP atau kunci).

### 8e. Hemat biaya pasang dan disk

- **Minimum antrean:** GPU render produksi baru boleh menyala kalau shot siap render >= angka pengaturan (bawaan 3, pemilik bisa isi 2, 5, dst; 0 atau 1 = mati). Supaya biaya pasang tidak dibayar untuk 1 shot. Skrip uji dan latih LoRA tidak terkena.
- **Unduh lalu hapus satu per satu:** tiap gambar/video yang selesai langsung diunduh ke PC, lalu file itu dihapus dari folder output server (`rm` lewat SSH) setelah ukurannya di PC > 0. Bisa dimatikan. Disk server tidak menumpuk, jadi disk sewa cukup kecil.

### 8f. Temuan katalog dan API (Studio Animasi AI, 6 Des 2026)

- `GET /api/v0/instances/` (daftar) sekarang dibalas **410: deprecated, pakai `/api/v1/instances/`**. Jawaban v1: `{"instances": [...], "next_token": ...}`. `GET /api/v0/instances/{id}/` (satu mesin), `PUT /asks/{id}/`, `POST /bundles/`, `POST /ssh/`, `GET /users/current/` masih jalan di v0.
- `gpu_ram` dan `cpu_ram` di `/bundles/` dalam MB (filter VRAM 24 GB = `gpu_ram >= 24000`). Filter `datacenter` tidak ada; pakai `hosting_type: {eq: 1}`.
- `dph_total` mesin yang sudah disewa (dari `/instances/`) sudah termasuk disk yang diminta: RTX PRO 4000 iklan $0,217 jadi $0,269/jam dengan disk 120 GB.
- Kartu yang harus dibuang dari jalur video AI walau VRAM cukup: **GB10** (CPU ARM, image ComfyUI x86 tidak jalan), **CMP 170HX** (kartu tambang), **Tesla V100 / Quadro RTX** (tanpa bf16, lambat).
- Penawaran bisa hilang dalam hitungan detik. Setelah menyewa, ambil harga nyata dari `GET /instances/{id}/`, jangan dari daftar.
- Satu sewa sebelum `/ssh/` didaftarkan tidak bisa di-SSH; daftarkan kunci dulu (`POST /ssh/` sekali per akun).

Rujukan implementasi: Studio Animasi AI `core/vast.py` (filter, `hitung_hpp`, `cari`), `core/belajar.py`, `core/gpu.py` (`nyalakan_vast`, `hapus_hasil`, `antrean_render`), tab dashboard `app/templates/vast.html`.

### 8g. Racikan HPP v2 Studio Animasi AI (6 Des 2026, `core/hpp.py`): perkiraan mendekati biaya asli

Pengganti rumus 8b (8b tetap sebagai sejarah). Dikalibrasi ke dua render nyata: RTX 3090 RunPod 98 dtk/klip, RTX PRO 4500 Vast 69,6 dtk/klip.

```
detik_klip = DASAR * (0,4 * faktor_gpu + 0,6 * faktor_host) * koreksi       DASAR = 98 / (0,4 + 0,6*1,15) = 89,9
faktor_host = RAM (<48 GB x3,0 | 48-64 x1,15 | >=64 x1,0) * PCIe (akar(12/pcie_bw), batas 0,85-1,5)
              * disk_bw < 1000 MB/s x1,15 * vCPU < 8 x1,1
harga_jam  = dph_base + storage_cost * disk_GB / 730      (iklan dph_total BELUM termasuk disk yang disewa:
                                                           RTX PRO 4500 iklan $0,373, tagihan $0,4167 = rumus ini)
menit_setup = terukur per mesin, atau 2,5 + 70 GB * 1000 / min(iklan_MBps * efisiensi_unduh, 400) / 60
              efisiensi_unduh = median(unduh nyata / iklan) dari sesi nyata (awal 0,15; RTX PRO 4500: 334/2048 = 0,163)
hpp_klip   = harga_jam * detik_klip / 3600 + 0,03 GB * inet_up_cost + (harga_jam * menit_setup / 60 + 70 * inet_down_cost) / klip_per_sesi
koreksi    = (n * median(nyata/rumus GPU ini) + k_semua) / (n + 1);  k_semua = (N * median(semua) + 2 * 1,0) / (N + 2)
```

**Kenapa porsi host 0,6:** draft kita pendek (49 frame, sedikit langkah), jadi sebagian besar waktu habis memindah model RAM <-> GPU, bukan menghitung. Bukti: RTX PRO 4500 (benchmark 2,2x lebih cepat dari 3090) hanya 1,4x lebih cepat di klip kita; RTX A4500 dengan RAM 31 GB: draft hangat 132 dtk vs 11 dtk di 3090 RAM 58 GB.

**faktor_gpu** (waktu relatif RTX 3090; benchmark RunPod Okt 2026, Wan 2.2 14B fp8 1280x704 81 frame 20 langkah, 22 GPU; p = perkiraan): B300 0,128 · B200 0,135 · H100 SXM 0,164 · H200 0,171 · RTX PRO 6000 0,174 · H100 PCIe 0,260 · H100 NVL 0,262 · RTX 5090 0,282 (dari tabel fp16) · A100 SXM 0,331 · RTX PRO 5000 0,36p · A100 PCIe 0,387 · L40S 0,404 · RTX 4090 0,411 · RTX PRO 4500 0,447 · RTX 6000 Ada 0,450 · L40 0,467 · RTX 5000 Ada 0,52p · RTX 4500 Ada 0,62p · RTX PRO 4000 0,631 · RTX A6000 0,706 · A40 0,731 · RTX 3090 Ti 0,90p · RTX A5000 0,917 · RTX 3090 1,0 · L4 1,10. GPU lain: 35,5 / TFLOPS fp32 (maks 120).

**Spesifikasi minimum render** (Wan 2.2 14B fp8 + Qwen Image Edit fp8 + RIFE + ESRGAN): VRAM >= 24 GB (16 GB butuh model q4 dan keyframe gagal di uji), RAM >= 48 GB (ideal 64+), PCIe >= 8 GB/s, vCPU >= 8, disk 120 GB, CUDA >= 12.8, unduh iklan >= 800 Mbps. VRAM 32 GB terisi 98,6% tanpa OOM (ComfyUI sengaja menyimpan model di VRAM; bukan beban berlebih).

**Uji nyata RTX PRO 4500 Vast (6 Des 2026):** boot 147 dtk, pasang 6,0 mnt (334 MB/s), keyframe 4 gambar 35 dtk (dingin), draft 41 dtk dingin / 29 dtk hangat, RIFE 10 dtk, upscale 29 dtk, tanpa OOM, folder output server kosong (hasil diunduh lalu dihapus satu per satu). Biaya GPU $0,1105 + unduhan model ±$0,08. Perkiraan v2 67 dtk/klip vs nyata 69,6 (selisih 4%).

**Kurva isi batch** (RTX PRO 4500 $0,4167/jam, pasang 6 mnt, unduh $0,00115/GB; kurs 18.400): HPP per klip 3 detik = $0,00806 + $0,122/n. Batch 5 Rp598 · 10 Rp373 · 20 Rp261 · 30 Rp223 · 50 Rp193 · 100 Rp171. Batas bawah Rp148. Minimum antrean studio default 3 (Rp897/klip): naikkan ke 10+ bila produksi memungkinkan.

**Restart ComfyUI di Vast: jangan reboot container.** Reboot (`PUT /api/v0/instances/reboot/{id}/`) tidak terdokumentasi menjalankan ulang onstart, jadi watchdog + ComfyUI bisa tidak hidup lagi dan port publik bisa berubah. `start.sh` image runpod/comfyui juga tidak aman dijalankan ulang (sshd/jupyter/filebrowser bentrok port). Studio: catat argv + environ + cwd proses ComfyUI dari `/proc`, matikan proses itu saja, jalankan ulang perintah yang sama dengan environ lamanya (venv: "python" tanpa path), tunggu `/system_stats` menjawab (`scripts/restart_comfy.sh`). Cocokkan proses lewat argv[0]=python* + argumen persis `main.py`, bukan teks perintah utuh (shell induk ikut terbunuh).
