# Pelajaran otomatis: YT-Motion

Berkas ini ditulis otomatis oleh aplikasi YT-Motion (`server/gpuskill.mjs`) dari catatan tiap mesin GPU yang dihapus. Jangan diedit tangan: perubahan akan tertimpa saat aplikasi memperbarui. Pelajaran tulisan agen masuk ke `../pelajaran.md`; agen atau aplikasi lain menulis berkasnya sendiri di folder ini.

Diperbarui: 2026-12-08 07:33 UTC. Catatan: 0 mesin, biaya $0.0000 (Rp0), terbuang $0.0000 (Rp0, 0%).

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
- VGA terbaik: RTX 5060 Ti 8 GB, $0.1233/jam, tarif unduhan $0.0000/GB, internet 768 Mb/s; kerja 0.38 menit per suara, pasang 7.4 menit.
- Saran isi batch: 48 (produksi 19/hari, tunggu maks 2.5 hari). Harga satuan $0.0011 (Rp21) = pasang $0.0003 + kerja $0.0008 + unduhan $0.0000; porsi pasang+unduhan 28%. Batas bawah batch sangat besar Rp16.

| VGA | $/jam | batch 1 | batch 5 | batch 10 | batch 20 | batch 30 | batch 48 | batch 50 | batch 75 | batch 100 | batch 150 | batch 200 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| RTX 5060 Ti 8 GB | 0.1233 | Rp296 | Rp71 | Rp43 | Rp29 | Rp24 | Rp21 | Rp20 | Rp19 | Rp18 | Rp17 | Rp16 |
| RTX 3060 Ti 8 GB | 0.0967 | Rp265 | Rp67 | Rp42 | Rp29 | Rp25 | Rp22 | Rp22 | Rp20 | Rp19 | Rp18 | Rp18 |
| RTX 3080 10 GB | 0.1565 | Rp370 | Rp86 | Rp51 | Rp33 | Rp27 | Rp22 | Rp22 | Rp20 | Rp19 | Rp17 | Rp17 |
| RTX 3070 Ti 8 GB | 0.1067 | Rp585 | Rp128 | Rp71 | Rp43 | Rp33 | Rp26 | Rp26 | Rp22 | Rp20 | Rp18 | Rp17 |
| RTX 3080 Ti 12 GB | 0.1422 | Rp653 | Rp140 | Rp76 | Rp44 | Rp34 | Rp26 | Rp25 | Rp21 | Rp19 | Rp17 | Rp16 |
| RTX 4070 12 GB | 0.1278 | Rp764 | Rp163 | Rp88 | Rp51 | Rp38 | Rp29 | Rp28 | Rp23 | Rp21 | Rp18 | Rp17 |

### blender-cycles

- Kebutuhan: CPU pengumpan yang kencang: 10 inti efektif ke atas, EPYC Zen3/Zen4 (Zen2 dan Xeon Gold 6342 lambat); VGA sedang cukup: di atas kelas RTX 2000 Ada (±12 TF) hampir tidak lebih cepat; VRAM 16 GB (6 proses Blender sekaligus); Driver NVIDIA 580 ke atas, CUDA 13; Disk 80 GB, unduhan ±3 GB per batch; Kerja per video ±32 menit: harga per jam paling menentukan, waktu pasang kecil jadi batch kecil pun hemat.
- VGA terbaik: RTX A4000 16 GB, $0.1363/jam, tarif unduhan $0.0391/GB, internet 936 Mb/s; kerja 31.71 menit per video, pasang 6.4 menit.
- Saran isi batch: 6 (produksi 3/hari, tunggu maks 2 hari). Harga satuan $0.0976 (Rp1.796) = pasang $0.0024 + kerja $0.0720 + unduhan $0.0196; porsi pasang+unduhan 23%. Batas bawah batch sangat besar Rp1.403.

