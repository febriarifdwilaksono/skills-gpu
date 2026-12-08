# Pelajaran otomatis: YT-Motion

Berkas ini ditulis otomatis oleh aplikasi YT-Motion (`server/gpuskill.mjs`) dari catatan tiap mesin GPU yang dihapus. Jangan diedit tangan: perubahan akan tertimpa saat aplikasi memperbarui. Pelajaran tulisan agen masuk ke `../pelajaran.md`; agen atau aplikasi lain menulis berkasnya sendiri di folder ini.

Diperbarui: 2026-12-08 07:23 UTC. Catatan: 0 mesin, biaya $0.0000 (Rp0), terbuang $0.0000 (Rp0, 0%).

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
| RTX 3070 Ti 8 GB | 0.1067 | Rp585 | Rp128 | Rp71 | Rp43 | Rp33 | Rp26 | Rp26 | Rp22 | Rp20 | Rp18 | Rp17 |
| RTX 3080 Ti 12 GB | 0.1422 | Rp653 | Rp140 | Rp76 | Rp44 | Rp34 | Rp26 | Rp25 | Rp21 | Rp19 | Rp17 | Rp16 |
| RTX 3080 10 GB | 0.1683 | Rp660 | Rp145 | Rp81 | Rp49 | Rp38 | Rp30 | Rp29 | Rp25 | Rp23 | Rp21 | Rp20 |
| RTX 3060 12 GB | 0.1356 | Rp328 | Rp90 | Rp60 | Rp45 | Rp40 | Rp36 | Rp36 | Rp34 | Rp33 | Rp32 | Rp31 |

### blender-cycles

- Kebutuhan: CPU pengumpan yang kencang: 10 inti efektif ke atas, EPYC Zen3/Zen4 (Zen2 dan Xeon Gold 6342 lambat); VGA sedang cukup: di atas kelas RTX 2000 Ada (±12 TF) hampir tidak lebih cepat; VRAM 16 GB (6 proses Blender sekaligus); Driver NVIDIA 580 ke atas, CUDA 13; Disk 80 GB, unduhan ±3 GB per batch; Kerja per video ±32 menit: harga per jam paling menentukan, waktu pasang kecil jadi batch kecil pun hemat.
- VGA terbaik: RTX 4060 Ti 16 GB, $0.1556/jam, tarif unduhan $0.0026/GB, internet 211 Mb/s; kerja 31.71 menit per video, pasang 7.9 menit.
- Saran isi batch: 6 (produksi 3/hari, tunggu maks 2 hari). Harga satuan $0.0882 (Rp1.622) = pasang $0.0034 + kerja $0.0822 + unduhan $0.0013; porsi pasang+unduhan 5%. Batas bawah batch sangat besar Rp1.538.

| VGA | $/jam | batch 1 | batch 5 | batch 6 | batch 10 | batch 20 | batch 30 | batch 50 | batch 75 | batch 100 | batch 150 | batch 200 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| RTX 4060 Ti 16 GB | 0.1556 | Rp2.056 | Rp1.640 | Rp1.622 | Rp1.588 | Rp1.562 | Rp1.553 | Rp1.546 | Rp1.542 | Rp1.541 | Rp1.539 | Rp1.538 |
| RTX A4000 16 GB | 0.1363 | Rp3.819 | Rp1.877 | Rp1.796 | Rp1.634 | Rp1.513 | Rp1.472 | Rp1.440 | Rp1.424 | Rp1.416 | Rp1.407 | Rp1.403 |
| RTX 5060 Ti 16 GB | 0.1356 | Rp1.962 | Rp1.724 | Rp1.715 | Rp1.695 | Rp1.680 | Rp1.675 | Rp1.671 | Rp1.669 | Rp1.668 | Rp1.667 | Rp1.667 |
| RTX 4070 Ti SUPER 16 GB | 0.1778 | Rp2.259 | Rp1.855 | Rp1.838 | Rp1.805 | Rp1.779 | Rp1.771 | Rp1.764 | Rp1.761 | Rp1.759 | Rp1.758 | Rp1.757 |
| RTX 5070 Ti 16 GB | 0.2116 | Rp2.603 | Rp2.189 | Rp2.172 | Rp2.137 | Rp2.111 | Rp2.103 | Rp2.096 | Rp2.092 | Rp2.090 | Rp2.089 | Rp2.088 |
| RTX 4000 Ada 20 GB | 0.2489 | Rp3.071 | Rp2.578 | Rp2.557 | Rp2.516 | Rp2.485 | Rp2.475 | Rp2.467 | Rp2.462 | Rp2.460 | Rp2.458 | Rp2.457 |

### webgl-chrome

- Kebutuhan: VGA GeForce kelas RTX 3060-3070 cukup: di atas RTX 3070 (22 TF) tidak lebih cepat; VRAM 8 GB; CPU 8 inti ke atas berclock tinggi (Chrome headless); Disk 20 GB, unduhan ±2 GB per batch; Kerja per video ±1,6 menit per menit film: waktu pasang setara 2-3 video, jadi batch 20-30 jauh lebih hemat dari 10.
- VGA terbaik: RTX 3060 Ti 8 GB, $0.0856/jam, tarif unduhan $0.0001/GB, internet 743 Mb/s; kerja 2 menit per video, pasang 4.4 menit.
- Saran isi batch: 9 (produksi 3/hari, tunggu maks 3 hari). Harga satuan $0.0041 (Rp76) = pasang $0.0007 + kerja $0.0029 + unduhan $0.0000; porsi pasang+unduhan 17%. Batas bawah batch sangat besar Rp64.

| VGA | $/jam | batch 1 | batch 5 | batch 9 | batch 10 | batch 20 | batch 30 | batch 50 | batch 75 | batch 100 | batch 150 | batch 200 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| RTX 3060 Ti 8 GB | 0.0856 | Rp181 | Rp87 | Rp76 | Rp75 | Rp69 | Rp67 | Rp66 | Rp65 | Rp64 | Rp64 | Rp64 |
| RTX 3070 Ti 8 GB | 0.1022 | Rp244 | Rp97 | Rp81 | Rp79 | Rp70 | Rp67 | Rp64 | Rp63 | Rp62 | Rp62 | Rp61 |
| RTX 4060 Ti 8 GB | 0.1037 | Rp298 | Rp109 | Rp88 | Rp86 | Rp74 | Rp70 | Rp67 | Rp65 | Rp64 | Rp64 | Rp63 |
| RTX 4060 8 GB | 0.0922 | Rp295 | Rp118 | Rp99 | Rp97 | Rp86 | Rp82 | Rp79 | Rp77 | Rp77 | Rp76 | Rp76 |
| RTX 3070 8 GB | 0.117 | Rp324 | Rp124 | Rp102 | Rp99 | Rp87 | Rp82 | Rp79 | Rp77 | Rp77 | Rp76 | Rp75 |
| RTX 3060 12 GB | 0.0985 | Rp220 | Rp115 | Rp104 | Rp102 | Rp96 | Rp94 | Rp92 | Rp91 | Rp91 | Rp90 | Rp90 |

