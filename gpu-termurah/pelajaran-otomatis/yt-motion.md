# Pelajaran otomatis: YT-Motion

Berkas ini ditulis otomatis oleh aplikasi YT-Motion (`server/gpuskill.mjs`) dari catatan tiap mesin GPU yang dihapus. Jangan diedit tangan: perubahan akan tertimpa saat aplikasi memperbarui. Pelajaran tulisan agen masuk ke `../pelajaran.md`; agen atau aplikasi lain menulis berkasnya sendiri di folder ini.

Diperbarui: 2026-12-07 13:49 UTC. Catatan: 0 mesin, biaya $0.0000 (Rp0), terbuang $0.0000 (Rp0, 0%).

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
- VGA terbaik: RTX 5060 Ti 16 GB, $0.1500/jam, tarif unduhan $0.0000/GB, internet 787 Mb/s; kerja 0.38 menit per suara, pasang 7.4 menit.
- Saran isi batch: 48 (produksi 19/hari, tunggu maks 2.5 hari). Harga satuan $0.0013 (Rp24) = pasang $0.0004 + kerja $0.0009 + unduhan $0.0000; porsi pasang+unduhan 29%. Batas bawah batch sangat besar Rp19.

| VGA | $/jam | batch 1 | batch 5 | batch 10 | batch 20 | batch 30 | batch 48 | batch 50 | batch 75 | batch 100 | batch 150 | batch 200 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| RTX 5060 Ti 16 GB | 0.15 | Rp357 | Rp85 | Rp51 | Rp34 | Rp29 | Rp24 | Rp24 | Rp22 | Rp21 | Rp20 | Rp19 |
| RTX 4060 Ti 8 GB | 0.1367 | Rp450 | Rp104 | Rp60 | Rp39 | Rp31 | Rp26 | Rp26 | Rp23 | Rp21 | Rp20 | Rp19 |
| RTX 3080 10 GB | 0.1267 | Rp621 | Rp134 | Rp73 | Rp42 | Rp32 | Rp24 | Rp24 | Rp20 | Rp18 | Rp16 | Rp15 |
| RTX 3070 Ti 8 GB | 0.1067 | Rp583 | Rp128 | Rp70 | Rp42 | Rp33 | Rp25 | Rp25 | Rp21 | Rp19 | Rp17 | Rp16 |
| RTX 5060 8 GB | 0.0843 | Rp741 | Rp158 | Rp85 | Rp49 | Rp36 | Rp27 | Rp27 | Rp22 | Rp19 | Rp17 | Rp16 |
| RTX 3080 Ti 12 GB | 0.1589 | Rp708 | Rp152 | Rp82 | Rp48 | Rp36 | Rp27 | Rp27 | Rp22 | Rp20 | Rp17 | Rp16 |

### blender-cycles

- Kebutuhan: CPU pengumpan yang kencang: 10 inti efektif ke atas, EPYC Zen3/Zen4 (Zen2 dan Xeon Gold 6342 lambat); VGA sedang cukup: di atas kelas RTX 2000 Ada (±12 TF) hampir tidak lebih cepat; VRAM 16 GB (6 proses Blender sekaligus); Driver NVIDIA 580 ke atas, CUDA 13; Disk 80 GB, unduhan ±3 GB per batch; Kerja per video ±32 menit: harga per jam paling menentukan, waktu pasang kecil jadi batch kecil pun hemat.
- VGA terbaik: RTX 5060 Ti 16 GB, $0.1382/jam, tarif unduhan $0.0010/GB, internet 204 Mb/s; kerja 31.71 menit per video, pasang 8 menit.
- Saran isi batch: 6 (produksi 3/hari, tunggu maks 2 hari). Harga satuan $0.0766 (Rp1.409) = pasang $0.0031 + kerja $0.0730 + unduhan $0.0005; porsi pasang+unduhan 5%. Batas bawah batch sangat besar Rp1.346.

