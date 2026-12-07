# Pelajaran otomatis: YT-Motion

Berkas ini ditulis otomatis oleh aplikasi YT-Motion (`server/gpuskill.mjs`) dari catatan tiap mesin GPU yang dihapus. Jangan diedit tangan: perubahan akan tertimpa saat aplikasi memperbarui. Pelajaran tulisan agen masuk ke `../pelajaran.md`; agen atau aplikasi lain menulis berkasnya sendiri di folder ini.

Diperbarui: 2026-12-07 09:45 UTC. Catatan: 0 mesin, biaya $0.0000 (Rp0), terbuang $0.0000 (Rp0, 0%).

## Larangan (otomatis)

GPU yang gagal 2 kali atau lebih di jalur dan penyedia yang sama tanpa pernah menghasilkan video. Jangan disewa untuk jalur itu sampai ada bukti baru (uji kecil yang lolos).

Belum ada.

## Kesalahan (biaya terbuang)

Urut dari biaya terbuang terbesar. Pencegahan = saran otomatis; aturan rinci ada di `../pelajaran.md`.

Belum ada.

## Biaya per video nyata

Dari mesin yang benar-benar dipakai (termasuk yang terbuang). Pakai untuk mengganti angka perkiraan.

Belum ada.

## Riset HPP terakhir (katalog Vast.ai, host terverifikasi)

Dihitung 2026-12-07. Harga satuan = per video jadi (suara: per klip) pada isi batch saran; batch = produksi per hari x lama tunggu maksimal.

### suara-tts

- Kebutuhan: VGA saja: VoxCPM2 bekerja di GPU, CPU cukup 6 inti; VRAM 16 GB (model ±5 GB + cache kalimat; 16 GB = 16 kalimat bersamaan, sudah cukup); GPU Ampere ke atas (flash-attn butuh compute 8.0+): RTX 30xx/40xx/50xx, A-series; Disk 60 GB (torch ±8 GB + model ±5 GB); Internet cepat dan tarif unduhan rendah: ±14 GB diunduh tiap batch; Kerja per klip hanya ±0,2-0,4 menit: biaya pasang paling menentukan, jadi isi batch sebesar mungkin.
- VGA terbaik: RTX 5060 Ti 16 GB, $0.1433/jam, tarif unduhan $0.0000/GB, internet 872 Mb/s; kerja 0.38 menit per suara, pasang 7.1 menit.
- Saran isi batch: 48 (produksi 19/hari, tunggu maks 2.5 hari). Harga satuan $0.0013 (Rp23) = pasang $0.0003 + kerja $0.0009 + unduhan $0.0000; porsi pasang+unduhan 28%. Batas bawah batch sangat besar Rp18.

| VGA | $/jam | batch 1 | batch 5 | batch 10 | batch 20 | batch 30 | batch 48 | batch 50 | batch 75 | batch 100 | batch 150 | batch 200 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| RTX 5060 Ti 16 GB | 0.1433 | Rp330 | Rp79 | Rp48 | Rp32 | Rp27 | Rp23 | Rp23 | Rp21 | Rp20 | Rp19 | Rp18 |
| RTX 5070 12 GB | 0.1531 | Rp628 | Rp137 | Rp75 | Rp44 | Rp34 | Rp26 | Rp26 | Rp22 | Rp20 | Rp18 | Rp17 |
| RTX 3060 12 GB | 0.0833 | Rp539 | Rp122 | Rp70 | Rp44 | Rp36 | Rp29 | Rp29 | Rp25 | Rp23 | Rp22 | Rp21 |
| RTX 4060 Ti 16 GB | 0.1253 | Rp622 | Rp137 | Rp76 | Rp46 | Rp36 | Rp28 | Rp28 | Rp24 | Rp22 | Rp20 | Rp19 |
| RTX 5070 Ti 16 GB | 0.19 | Rp772 | Rp164 | Rp88 | Rp50 | Rp37 | Rp28 | Rp27 | Rp22 | Rp20 | Rp17 | Rp16 |
| RTX 3080 Ti 12 GB | 0.15 | Rp949 | Rp200 | Rp106 | Rp59 | Rp43 | Rp32 | Rp31 | Rp25 | Rp22 | Rp18 | Rp17 |

### blender-cycles

- Kebutuhan: CPU pengumpan yang kencang: 10 inti efektif ke atas, EPYC Zen3/Zen4 (Zen2 dan Xeon Gold 6342 lambat); VGA sedang cukup: di atas kelas RTX 2000 Ada (±12 TF) hampir tidak lebih cepat; VRAM 16 GB (6 proses Blender sekaligus); Driver NVIDIA 580 ke atas, CUDA 13; Disk 80 GB, unduhan ±3 GB per batch; Kerja per video ±32 menit: harga per jam paling menentukan, waktu pasang kecil jadi batch kecil pun hemat.
- VGA terbaik: RTX 5060 Ti 16 GB, $0.1422/jam, tarif unduhan $0.0065/GB, internet 639 Mb/s; kerja 31.71 menit per video, pasang 6.6 menit.
- Saran isi batch: 6 (produksi 3/hari, tunggu maks 2 hari). Harga satuan $0.0810 (Rp1.491) = pasang $0.0026 + kerja $0.0751 + unduhan $0.0032; porsi pasang+unduhan 7%. Batas bawah batch sangat besar Rp1.386.

