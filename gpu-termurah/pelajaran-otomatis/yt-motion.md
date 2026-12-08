# Pelajaran otomatis: YT-Motion

Berkas ini ditulis otomatis oleh aplikasi YT-Motion (`server/gpuskill.mjs`) dari catatan tiap mesin GPU yang dihapus. Jangan diedit tangan: perubahan akan tertimpa saat aplikasi memperbarui. Pelajaran tulisan agen masuk ke `../pelajaran.md`; agen atau aplikasi lain menulis berkasnya sendiri di folder ini.

Diperbarui: 2026-12-08 07:04 UTC. Catatan: 0 mesin, biaya $0.0000 (Rp0), terbuang $0.0000 (Rp0, 0%).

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
| RTX 3060 12 GB | 0.0833 | Rp535 | Rp122 | Rp70 | Rp45 | Rp36 | Rp30 | Rp29 | Rp26 | Rp24 | Rp22 | Rp21 |
| RTX 3080 Ti 12 GB | 0.1589 | Rp724 | Rp156 | Rp85 | Rp49 | Rp38 | Rp29 | Rp28 | Rp23 | Rp21 | Rp19 | Rp17 |
| RTX 4070 12 GB | 0.1278 | Rp764 | Rp163 | Rp88 | Rp51 | Rp38 | Rp29 | Rp28 | Rp23 | Rp21 | Rp18 | Rp17 |
| RTX 3080 10 GB | 0.1622 | Rp779 | Rp169 | Rp93 | Rp54 | Rp42 | Rp32 | Rp31 | Rp26 | Rp24 | Rp21 | Rp20 |
| RTX 4060 Ti 16 GB | 0.0967 | Rp893 | Rp189 | Rp101 | Rp57 | Rp43 | Rp31 | Rp31 | Rp25 | Rp22 | Rp19 | Rp17 |

### blender-cycles

- Kebutuhan: CPU pengumpan yang kencang: 10 inti efektif ke atas, EPYC Zen3/Zen4 (Zen2 dan Xeon Gold 6342 lambat); VGA sedang cukup: di atas kelas RTX 2000 Ada (±12 TF) hampir tidak lebih cepat; VRAM 16 GB (6 proses Blender sekaligus); Driver NVIDIA 580 ke atas, CUDA 13; Disk 80 GB, unduhan ±3 GB per batch; Kerja per video ±32 menit: harga per jam paling menentukan, waktu pasang kecil jadi batch kecil pun hemat.
- VGA terbaik: RTX 5060 Ti 16 GB, $0.1496/jam, tarif unduhan $0.0026/GB, internet 945 Mb/s; kerja 31.71 menit per video, pasang 6.4 menit.
- Saran isi batch: 6 (produksi 3/hari, tunggu maks 2 hari). Harga satuan $0.0842 (Rp1.549) = pasang $0.0027 + kerja $0.0791 + unduhan $0.0013; porsi pasang+unduhan 5%. Batas bawah batch sangat besar Rp1.479.

| VGA | $/jam | batch 1 | batch 5 | batch 6 | batch 10 | batch 20 | batch 30 | batch 50 | batch 75 | batch 100 | batch 150 | batch 200 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| RTX 5060 Ti 16 GB | 0.1496 | Rp1.915 | Rp1.564 | Rp1.549 | Rp1.520 | Rp1.498 | Rp1.491 | Rp1.485 | Rp1.482 | Rp1.481 | Rp1.479 | Rp1.479 |
| RTX 4070 Ti SUPER 16 GB | 0.1822 | Rp2.316 | Rp1.901 | Rp1.884 | Rp1.849 | Rp1.823 | Rp1.815 | Rp1.808 | Rp1.804 | Rp1.803 | Rp1.801 | Rp1.800 |
| RTX 4060 Ti 16 GB | 0.1737 | Rp3.143 | Rp2.017 | Rp1.970 | Rp1.876 | Rp1.805 | Rp1.782 | Rp1.763 | Rp1.754 | Rp1.749 | Rp1.744 | Rp1.742 |
| RTX A4000 16 GB | 0.1778 | Rp4.292 | Rp2.298 | Rp2.215 | Rp2.049 | Rp1.924 | Rp1.883 | Rp1.850 | Rp1.833 | Rp1.825 | Rp1.817 | Rp1.812 |
| RTX 5070 Ti 16 GB | 0.2116 | Rp2.603 | Rp2.189 | Rp2.172 | Rp2.137 | Rp2.111 | Rp2.103 | Rp2.096 | Rp2.092 | Rp2.090 | Rp2.089 | Rp2.088 |
| RTX 4080 16 GB | 0.2622 | Rp3.297 | Rp2.728 | Rp2.704 | Rp2.656 | Rp2.621 | Rp2.609 | Rp2.599 | Rp2.595 | Rp2.592 | Rp2.590 | Rp2.589 |

### webgl-chrome

- Kebutuhan: VGA GeForce kelas RTX 3060-3070 cukup: di atas RTX 3070 (22 TF) tidak lebih cepat; VRAM 8 GB; CPU 8 inti ke atas berclock tinggi (Chrome headless); Disk 20 GB, unduhan ±2 GB per batch; Kerja per video ±1,6 menit per menit film: waktu pasang setara 2-3 video, jadi batch 20-30 jauh lebih hemat dari 10.
- VGA terbaik: RTX 3070 8 GB, $0.0885/jam, tarif unduhan $0.0026/GB, internet 602 Mb/s; kerja 1.6 menit per video, pasang 4.4 menit.
- Saran isi batch: 9 (produksi 3/hari, tunggu maks 3 hari). Harga satuan $0.0044 (Rp81) = pasang $0.0007 + kerja $0.0024 + unduhan $0.0006; porsi pasang+unduhan 30%. Batas bawah batch sangat besar Rp58.

| VGA | $/jam | batch 1 | batch 5 | batch 9 | batch 10 | batch 20 | batch 30 | batch 50 | batch 75 | batch 100 | batch 150 | batch 200 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| RTX 3070 8 GB | 0.0885 | Rp273 | Rp100 | Rp81 | Rp78 | Rp68 | Rp64 | Rp61 | Rp60 | Rp59 | Rp58 | Rp58 |
| RTX 4060 Ti 8 GB | 0.1037 | Rp298 | Rp109 | Rp88 | Rp86 | Rp74 | Rp70 | Rp67 | Rp65 | Rp64 | Rp64 | Rp63 |
| RTX 4060 8 GB | 0.0844 | Rp281 | Rp111 | Rp92 | Rp90 | Rp79 | Rp75 | Rp73 | Rp71 | Rp70 | Rp70 | Rp70 |
| RTX 4070 12 GB | 0.1226 | Rp301 | Rp118 | Rp98 | Rp95 | Rp84 | Rp80 | Rp77 | Rp75 | Rp75 | Rp74 | Rp73 |
| RTX 3060 12 GB | 0.0985 | Rp220 | Rp115 | Rp104 | Rp102 | Rp96 | Rp94 | Rp92 | Rp91 | Rp91 | Rp90 | Rp90 |
| RTX 4070 Ti SUPER 16 GB | 0.1444 | Rp377 | Rp144 | Rp118 | Rp115 | Rp100 | Rp95 | Rp91 | Rp89 | Rp88 | Rp87 | Rp87 |