| VGA | $/jam | batch 1 | batch 5 | batch 6 | batch 10 | batch 20 | batch 30 | batch 50 | batch 75 | batch 100 | batch 150 | batch 200 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| RTX A4000 16 GB | 0.1363 | Rp3.818 | Rp1.877 | Rp1.796 | Rp1.634 | Rp1.513 | Rp1.472 | Rp1.440 | Rp1.424 | Rp1.416 | Rp1.407 | Rp1.403 |
| RTX 4060 Ti 16 GB | 0.1622 | Rp2.070 | Rp1.694 | Rp1.679 | Rp1.648 | Rp1.624 | Rp1.616 | Rp1.610 | Rp1.607 | Rp1.605 | Rp1.604 | Rp1.603 |
| RTX 5060 Ti 16 GB | 0.1689 | Rp2.128 | Rp1.759 | Rp1.743 | Rp1.713 | Rp1.689 | Rp1.682 | Rp1.676 | Rp1.673 | Rp1.671 | Rp1.670 | Rp1.669 |
| RTX 4080 16 GB | 0.2244 | Rp2.807 | Rp2.332 | Rp2.312 | Rp2.272 | Rp2.243 | Rp2.233 | Rp2.225 | Rp2.221 | Rp2.219 | Rp2.217 | Rp2.216 |
| RTX 4080 SUPER 16 GB | 0.2556 | Rp3.176 | Rp2.651 | Rp2.630 | Rp2.586 | Rp2.553 | Rp2.542 | Rp2.533 | Rp2.529 | Rp2.527 | Rp2.525 | Rp2.524 |
| RTX 4000 Ada 20 GB | 0.2659 | Rp3.160 | Rp2.727 | Rp2.709 | Rp2.673 | Rp2.646 | Rp2.637 | Rp2.630 | Rp2.626 | Rp2.624 | Rp2.622 | Rp2.621 |

### webgl-chrome

- Kebutuhan: VGA GeForce kelas RTX 3060-3070 cukup: di atas RTX 3070 (22 TF) tidak lebih cepat; VRAM 8 GB; CPU 8 inti ke atas berclock tinggi (Chrome headless); Disk 20 GB, unduhan ±2 GB per batch; Kerja per video ±1,6 menit per menit film: waktu pasang setara 2-3 video, jadi batch 20-30 jauh lebih hemat dari 10.
- VGA terbaik: RTX 3060 Ti 8 GB, $0.0856/jam, tarif unduhan $0.0001/GB, internet 743 Mb/s; kerja 2 menit per video, pasang 4.4 menit.
- Saran isi batch: 9 (produksi 3/hari, tunggu maks 3 hari). Harga satuan $0.0041 (Rp76) = pasang $0.0007 + kerja $0.0029 + unduhan $0.0000; porsi pasang+unduhan 17%. Batas bawah batch sangat besar Rp64.

| VGA | $/jam | batch 1 | batch 5 | batch 9 | batch 10 | batch 20 | batch 30 | batch 50 | batch 75 | batch 100 | batch 150 | batch 200 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| RTX 3060 Ti 8 GB | 0.0856 | Rp181 | Rp87 | Rp76 | Rp75 | Rp69 | Rp67 | Rp66 | Rp65 | Rp64 | Rp64 | Rp64 |
| RTX 3070 Ti 8 GB | 0.1022 | Rp244 | Rp97 | Rp81 | Rp79 | Rp70 | Rp67 | Rp64 | Rp63 | Rp62 | Rp62 | Rp61 |
| RTX 3070 8 GB | 0.0989 | Rp284 | Rp107 | Rp88 | Rp85 | Rp74 | Rp70 | Rp68 | Rp66 | Rp65 | Rp65 | Rp64 |
| RTX 4060 Ti 8 GB | 0.1037 | Rp298 | Rp109 | Rp88 | Rp86 | Rp74 | Rp70 | Rp67 | Rp65 | Rp64 | Rp64 | Rp63 |
| RTX 4060 8 GB | 0.0844 | Rp281 | Rp111 | Rp92 | Rp90 | Rp79 | Rp75 | Rp73 | Rp71 | Rp70 | Rp70 | Rp70 |
| RTX 3080 10 GB | 0.1122 | Rp319 | Rp117 | Rp95 | Rp92 | Rp79 | Rp75 | Rp72 | Rp70 | Rp70 | Rp69 | Rp68 |

