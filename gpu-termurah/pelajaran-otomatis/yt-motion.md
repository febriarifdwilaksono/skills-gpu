# Pelajaran otomatis: YT-Motion

Berkas ini ditulis otomatis oleh aplikasi YT-Motion (`server/gpuskill.mjs`) dari catatan tiap mesin GPU yang dihapus. Jangan diedit tangan: perubahan akan tertimpa saat aplikasi memperbarui. Pelajaran tulisan agen masuk ke `../pelajaran.md`; agen atau aplikasi lain menulis berkasnya sendiri di folder ini.

Diperbarui: 2026-12-08 03:10 UTC. Catatan: 0 mesin, biaya $0.0000 (Rp0), terbuang $0.0000 (Rp0, 0%).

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
- VGA terbaik: RTX 5060 Ti 16 GB, $0.1233/jam, tarif unduhan $0.0000/GB, internet 765 Mb/s; kerja 0.38 menit per suara, pasang 7.4 menit.
- Saran isi batch: 48 (produksi 19/hari, tunggu maks 2.5 hari). Harga satuan $0.0011 (Rp21) = pasang $0.0003 + kerja $0.0008 + unduhan $0.0000; porsi pasang+unduhan 28%. Batas bawah batch sangat besar Rp16.

| VGA | $/jam | batch 1 | batch 5 | batch 10 | batch 20 | batch 30 | batch 48 | batch 50 | batch 75 | batch 100 | batch 150 | batch 200 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| RTX 5060 Ti 16 GB | 0.1233 | Rp296 | Rp71 | Rp43 | Rp29 | Rp24 | Rp21 | Rp20 | Rp19 | Rp18 | Rp17 | Rp16 |
| RTX 3060 Ti 8 GB | 0.0967 | Rp266 | Rp67 | Rp42 | Rp29 | Rp25 | Rp22 | Rp22 | Rp20 | Rp19 | Rp19 | Rp18 |
| RTX 4060 Ti 16 GB | 0.1353 | Rp311 | Rp76 | Rp47 | Rp32 | Rp27 | Rp24 | Rp23 | Rp21 | Rp20 | Rp19 | Rp19 |
| RTX 3060 12 GB | 0.1356 | Rp328 | Rp90 | Rp60 | Rp45 | Rp40 | Rp36 | Rp36 | Rp34 | Rp33 | Rp32 | Rp31 |
| RTX A4000 16 GB | 0.1311 | Rp672 | Rp150 | Rp85 | Rp52 | Rp41 | Rp33 | Rp33 | Rp28 | Rp26 | Rp24 | Rp23 |
| RTX 3080 10 GB | 0.1622 | Rp780 | Rp169 | Rp93 | Rp54 | Rp42 | Rp32 | Rp31 | Rp26 | Rp24 | Rp21 | Rp20 |

### blender-cycles

- Kebutuhan: CPU pengumpan yang kencang: 10 inti efektif ke atas, EPYC Zen3/Zen4 (Zen2 dan Xeon Gold 6342 lambat); VGA sedang cukup: di atas kelas RTX 2000 Ada (±12 TF) hampir tidak lebih cepat; VRAM 16 GB (6 proses Blender sekaligus); Driver NVIDIA 580 ke atas, CUDA 13; Disk 80 GB, unduhan ±3 GB per batch; Kerja per video ±32 menit: harga per jam paling menentukan, waktu pasang kecil jadi batch kecil pun hemat.
- VGA terbaik: RTX 5060 Ti 16 GB, $0.1156/jam, tarif unduhan $0.0026/GB, internet 928 Mb/s; kerja 39.64 menit per video, pasang 6.4 menit.
- Saran isi batch: 6 (produksi 3/hari, tunggu maks 2 hari). Harga satuan $0.0807 (Rp1.485) = pasang $0.0021 + kerja $0.0764 + unduhan $0.0013; porsi pasang+unduhan 4%. Batas bawah batch sangat besar Rp1.425.

