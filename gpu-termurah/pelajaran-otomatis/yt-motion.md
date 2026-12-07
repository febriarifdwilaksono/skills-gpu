# Pelajaran otomatis: YT-Motion

Berkas ini ditulis otomatis oleh aplikasi YT-Motion (`server/gpuskill.mjs`) dari catatan tiap mesin GPU yang dihapus. Jangan diedit tangan: perubahan akan tertimpa saat aplikasi memperbarui. Pelajaran tulisan agen masuk ke `../pelajaran.md`; agen atau aplikasi lain menulis berkasnya sendiri di folder ini.

Diperbarui: 2026-12-07 06:28 UTC. Catatan: 0 mesin, biaya $0.0000 (Rp0), terbuang $0.0000 (Rp0, 0%).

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
- VGA terbaik: RTX 5060 Ti 16 GB, $0.1233/jam, tarif unduhan $0.0000/GB, internet 801 Mb/s; kerja 0.38 menit per suara, pasang 7.3 menit.
- Saran isi batch: 48 (produksi 19/hari, tunggu maks 2.5 hari). Harga satuan $0.0011 (Rp20) = pasang $0.0003 + kerja $0.0008 + unduhan $0.0000; porsi pasang+unduhan 29%. Batas bawah batch sangat besar Rp16.

| VGA | $/jam | batch 1 | batch 5 | batch 10 | batch 20 | batch 30 | batch 48 | batch 50 | batch 75 | batch 100 | batch 150 | batch 200 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| RTX 5060 Ti 16 GB | 0.1233 | Rp291 | Rp70 | Rp42 | Rp28 | Rp24 | Rp20 | Rp20 | Rp18 | Rp17 | Rp16 | Rp16 |
| RTX 4060 Ti 8 GB | 0.1367 | Rp449 | Rp103 | Rp60 | Rp39 | Rp31 | Rp26 | Rp26 | Rp23 | Rp21 | Rp20 | Rp19 |
| RTX 3080 Ti 12 GB | 0.1589 | Rp711 | Rp153 | Rp83 | Rp48 | Rp36 | Rp27 | Rp27 | Rp22 | Rp20 | Rp17 | Rp16 |
| RTX 3080 10 GB | 0.1622 | Rp780 | Rp168 | Rp92 | Rp53 | Rp40 | Rp31 | Rp30 | Rp25 | Rp23 | Rp20 | Rp19 |
| RTX 4070 SUPER 12 GB | 0.14 | Rp981 | Rp205 | Rp108 | Rp59 | Rp43 | Rp31 | Rp30 | Rp24 | Rp21 | Rp17 | Rp16 |
| RTX 4070 Ti 12 GB | 0.15 | Rp1.002 | Rp209 | Rp109 | Rp60 | Rp43 | Rp31 | Rp30 | Rp24 | Rp20 | Rp17 | Rp15 |

### blender-cycles

- Kebutuhan: CPU pengumpan yang kencang: 10 inti efektif ke atas, EPYC Zen3/Zen4 (Zen2 dan Xeon Gold 6342 lambat); VGA sedang cukup: di atas kelas RTX 2000 Ada (±12 TF) hampir tidak lebih cepat; VRAM 16 GB (6 proses Blender sekaligus); Driver NVIDIA 580 ke atas, CUDA 13; Disk 80 GB, unduhan ±3 GB per batch; Kerja per video ±32 menit: harga per jam paling menentukan, waktu pasang kecil jadi batch kecil pun hemat.
- VGA terbaik: RTX A4000 16 GB, $0.1644/jam, tarif unduhan $0.0026/GB, internet 782 Mb/s; kerja 31.71 menit per video, pasang 6.5 menit.
- Saran isi batch: 6 (produksi 3/hari, tunggu maks 2 hari). Harga satuan $0.0912 (Rp1.677) = pasang $0.0030 + kerja $0.0869 + unduhan $0.0013; porsi pasang+unduhan 5%. Batas bawah batch sangat besar Rp1.601.