| VGA | $/jam | batch 1 | batch 5 | batch 6 | batch 10 | batch 20 | batch 30 | batch 50 | batch 75 | batch 100 | batch 150 | batch 200 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| RTX 5060 Ti 16 GB | 0.1422 | Rp2.031 | Rp1.512 | Rp1.491 | Rp1.448 | Rp1.415 | Rp1.404 | Rp1.396 | Rp1.391 | Rp1.389 | Rp1.387 | Rp1.386 |
| RTX 4060 Ti 16 GB | 0.157 | Rp3.257 | Rp1.873 | Rp1.815 | Rp1.700 | Rp1.613 | Rp1.584 | Rp1.561 | Rp1.550 | Rp1.544 | Rp1.538 | Rp1.535 |
| RTX A4000 16 GB | 0.1957 | Rp4.447 | Rp2.412 | Rp2.327 | Rp2.157 | Rp2.030 | Rp1.988 | Rp1.954 | Rp1.937 | Rp1.929 | Rp1.920 | Rp1.916 |
| RTX 5070 Ti 16 GB | 0.2237 | Rp2.747 | Rp2.290 | Rp2.271 | Rp2.232 | Rp2.204 | Rp2.194 | Rp2.187 | Rp2.183 | Rp2.181 | Rp2.179 | Rp2.178 |
| RTX 4080 16 GB | 0.2311 | Rp2.854 | Rp2.369 | Rp2.348 | Rp2.308 | Rp2.278 | Rp2.268 | Rp2.260 | Rp2.255 | Rp2.253 | Rp2.251 | Rp2.250 |
| RTX 3090 24 GB | 0.1956 | Rp2.895 | Rp2.481 | Rp2.464 | Rp2.429 | Rp2.403 | Rp2.395 | Rp2.388 | Rp2.384 | Rp2.383 | Rp2.381 | Rp2.380 |

### webgl-chrome

- Kebutuhan: VGA GeForce kelas RTX 3060-3070 cukup: di atas RTX 3070 (22 TF) tidak lebih cepat; VRAM 8 GB; CPU 8 inti ke atas berclock tinggi (Chrome headless); Disk 20 GB, unduhan ±2 GB per batch; Kerja per video ±1,6 menit per menit film: waktu pasang setara 2-3 video, jadi batch 20-30 jauh lebih hemat dari 10.
- VGA terbaik: RTX 3070 8 GB, $0.0911/jam, tarif unduhan $0.0026/GB, internet 441 Mb/s; kerja 1.6 menit per video, pasang 4.6 menit.
- Saran isi batch: 9 (produksi 3/hari, tunggu maks 3 hari). Harga satuan $0.0038 (Rp70) = pasang $0.0008 + kerja $0.0024 + unduhan $0.0006; porsi pasang+unduhan 36%. Batas bawah batch sangat besar Rp46.

| VGA | $/jam | batch 1 | batch 5 | batch 9 | batch 10 | batch 20 | batch 30 | batch 50 | batch 75 | batch 100 | batch 150 | batch 200 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| RTX 3070 8 GB | 0.0911 | Rp269 | Rp90 | Rp70 | Rp67 | Rp56 | Rp52 | Rp49 | Rp48 | Rp47 | Rp46 | Rp46 |
| RTX 3060 12 GB | 0.0634 | Rp227 | Rp85 | Rp69 | Rp68 | Rp59 | Rp56 | Rp53 | Rp52 | Rp52 | Rp51 | Rp51 |
| RTX 4070 SUPER 12 GB | 0.097 | Rp358 | Rp107 | Rp79 | Rp75 | Rp60 | Rp54 | Rp50 | Rp48 | Rp47 | Rp46 | Rp45 |
| RTX 4060 8 GB | 0.0844 | Rp268 | Rp98 | Rp79 | Rp77 | Rp66 | Rp63 | Rp60 | Rp59 | Rp58 | Rp57 | Rp57 |
| RTX 4060 Ti 16 GB | 0.1256 | Rp336 | Rp113 | Rp88 | Rp85 | Rp71 | Rp66 | Rp62 | Rp61 | Rp60 | Rp59 | Rp58 |
| RTX 4070 Ti 12 GB | 0.1389 | Rp341 | Rp118 | Rp94 | Rp91 | Rp77 | Rp72 | Rp68 | Rp67 | Rp66 | Rp65 | Rp64 |

