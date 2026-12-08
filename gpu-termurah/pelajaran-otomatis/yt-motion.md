# Pelajaran otomatis: YT-Motion

Berkas ini ditulis otomatis oleh aplikasi YT-Motion (`server/gpuskill.mjs`) dari catatan tiap mesin GPU yang dihapus. Jangan diedit tangan: perubahan akan tertimpa saat aplikasi memperbarui. Pelajaran tulisan agen masuk ke `../pelajaran.md`; agen atau aplikasi lain menulis berkasnya sendiri di folder ini.

Diperbarui: 2026-12-08 08:51 UTC. Catatan: 0 mesin, biaya $0.0000 (Rp0), terbuang $0.0000 (Rp0, 0%).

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
- VGA terbaik: RTX 5060 Ti 8 GB, $0.1233/jam, tarif unduhan $0.0000/GB, internet 763 Mb/s; kerja 0.38 menit per suara, pasang 7.4 menit.
- Saran isi batch: 48 (produksi 19/hari, tunggu maks 2.5 hari). Harga satuan $0.0011 (Rp21) = pasang $0.0003 + kerja $0.0008 + unduhan $0.0000; porsi pasang+unduhan 28%. Batas bawah batch sangat besar Rp16.

| VGA | $/jam | batch 1 | batch 5 | batch 10 | batch 20 | batch 30 | batch 48 | batch 50 | batch 75 | batch 100 | batch 150 | batch 200 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| RTX 5060 Ti 8 GB | 0.1233 | Rp296 | Rp71 | Rp43 | Rp29 | Rp24 | Rp21 | Rp20 | Rp19 | Rp18 | Rp17 | Rp16 |
| RTX 3060 Ti 8 GB | 0.0967 | Rp265 | Rp67 | Rp42 | Rp29 | Rp25 | Rp22 | Rp22 | Rp20 | Rp19 | Rp18 | Rp18 |
| RTX 4060 Ti 16 GB | 0.1433 | Rp336 | Rp82 | Rp50 | Rp34 | Rp29 | Rp25 | Rp25 | Rp23 | Rp22 | Rp21 | Rp20 |
| RTX 3080 Ti 12 GB | 0.1589 | Rp721 | Rp155 | Rp84 | Rp49 | Rp37 | Rp29 | Rp28 | Rp23 | Rp21 | Rp19 | Rp17 |
| RTX 3080 10 GB | 0.1697 | Rp662 | Rp146 | Rp81 | Rp49 | Rp38 | Rp30 | Rp30 | Rp25 | Rp23 | Rp21 | Rp20 |
| RTX 3060 12 GB | 0.1356 | Rp328 | Rp90 | Rp60 | Rp45 | Rp40 | Rp36 | Rp36 | Rp34 | Rp33 | Rp32 | Rp31 |

### blender-cycles

- Kebutuhan: CPU pengumpan yang kencang: 10 inti efektif ke atas, EPYC Zen3/Zen4 (Zen2 dan Xeon Gold 6342 lambat); VGA sedang cukup: di atas kelas RTX 2000 Ada (±12 TF) hampir tidak lebih cepat; VRAM 16 GB (6 proses Blender sekaligus); Driver NVIDIA 580 ke atas, CUDA 13; Disk 80 GB, unduhan ±3 GB per batch; Kerja per video ±32 menit: harga per jam paling menentukan, waktu pasang kecil jadi batch kecil pun hemat.
- VGA terbaik: RTX 5060 Ti 16 GB, $0.1496/jam, tarif unduhan $0.0026/GB, internet 945 Mb/s; kerja 31.71 menit per video, pasang 6.4 menit.
- Saran isi batch: 6 (produksi 3/hari, tunggu maks 2 hari). Harga satuan $0.0842 (Rp1.549) = pasang $0.0027 + kerja $0.0791 + unduhan $0.0013; porsi pasang+unduhan 5%. Batas bawah batch sangat besar Rp1.479.

