# Pelajaran otomatis: YT-Motion

Berkas ini ditulis otomatis oleh aplikasi YT-Motion (`server/gpuskill.mjs`) dari catatan tiap mesin GPU yang dihapus. Jangan diedit tangan: perubahan akan tertimpa saat aplikasi memperbarui. Pelajaran tulisan agen masuk ke `../pelajaran.md`; agen atau aplikasi lain menulis berkasnya sendiri di folder ini.

Diperbarui: 2026-12-07 11:58 UTC. Catatan: 0 mesin, biaya $0.0000 (Rp0), terbuang $0.0000 (Rp0, 0%).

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
- VGA terbaik: RTX 5060 Ti 8 GB, $0.1233/jam, tarif unduhan $0.0000/GB, internet 744 Mb/s; kerja 0.38 menit per suara, pasang 7.5 menit.
- Saran isi batch: 48 (produksi 19/hari, tunggu maks 2.5 hari). Harga satuan $0.0011 (Rp20) = pasang $0.0003 + kerja $0.0008 + unduhan $0.0000; porsi pasang+unduhan 29%. Batas bawah batch sangat besar Rp16.

| VGA | $/jam | batch 1 | batch 5 | batch 10 | batch 20 | batch 30 | batch 48 | batch 50 | batch 75 | batch 100 | batch 150 | batch 200 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| RTX 5060 Ti 8 GB | 0.1233 | Rp298 | Rp71 | Rp43 | Rp29 | Rp24 | Rp20 | Rp20 | Rp18 | Rp17 | Rp16 | Rp16 |
| RTX 5070 12 GB | 0.1633 | Rp405 | Rp93 | Rp54 | Rp34 | Rp28 | Rp23 | Rp22 | Rp20 | Rp18 | Rp17 | Rp17 |
| RTX 3060 12 GB | 0.0833 | Rp539 | Rp122 | Rp70 | Rp44 | Rp36 | Rp29 | Rp29 | Rp25 | Rp23 | Rp22 | Rp21 |
| RTX 3080 Ti 12 GB | 0.1589 | Rp711 | Rp153 | Rp83 | Rp48 | Rp36 | Rp27 | Rp27 | Rp22 | Rp20 | Rp17 | Rp16 |
| RTX 4060 Ti 16 GB | 0.13 | Rp685 | Rp150 | Rp83 | Rp50 | Rp38 | Rp30 | Rp30 | Rp25 | Rp23 | Rp21 | Rp20 |
| RTX 4070 SUPER 12 GB | 0.14 | Rp981 | Rp205 | Rp108 | Rp59 | Rp43 | Rp31 | Rp30 | Rp24 | Rp21 | Rp17 | Rp16 |

### blender-cycles

- Kebutuhan: CPU pengumpan yang kencang: 10 inti efektif ke atas, EPYC Zen3/Zen4 (Zen2 dan Xeon Gold 6342 lambat); VGA sedang cukup: di atas kelas RTX 2000 Ada (±12 TF) hampir tidak lebih cepat; VRAM 16 GB (6 proses Blender sekaligus); Driver NVIDIA 580 ke atas, CUDA 13; Disk 80 GB, unduhan ±3 GB per batch; Kerja per video ±32 menit: harga per jam paling menentukan, waktu pasang kecil jadi batch kecil pun hemat.
- VGA terbaik: RTX 4060 Ti 16 GB, $0.1022/jam, tarif unduhan $0.0026/GB, internet 889 Mb/s; kerja 39.64 menit per video, pasang 6.4 menit.
- Saran isi batch: 6 (produksi 3/hari, tunggu maks 2 hari). Harga satuan $0.0707 (Rp1.300) = pasang $0.0018 + kerja $0.0675 + unduhan $0.0013; porsi pasang+unduhan 4%. Batas bawah batch sangat besar Rp1.244.