| VGA | $/jam | batch 1 | batch 5 | batch 6 | batch 10 | batch 20 | batch 30 | batch 50 | batch 75 | batch 100 | batch 150 | batch 200 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| RTX 5060 Ti 16 GB | 0.1382 | Rp1.737 | Rp1.423 | Rp1.409 | Rp1.383 | Rp1.364 | Rp1.357 | Rp1.352 | Rp1.349 | Rp1.348 | Rp1.347 | Rp1.346 |
| RTX 4060 Ti 16 GB | 0.1422 | Rp2.182 | Rp1.819 | Rp1.804 | Rp1.774 | Rp1.751 | Rp1.744 | Rp1.738 | Rp1.735 | Rp1.733 | Rp1.732 | Rp1.731 |
| RTX 4070 Ti SUPER 16 GB | 0.203 | Rp2.534 | Rp2.086 | Rp2.067 | Rp2.030 | Rp2.002 | Rp1.993 | Rp1.985 | Rp1.981 | Rp1.980 | Rp1.978 | Rp1.977 |
| RTX 5070 Ti 16 GB | 0.2222 | Rp2.745 | Rp2.278 | Rp2.258 | Rp2.219 | Rp2.190 | Rp2.180 | Rp2.172 | Rp2.169 | Rp2.167 | Rp2.165 | Rp2.164 |
| RTX A4000 16 GB | 0.2262 | Rp2.861 | Rp2.332 | Rp2.310 | Rp2.266 | Rp2.233 | Rp2.222 | Rp2.213 | Rp2.209 | Rp2.206 | Rp2.204 | Rp2.203 |
| RTX 4000 Ada 20 GB | 0.2319 | Rp2.771 | Rp2.358 | Rp2.341 | Rp2.307 | Rp2.281 | Rp2.272 | Rp2.265 | Rp2.262 | Rp2.260 | Rp2.259 | Rp2.258 |

### webgl-chrome

- Kebutuhan: VGA GeForce kelas RTX 3060-3070 cukup: di atas RTX 3070 (22 TF) tidak lebih cepat; VRAM 8 GB; CPU 8 inti ke atas berclock tinggi (Chrome headless); Disk 20 GB, unduhan ±2 GB per batch; Kerja per video ±1,6 menit per menit film: waktu pasang setara 2-3 video, jadi batch 20-30 jauh lebih hemat dari 10.
- VGA terbaik: RTX 4060 Ti 8 GB, $0.1256/jam, tarif unduhan $0.0000/GB, internet 350 Mb/s; kerja 1.48 menit per video, pasang 4.8 menit.
- Saran isi batch: 9 (produksi 3/hari, tunggu maks 3 hari). Harga satuan $0.0042 (Rp77) = pasang $0.0011 + kerja $0.0031 + unduhan $0.0000; porsi pasang+unduhan 27%. Batas bawah batch sangat besar Rp58.

| VGA | $/jam | batch 1 | batch 5 | batch 9 | batch 10 | batch 20 | batch 30 | batch 50 | batch 75 | batch 100 | batch 150 | batch 200 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| RTX 4060 Ti 8 GB | 0.1256 | Rp240 | Rp93 | Rp77 | Rp75 | Rp66 | Rp63 | Rp61 | Rp59 | Rp59 | Rp58 | Rp58 |
| RTX 3070 8 GB | 0.117 | Rp347 | Rp115 | Rp90 | Rp86 | Rp72 | Rp67 | Rp63 | Rp61 | Rp60 | Rp59 | Rp59 |
| RTX 4070 Ti 12 GB | 0.1389 | Rp341 | Rp118 | Rp94 | Rp91 | Rp77 | Rp72 | Rp68 | Rp67 | Rp66 | Rp65 | Rp64 |
| RTX 3080 10 GB | 0.1539 | Rp313 | Rp118 | Rp97 | Rp94 | Rp82 | Rp78 | Rp75 | Rp73 | Rp72 | Rp71 | Rp71 |
| RTX 4070 12 GB | 0.1522 | Rp365 | Rp128 | Rp102 | Rp98 | Rp84 | Rp79 | Rp75 | Rp73 | Rp72 | Rp71 | Rp70 |
| RTX 3060 Ti 8 GB | 0.1129 | Rp370 | Rp130 | Rp103 | Rp99 | Rp84 | Rp79 | Rp75 | Rp73 | Rp72 | Rp71 | Rp71 |