| VGA | $/jam | batch 1 | batch 5 | batch 6 | batch 10 | batch 20 | batch 30 | batch 50 | batch 75 | batch 100 | batch 150 | batch 200 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| RTX 5060 Ti 16 GB | 0.1156 | Rp1.794 | Rp1.497 | Rp1.485 | Rp1.460 | Rp1.441 | Rp1.435 | Rp1.430 | Rp1.428 | Rp1.426 | Rp1.425 | Rp1.425 |
| RTX 4060 Ti 16 GB | 0.1422 | Rp2.203 | Rp1.840 | Rp1.825 | Rp1.795 | Rp1.772 | Rp1.764 | Rp1.758 | Rp1.755 | Rp1.754 | Rp1.752 | Rp1.751 |
| RTX 4070 Ti SUPER 16 GB | 0.1881 | Rp2.324 | Rp1.948 | Rp1.932 | Rp1.901 | Rp1.877 | Rp1.870 | Rp1.863 | Rp1.860 | Rp1.859 | Rp1.857 | Rp1.856 |
| RTX 5070 Ti 16 GB | 0.2116 | Rp2.603 | Rp2.189 | Rp2.172 | Rp2.137 | Rp2.111 | Rp2.103 | Rp2.096 | Rp2.092 | Rp2.090 | Rp2.089 | Rp2.088 |
| RTX A4000 16 GB | 0.197 | Rp4.535 | Rp2.498 | Rp2.413 | Rp2.244 | Rp2.116 | Rp2.074 | Rp2.040 | Rp2.023 | Rp2.014 | Rp2.006 | Rp2.002 |
| RTX 4080 16 GB | 0.2244 | Rp2.806 | Rp2.332 | Rp2.312 | Rp2.272 | Rp2.243 | Rp2.233 | Rp2.225 | Rp2.221 | Rp2.219 | Rp2.217 | Rp2.216 |

### webgl-chrome

- Kebutuhan: VGA GeForce kelas RTX 3060-3070 cukup: di atas RTX 3070 (22 TF) tidak lebih cepat; VRAM 8 GB; CPU 8 inti ke atas berclock tinggi (Chrome headless); Disk 20 GB, unduhan ±2 GB per batch; Kerja per video ±1,6 menit per menit film: waktu pasang setara 2-3 video, jadi batch 20-30 jauh lebih hemat dari 10.
- VGA terbaik: RTX 3060 Ti 8 GB, $0.0722/jam, tarif unduhan $0.0039/GB, internet 234 Mb/s; kerja 2 menit per video, pasang 5.1 menit.
- Saran isi batch: 9 (produksi 3/hari, tunggu maks 3 hari). Harga satuan $0.0046 (Rp85) = pasang $0.0007 + kerja $0.0024 + unduhan $0.0009; porsi pasang+unduhan 33%. Batas bawah batch sangat besar Rp58.

| VGA | $/jam | batch 1 | batch 5 | batch 9 | batch 10 | batch 20 | batch 30 | batch 50 | batch 75 | batch 100 | batch 150 | batch 200 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| RTX 3060 Ti 8 GB | 0.0722 | Rp314 | Rp108 | Rp85 | Rp82 | Rp70 | Rp65 | Rp62 | Rp60 | Rp59 | Rp59 | Rp58 |
| RTX 4060 8 GB | 0.0844 | Rp281 | Rp111 | Rp92 | Rp90 | Rp79 | Rp75 | Rp73 | Rp71 | Rp70 | Rp70 | Rp70 |
| RTX 3060 12 GB | 0.0746 | Rp267 | Rp109 | Rp92 | Rp90 | Rp80 | Rp77 | Rp74 | Rp73 | Rp72 | Rp71 | Rp71 |
| RTX 4070 SUPER 12 GB | 0.097 | Rp374 | Rp123 | Rp95 | Rp92 | Rp76 | Rp71 | Rp67 | Rp65 | Rp63 | Rp63 | Rp62 |
| RTX 4060 Ti 8 GB | 0.1261 | Rp337 | Rp127 | Rp104 | Rp101 | Rp88 | Rp84 | Rp80 | Rp78 | Rp78 | Rp77 | Rp76 |
| RTX 4070 Ti 12 GB | 0.1389 | Rp360 | Rp138 | Rp113 | Rp110 | Rp96 | Rp92 | Rp88 | Rp86 | Rp85 | Rp84 | Rp84 |