| VGA | $/jam | batch 1 | batch 5 | batch 6 | batch 10 | batch 20 | batch 30 | batch 50 | batch 75 | batch 100 | batch 150 | batch 200 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| RTX 4060 Ti 16 GB | 0.1022 | Rp1.588 | Rp1.311 | Rp1.300 | Rp1.277 | Rp1.260 | Rp1.254 | Rp1.249 | Rp1.247 | Rp1.246 | Rp1.245 | Rp1.244 |
| RTX A4000 16 GB | 0.1363 | Rp3.753 | Rp1.811 | Rp1.730 | Rp1.568 | Rp1.447 | Rp1.406 | Rp1.374 | Rp1.358 | Rp1.350 | Rp1.342 | Rp1.337 |
| RTX 5060 Ti 16 GB | 0.1689 | Rp2.104 | Rp1.735 | Rp1.719 | Rp1.689 | Rp1.666 | Rp1.658 | Rp1.652 | Rp1.649 | Rp1.647 | Rp1.646 | Rp1.645 |
| RTX 4000 Ada 20 GB | 0.2319 | Rp2.771 | Rp2.358 | Rp2.341 | Rp2.307 | Rp2.281 | Rp2.272 | Rp2.265 | Rp2.262 | Rp2.260 | Rp2.259 | Rp2.258 |
| RTX 4080 16 GB | 0.2311 | Rp2.853 | Rp2.368 | Rp2.348 | Rp2.308 | Rp2.278 | Rp2.267 | Rp2.260 | Rp2.255 | Rp2.253 | Rp2.251 | Rp2.250 |
| RTX 5070 Ti 16 GB | 0.2489 | Rp3.075 | Rp2.551 | Rp2.529 | Rp2.486 | Rp2.453 | Rp2.442 | Rp2.433 | Rp2.429 | Rp2.427 | Rp2.425 | Rp2.424 |

### webgl-chrome

- Kebutuhan: VGA GeForce kelas RTX 3060-3070 cukup: di atas RTX 3070 (22 TF) tidak lebih cepat; VRAM 8 GB; CPU 8 inti ke atas berclock tinggi (Chrome headless); Disk 20 GB, unduhan ±2 GB per batch; Kerja per video ±1,6 menit per menit film: waktu pasang setara 2-3 video, jadi batch 20-30 jauh lebih hemat dari 10.
- VGA terbaik: RTX 3070 8 GB, $0.0911/jam, tarif unduhan $0.0026/GB, internet 441 Mb/s; kerja 1.6 menit per video, pasang 4.6 menit.
- Saran isi batch: 9 (produksi 3/hari, tunggu maks 3 hari). Harga satuan $0.0038 (Rp70) = pasang $0.0008 + kerja $0.0024 + unduhan $0.0006; porsi pasang+unduhan 36%. Batas bawah batch sangat besar Rp46.

| VGA | $/jam | batch 1 | batch 5 | batch 9 | batch 10 | batch 20 | batch 30 | batch 50 | batch 75 | batch 100 | batch 150 | batch 200 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| RTX 3070 8 GB | 0.0911 | Rp269 | Rp90 | Rp70 | Rp67 | Rp56 | Rp52 | Rp49 | Rp48 | Rp47 | Rp46 | Rp46 |
| RTX 3060 12 GB | 0.0634 | Rp227 | Rp85 | Rp69 | Rp67 | Rp59 | Rp56 | Rp53 | Rp52 | Rp52 | Rp51 | Rp51 |
| RTX 4060 8 GB | 0.0844 | Rp268 | Rp98 | Rp79 | Rp77 | Rp66 | Rp63 | Rp60 | Rp59 | Rp58 | Rp57 | Rp57 |
| RTX 3060 Ti 8 GB | 0.0989 | Rp295 | Rp108 | Rp87 | Rp84 | Rp72 | Rp69 | Rp66 | Rp64 | Rp63 | Rp62 | Rp62 |
| RTX 4070 Ti 12 GB | 0.1389 | Rp356 | Rp121 | Rp95 | Rp92 | Rp77 | Rp73 | Rp69 | Rp67 | Rp66 | Rp65 | Rp64 |
| RTX 3080 10 GB | 0.1637 | Rp372 | Rp134 | Rp107 | Rp104 | Rp89 | Rp84 | Rp80 | Rp78 | Rp77 | Rp76 | Rp76 |