| VGA | $/jam | batch 1 | batch 5 | batch 6 | batch 10 | batch 20 | batch 30 | batch 50 | batch 75 | batch 100 | batch 150 | batch 200 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| RTX 5060 Ti 16 GB | 0.1496 | Rp1.915 | Rp1.564 | Rp1.549 | Rp1.520 | Rp1.498 | Rp1.491 | Rp1.485 | Rp1.482 | Rp1.481 | Rp1.479 | Rp1.479 |
| RTX 4060 Ti 16 GB | 0.1556 | Rp2.056 | Rp1.640 | Rp1.622 | Rp1.588 | Rp1.562 | Rp1.553 | Rp1.546 | Rp1.542 | Rp1.541 | Rp1.539 | Rp1.538 |
| RTX A4000 16 GB | 0.1363 | Rp3.819 | Rp1.877 | Rp1.796 | Rp1.634 | Rp1.513 | Rp1.472 | Rp1.440 | Rp1.424 | Rp1.416 | Rp1.407 | Rp1.403 |
| RTX 5070 Ti 16 GB | 0.2222 | Rp2.779 | Rp2.309 | Rp2.289 | Rp2.250 | Rp2.221 | Rp2.211 | Rp2.203 | Rp2.199 | Rp2.197 | Rp2.195 | Rp2.194 |
| RTX 4080 16 GB | 0.2244 | Rp2.806 | Rp2.332 | Rp2.312 | Rp2.272 | Rp2.243 | Rp2.233 | Rp2.225 | Rp2.221 | Rp2.219 | Rp2.217 | Rp2.216 |
| RTX 3090 24 GB | 0.243 | Rp3.320 | Rp2.586 | Rp2.556 | Rp2.494 | Rp2.448 | Rp2.433 | Rp2.421 | Rp2.415 | Rp2.412 | Rp2.409 | Rp2.407 |

### webgl-chrome

- Kebutuhan: VGA GeForce kelas RTX 3060-3070 cukup: di atas RTX 3070 (22 TF) tidak lebih cepat; VRAM 8 GB; CPU 8 inti ke atas berclock tinggi (Chrome headless); Disk 20 GB, unduhan ±2 GB per batch; Kerja per video ±1,6 menit per menit film: waktu pasang setara 2-3 video, jadi batch 20-30 jauh lebih hemat dari 10.
- VGA terbaik: RTX 3060 Ti 8 GB, $0.0856/jam, tarif unduhan $0.0001/GB, internet 743 Mb/s; kerja 2 menit per video, pasang 4.4 menit.
- Saran isi batch: 9 (produksi 3/hari, tunggu maks 3 hari). Harga satuan $0.0041 (Rp76) = pasang $0.0007 + kerja $0.0029 + unduhan $0.0000; porsi pasang+unduhan 17%. Batas bawah batch sangat besar Rp64.

| VGA | $/jam | batch 1 | batch 5 | batch 9 | batch 10 | batch 20 | batch 30 | batch 50 | batch 75 | batch 100 | batch 150 | batch 200 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| RTX 3060 Ti 8 GB | 0.0856 | Rp181 | Rp87 | Rp76 | Rp75 | Rp69 | Rp67 | Rp66 | Rp65 | Rp64 | Rp64 | Rp64 |
| RTX 4060 8 GB | 0.0722 | Rp251 | Rp97 | Rp80 | Rp78 | Rp68 | Rp65 | Rp63 | Rp61 | Rp61 | Rp60 | Rp60 |
| RTX 3070 8 GB | 0.0885 | Rp273 | Rp100 | Rp81 | Rp78 | Rp68 | Rp64 | Rp61 | Rp60 | Rp59 | Rp58 | Rp58 |
| RTX 4060 Ti 8 GB | 0.1037 | Rp298 | Rp109 | Rp88 | Rp86 | Rp74 | Rp70 | Rp67 | Rp65 | Rp64 | Rp64 | Rp63 |
| RTX 3080 10 GB | 0.1122 | Rp364 | Rp127 | Rp101 | Rp98 | Rp83 | Rp78 | Rp74 | Rp72 | Rp71 | Rp70 | Rp70 |
| RTX 3060 12 GB | 0.0985 | Rp220 | Rp115 | Rp104 | Rp102 | Rp96 | Rp94 | Rp92 | Rp91 | Rp91 | Rp90 | Rp90 |

