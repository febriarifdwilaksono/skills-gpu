# Pelajaran otomatis: YT-Motion

Berkas ini ditulis otomatis oleh aplikasi YT-Motion (`server/gpuskill.mjs`) dari catatan tiap mesin GPU yang dihapus. Jangan diedit tangan: perubahan akan tertimpa saat aplikasi memperbarui. Pelajaran tulisan agen masuk ke `../pelajaran.md`; agen atau aplikasi lain menulis berkasnya sendiri di folder ini.

Diperbarui: 2026-12-08 05:04 UTC. Catatan: 0 mesin, biaya $0.0000 (Rp0), terbuang $0.0000 (Rp0, 0%).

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
| RTX 3060 Ti 8 GB | 0.0967 | Rp266 | Rp67 | Rp42 | Rp29 | Rp25 | Rp22 | Rp22 | Rp20 | Rp19 | Rp19 | Rp18 |
| RTX 3080 Ti 12 GB | 0.1753 | Rp438 | Rp100 | Rp57 | Rp36 | Rp29 | Rp24 | Rp23 | Rp20 | Rp19 | Rp18 | Rp17 |
| RTX 4060 Ti 8 GB | 0.1367 | Rp448 | Rp104 | Rp61 | Rp39 | Rp32 | Rp26 | Rp26 | Rp23 | Rp22 | Rp20 | Rp20 |
| RTX 5070 12 GB | 0.1531 | Rp628 | Rp137 | Rp76 | Rp45 | Rp35 | Rp27 | Rp27 | Rp23 | Rp21 | Rp19 | Rp18 |
| RTX 3060 12 GB | 0.0833 | Rp535 | Rp122 | Rp70 | Rp45 | Rp36 | Rp30 | Rp29 | Rp26 | Rp24 | Rp22 | Rp21 |

### blender-cycles

- Kebutuhan: CPU pengumpan yang kencang: 10 inti efektif ke atas, EPYC Zen3/Zen4 (Zen2 dan Xeon Gold 6342 lambat); VGA sedang cukup: di atas kelas RTX 2000 Ada (±12 TF) hampir tidak lebih cepat; VRAM 16 GB (6 proses Blender sekaligus); Driver NVIDIA 580 ke atas, CUDA 13; Disk 80 GB, unduhan ±3 GB per batch; Kerja per video ±32 menit: harga per jam paling menentukan, waktu pasang kecil jadi batch kecil pun hemat.
- VGA terbaik: RTX 5060 Ti 16 GB, $0.1496/jam, tarif unduhan $0.0026/GB, internet 946 Mb/s; kerja 31.71 menit per video, pasang 6.4 menit.
- Saran isi batch: 6 (produksi 3/hari, tunggu maks 2 hari). Harga satuan $0.0842 (Rp1.549) = pasang $0.0027 + kerja $0.0791 + unduhan $0.0013; porsi pasang+unduhan 5%. Batas bawah batch sangat besar Rp1.479.

| VGA | $/jam | batch 1 | batch 5 | batch 6 | batch 10 | batch 20 | batch 30 | batch 50 | batch 75 | batch 100 | batch 150 | batch 200 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| RTX 5060 Ti 16 GB | 0.1496 | Rp1.915 | Rp1.564 | Rp1.549 | Rp1.520 | Rp1.498 | Rp1.491 | Rp1.485 | Rp1.482 | Rp1.481 | Rp1.479 | Rp1.479 |
| RTX 4070 Ti SUPER 16 GB | 0.157 | Rp2.018 | Rp1.643 | Rp1.627 | Rp1.596 | Rp1.573 | Rp1.565 | Rp1.559 | Rp1.556 | Rp1.554 | Rp1.552 | Rp1.552 |
| RTX 4060 Ti 16 GB | 0.1422 | Rp2.203 | Rp1.840 | Rp1.825 | Rp1.795 | Rp1.772 | Rp1.764 | Rp1.758 | Rp1.755 | Rp1.754 | Rp1.752 | Rp1.751 |
| RTX 5070 Ti 16 GB | 0.2015 | Rp2.892 | Rp2.175 | Rp2.145 | Rp2.085 | Rp2.040 | Rp2.025 | Rp2.014 | Rp2.008 | Rp2.004 | Rp2.002 | Rp2.000 |
| RTX A4000 16 GB | 0.197 | Rp4.535 | Rp2.498 | Rp2.413 | Rp2.244 | Rp2.116 | Rp2.074 | Rp2.040 | Rp2.023 | Rp2.014 | Rp2.006 | Rp2.002 |
| RTX 4080 16 GB | 0.2244 | Rp2.806 | Rp2.331 | Rp2.312 | Rp2.272 | Rp2.243 | Rp2.233 | Rp2.225 | Rp2.221 | Rp2.219 | Rp2.217 | Rp2.216 |

### webgl-chrome

- Kebutuhan: VGA GeForce kelas RTX 3060-3070 cukup: di atas RTX 3070 (22 TF) tidak lebih cepat; VRAM 8 GB; CPU 8 inti ke atas berclock tinggi (Chrome headless); Disk 20 GB, unduhan ±2 GB per batch; Kerja per video ±1,6 menit per menit film: waktu pasang setara 2-3 video, jadi batch 20-30 jauh lebih hemat dari 10.
- VGA terbaik: RTX 4060 8 GB, $0.0722/jam, tarif unduhan $0.0026/GB, internet 765 Mb/s; kerja 2.15 menit per video, pasang 4.3 menit.
- Saran isi batch: 9 (produksi 3/hari, tunggu maks 3 hari). Harga satuan $0.0044 (Rp80) = pasang $0.0006 + kerja $0.0026 + unduhan $0.0006; porsi pasang+unduhan 26%. Batas bawah batch sangat besar Rp60.

| VGA | $/jam | batch 1 | batch 5 | batch 9 | batch 10 | batch 20 | batch 30 | batch 50 | batch 75 | batch 100 | batch 150 | batch 200 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| RTX 4060 8 GB | 0.0722 | Rp251 | Rp97 | Rp80 | Rp78 | Rp68 | Rp65 | Rp63 | Rp61 | Rp61 | Rp60 | Rp60 |
| RTX 3060 Ti 8 GB | 0.0722 | Rp314 | Rp108 | Rp85 | Rp82 | Rp70 | Rp65 | Rp62 | Rp60 | Rp59 | Rp59 | Rp58 |
| RTX 4060 Ti 8 GB | 0.1256 | Rp255 | Rp109 | Rp93 | Rp91 | Rp82 | Rp78 | Rp76 | Rp75 | Rp74 | Rp73 | Rp73 |
| RTX 4070 SUPER 12 GB | 0.097 | Rp374 | Rp123 | Rp95 | Rp92 | Rp76 | Rp71 | Rp67 | Rp65 | Rp63 | Rp63 | Rp62 |
| RTX 3060 12 GB | 0.0985 | Rp220 | Rp115 | Rp104 | Rp102 | Rp96 | Rp94 | Rp92 | Rp91 | Rp91 | Rp90 | Rp90 |
| RTX 4070 Ti SUPER 16 GB | 0.1293 | Rp351 | Rp132 | Rp107 | Rp104 | Rp91 | Rp86 | Rp82 | Rp80 | Rp79 | Rp79 | Rp78 |

