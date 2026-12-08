# Pelajaran otomatis: YT-Motion

Berkas ini ditulis otomatis oleh aplikasi YT-Motion (`server/gpuskill.mjs`) dari catatan tiap mesin GPU yang dihapus. Jangan diedit tangan: perubahan akan tertimpa saat aplikasi memperbarui. Pelajaran tulisan agen masuk ke `../pelajaran.md`; agen atau aplikasi lain menulis berkasnya sendiri di folder ini.

Diperbarui: 2026-12-08 09:41 UTC. Catatan: 0 mesin, biaya $0.0000 (Rp0), terbuang $0.0000 (Rp0, 0%).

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

Dihitung 2026-12-08. Harga satuan = per video jadi (suara: per klip) pada isi batch saran; batch = produksi per hari x lama tunggu maksimal.

### suara-tts

- Kebutuhan: VGA saja: VoxCPM2 bekerja di GPU, CPU cukup 6 inti; VRAM 16 GB (model ±5 GB + cache kalimat; 16 GB = 16 kalimat bersamaan, sudah cukup); GPU Ampere ke atas (flash-attn butuh compute 8.0+): RTX 30xx/40xx/50xx, A-series; Disk 60 GB (torch ±8 GB + model ±5 GB); Internet cepat dan tarif unduhan rendah: ±14 GB diunduh tiap batch; Kerja per klip hanya ±0,2-0,4 menit: biaya pasang paling menentukan, jadi isi batch sebesar mungkin.
- VGA terbaik: RTX 5060 Ti 16 GB, $0.1460/jam, tarif unduhan $0.0000/GB, internet 816 Mb/s; kerja 0.38 menit per suara, pasang 7.3 menit.
- Saran isi batch: 48 (produksi 19/hari, tunggu maks 2.5 hari). Harga satuan $0.0013 (Rp24) = pasang $0.0004 + kerja $0.0009 + unduhan $0.0000; porsi pasang+unduhan 28%. Batas bawah batch sangat besar Rp19.

| VGA | $/jam | batch 1 | batch 5 | batch 10 | batch 20 | batch 30 | batch 48 | batch 50 | batch 75 | batch 100 | batch 150 | batch 200 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| RTX 5060 Ti 16 GB | 0.146 | Rp344 | Rp83 | Rp50 | Rp34 | Rp28 | Rp24 | Rp24 | Rp22 | Rp21 | Rp20 | Rp19 |
| RTX 5070 12 GB | 0.1633 | Rp426 | Rp97 | Rp56 | Rp36 | Rp29 | Rp24 | Rp23 | Rp21 | Rp19 | Rp18 | Rp17 |
| RTX 4060 Ti 16 GB | 0.1367 | Rp451 | Rp104 | Rp61 | Rp39 | Rp32 | Rp27 | Rp26 | Rp23 | Rp22 | Rp20 | Rp20 |
| RTX 4070 Ti SUPER 16 GB | 0.1489 | Rp714 | Rp151 | Rp81 | Rp45 | Rp34 | Rp25 | Rp24 | Rp20 | Rp17 | Rp15 | Rp14 |
| RTX 3080 Ti 12 GB | 0.1589 | Rp718 | Rp155 | Rp84 | Rp49 | Rp37 | Rp29 | Rp28 | Rp23 | Rp21 | Rp19 | Rp17 |
| RTX 3080 10 GB | 0.1622 | Rp779 | Rp169 | Rp93 | Rp54 | Rp42 | Rp32 | Rp31 | Rp26 | Rp24 | Rp21 | Rp20 |

### blender-cycles

- Kebutuhan: CPU pengumpan yang kencang: 10 inti efektif ke atas, EPYC Zen3/Zen4 (Zen2 dan Xeon Gold 6342 lambat); VGA sedang cukup: di atas kelas RTX 2000 Ada (±12 TF) hampir tidak lebih cepat; VRAM 16 GB (6 proses Blender sekaligus); Driver NVIDIA 580 ke atas, CUDA 13; Disk 80 GB, unduhan ±3 GB per batch; Kerja per video ±32 menit: harga per jam paling menentukan, waktu pasang kecil jadi batch kecil pun hemat.
- VGA terbaik: RTX 5060 Ti 16 GB, $0.1422/jam, tarif unduhan $0.0013/GB, internet 710 Mb/s; kerja 31.71 menit per video, pasang 6.6 menit.
- Saran isi batch: 6 (produksi 3/hari, tunggu maks 2 hari). Harga satuan $0.0794 (Rp1.462) = pasang $0.0026 + kerja $0.0751 + unduhan $0.0006; porsi pasang+unduhan 4%. Batas bawah batch sangat besar Rp1.404.