| VGA | $/jam | batch 1 | batch 5 | batch 6 | batch 10 | batch 20 | batch 30 | batch 50 | batch 75 | batch 100 | batch 150 | batch 200 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| RTX A4000 16 GB | 0.1644 | Rp2.071 | Rp1.693 | Rp1.677 | Rp1.646 | Rp1.622 | Rp1.614 | Rp1.608 | Rp1.605 | Rp1.603 | Rp1.602 | Rp1.601 |
| RTX 5060 Ti 16 GB | 0.1689 | Rp2.103 | Rp1.735 | Rp1.719 | Rp1.689 | Rp1.666 | Rp1.658 | Rp1.652 | Rp1.649 | Rp1.647 | Rp1.646 | Rp1.645 |
| RTX 4070 Ti SUPER 16 GB | 0.1689 | Rp2.134 | Rp1.741 | Rp1.724 | Rp1.692 | Rp1.667 | Rp1.659 | Rp1.652 | Rp1.649 | Rp1.647 | Rp1.646 | Rp1.645 |
| RTX 4060 Ti 16 GB | 0.1422 | Rp2.183 | Rp1.819 | Rp1.804 | Rp1.774 | Rp1.751 | Rp1.744 | Rp1.738 | Rp1.735 | Rp1.733 | Rp1.732 | Rp1.731 |
| A10 22 GB | 0.2489 | Rp3.063 | Rp2.549 | Rp2.527 | Rp2.485 | Rp2.453 | Rp2.442 | Rp2.433 | Rp2.429 | Rp2.427 | Rp2.425 | Rp2.424 |
| RTX 5070 Ti 16 GB | 0.2489 | Rp3.075 | Rp2.551 | Rp2.529 | Rp2.486 | Rp2.453 | Rp2.442 | Rp2.433 | Rp2.429 | Rp2.427 | Rp2.425 | Rp2.424 |

### webgl-chrome

- Kebutuhan: VGA GeForce kelas RTX 3060-3070 cukup: di atas RTX 3070 (22 TF) tidak lebih cepat; VRAM 8 GB; CPU 8 inti ke atas berclock tinggi (Chrome headless); Disk 20 GB, unduhan ±2 GB per batch; Kerja per video ±1,6 menit per menit film: waktu pasang setara 2-3 video, jadi batch 20-30 jauh lebih hemat dari 10.
- VGA terbaik: RTX 3060 Ti 8 GB, $0.0722/jam, tarif unduhan $0.0039/GB, internet 615 Mb/s; kerja 2 menit per video, pasang 4.4 menit.
- Saran isi batch: 9 (produksi 3/hari, tunggu maks 3 hari). Harga satuan $0.0039 (Rp71) = pasang $0.0006 + kerja $0.0024 + unduhan $0.0009; porsi pasang+unduhan 38%. Batas bawah batch sangat besar Rp46.

| VGA | $/jam | batch 1 | batch 5 | batch 9 | batch 10 | batch 20 | batch 30 | batch 50 | batch 75 | batch 100 | batch 150 | batch 200 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| RTX 3060 Ti 8 GB | 0.0722 | Rp286 | Rp93 | Rp71 | Rp69 | Rp56 | Rp52 | Rp49 | Rp48 | Rp47 | Rp46 | Rp46 |
| RTX 4060 Ti 8 GB | 0.1256 | Rp240 | Rp93 | Rp77 | Rp75 | Rp66 | Rp63 | Rp61 | Rp59 | Rp59 | Rp58 | Rp58 |
| RTX 3070 8 GB | 0.1104 | Rp295 | Rp102 | Rp81 | Rp78 | Rp66 | Rp62 | Rp59 | Rp57 | Rp56 | Rp56 | Rp55 |
| RTX 3060 12 GB | 0.0793 | Rp268 | Rp103 | Rp85 | Rp83 | Rp72 | Rp69 | Rp66 | Rp65 | Rp64 | Rp63 | Rp63 |
| RTX 4070 Ti 12 GB | 0.1389 | Rp341 | Rp118 | Rp94 | Rp91 | Rp77 | Rp72 | Rp68 | Rp67 | Rp66 | Rp65 | Rp64 |
| RTX 3080 10 GB | 0.1539 | Rp314 | Rp118 | Rp97 | Rp94 | Rp82 | Rp78 | Rp75 | Rp73 | Rp72 | Rp71 | Rp71 |