| VGA | $/jam | batch 1 | batch 5 | batch 6 | batch 10 | batch 20 | batch 30 | batch 50 | batch 75 | batch 100 | batch 150 | batch 200 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| RTX 5060 Ti 16 GB | 0.1422 | Rp1.760 | Rp1.473 | Rp1.462 | Rp1.438 | Rp1.420 | Rp1.414 | Rp1.409 | Rp1.407 | Rp1.406 | Rp1.404 | Rp1.404 |
| RTX 4060 Ti 16 GB | 0.1622 | Rp2.070 | Rp1.694 | Rp1.679 | Rp1.648 | Rp1.624 | Rp1.616 | Rp1.610 | Rp1.607 | Rp1.605 | Rp1.604 | Rp1.603 |
| RTX A4000 16 GB | 0.1496 | Rp3.976 | Rp2.013 | Rp1.931 | Rp1.768 | Rp1.645 | Rp1.604 | Rp1.571 | Rp1.555 | Rp1.547 | Rp1.539 | Rp1.535 |
| RTX 5070 Ti 16 GB | 0.1975 | Rp2.845 | Rp2.134 | Rp2.104 | Rp2.045 | Rp2.001 | Rp1.986 | Rp1.974 | Rp1.968 | Rp1.965 | Rp1.962 | Rp1.961 |
| RTX 4080 SUPER 16 GB | 0.2556 | Rp3.176 | Rp2.651 | Rp2.630 | Rp2.586 | Rp2.553 | Rp2.542 | Rp2.533 | Rp2.529 | Rp2.527 | Rp2.525 | Rp2.524 |
| RTX 4080 16 GB | 0.2637 | Rp3.341 | Rp2.750 | Rp2.725 | Rp2.676 | Rp2.639 | Rp2.626 | Rp2.616 | Rp2.612 | Rp2.609 | Rp2.607 | Rp2.605 |

### webgl-chrome

- Kebutuhan: VGA GeForce kelas RTX 3060-3070 cukup: di atas RTX 3070 (22 TF) tidak lebih cepat; VRAM 8 GB; CPU 8 inti ke atas berclock tinggi (Chrome headless); Disk 20 GB, unduhan ±2 GB per batch; Kerja per video ±1,6 menit per menit film: waktu pasang setara 2-3 video, jadi batch 20-30 jauh lebih hemat dari 10.
- VGA terbaik: RTX 3070 8 GB, $0.0885/jam, tarif unduhan $0.0026/GB, internet 602 Mb/s; kerja 1.6 menit per video, pasang 4.4 menit.
- Saran isi batch: 9 (produksi 3/hari, tunggu maks 3 hari). Harga satuan $0.0044 (Rp81) = pasang $0.0007 + kerja $0.0024 + unduhan $0.0006; porsi pasang+unduhan 30%. Batas bawah batch sangat besar Rp58.

| VGA | $/jam | batch 1 | batch 5 | batch 9 | batch 10 | batch 20 | batch 30 | batch 50 | batch 75 | batch 100 | batch 150 | batch 200 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| RTX 3070 8 GB | 0.0885 | Rp273 | Rp100 | Rp81 | Rp78 | Rp68 | Rp64 | Rp61 | Rp60 | Rp59 | Rp58 | Rp58 |
| RTX 4070 SUPER 12 GB | 0.097 | Rp374 | Rp123 | Rp95 | Rp92 | Rp76 | Rp71 | Rp67 | Rp65 | Rp63 | Rp63 | Rp62 |
| RTX 4060 8 GB | 0.0922 | Rp295 | Rp118 | Rp99 | Rp97 | Rp86 | Rp82 | Rp79 | Rp77 | Rp77 | Rp76 | Rp76 |
| RTX 3060 12 GB | 0.0762 | Rp319 | Rp122 | Rp100 | Rp97 | Rp85 | Rp81 | Rp77 | Rp76 | Rp75 | Rp74 | Rp74 |
| RTX 4060 Ti 8 GB | 0.1261 | Rp337 | Rp127 | Rp104 | Rp101 | Rp88 | Rp84 | Rp80 | Rp78 | Rp78 | Rp77 | Rp76 |
| RTX 3080 10 GB | 0.1293 | Rp369 | Rp136 | Rp110 | Rp107 | Rp92 | Rp87 | Rp83 | Rp81 | Rp80 | Rp79 | Rp79 |

