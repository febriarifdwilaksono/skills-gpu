# Pelajaran otomatis: YT-Motion

Berkas ini ditulis otomatis oleh aplikasi YT-Motion (`server/gpuskill.mjs`) dari catatan tiap mesin GPU yang dihapus. Jangan diedit tangan: perubahan akan tertimpa saat aplikasi memperbarui. Pelajaran tulisan agen masuk ke `../pelajaran.md`; agen atau aplikasi lain menulis berkasnya sendiri di folder ini.

Diperbarui: 2026-12-08 08:54 UTC. Catatan: 0 mesin, biaya $0.0000 (Rp0), terbuang $0.0000 (Rp0, 0%).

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
| RTX 4060 Ti 16 GB | 0.1433 | Rp336 | Rp82 | Rp50 | Rp34 | Rp29 | Rp25 | Rp25 | Rp23 | Rp22 | Rp21 | Rp20 |
| RTX 3080 Ti 12 GB | 0.1589 | Rp721 | Rp155 | Rp84 | Rp49 | Rp37 | Rp29 | Rp28 | Rp23 | Rp21 | Rp19 | Rp17 |
| RTX 3080 10 GB | 0.1697 | Rp662 | Rp146 | Rp81 | Rp49 | Rp38 | Rp30 | Rp30 | Rp25 | Rp23 | Rp21 | Rp20 |
| RTX 3060 12 GB | 0.1356 | Rp328 | Rp90 | Rp60 | Rp45 | Rp40 | Rp36 | Rp36 | Rp34 | Rp33 | Rp32 | Rp31 |
| RTX 3070 8 GB | 0.0922 | Rp911 | Rp193 | Rp103 | Rp59 | Rp44 | Rp32 | Rp32 | Rp26 | Rp23 | Rp20 | Rp18 |

### blender-cycles

- Kebutuhan: CPU pengumpan yang kencang: 10 inti efektif ke atas, EPYC Zen3/Zen4 (Zen2 dan Xeon Gold 6342 lambat); VGA sedang cukup: di atas kelas RTX 2000 Ada (±12 TF) hampir tidak lebih cepat; VRAM 16 GB (6 proses Blender sekaligus); Driver NVIDIA 580 ke atas, CUDA 13; Disk 80 GB, unduhan ±3 GB per batch; Kerja per video ±32 menit: harga per jam paling menentukan, waktu pasang kecil jadi batch kecil pun hemat.
- VGA terbaik: RTX A4000 16 GB, $0.1363/jam, tarif unduhan $0.0391/GB, internet 936 Mb/s; kerja 31.71 menit per video, pasang 6.4 menit.
- Saran isi batch: 6 (produksi 3/hari, tunggu maks 2 hari). Harga satuan $0.0976 (Rp1.796) = pasang $0.0024 + kerja $0.0720 + unduhan $0.0196; porsi pasang+unduhan 23%. Batas bawah batch sangat besar Rp1.403.

| VGA | $/jam | batch 1 | batch 5 | batch 6 | batch 10 | batch 20 | batch 30 | batch 50 | batch 75 | batch 100 | batch 150 | batch 200 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| RTX A4000 16 GB | 0.1363 | Rp3.818 | Rp1.877 | Rp1.796 | Rp1.634 | Rp1.513 | Rp1.472 | Rp1.440 | Rp1.424 | Rp1.416 | Rp1.407 | Rp1.403 |
| RTX 5060 Ti 16 GB | 0.1689 | Rp2.128 | Rp1.759 | Rp1.743 | Rp1.713 | Rp1.689 | Rp1.682 | Rp1.676 | Rp1.673 | Rp1.671 | Rp1.670 | Rp1.669 |
| RTX 4060 Ti 16 GB | 0.1737 | Rp3.143 | Rp2.017 | Rp1.970 | Rp1.876 | Rp1.805 | Rp1.782 | Rp1.763 | Rp1.754 | Rp1.749 | Rp1.744 | Rp1.742 |
| RTX 4080 SUPER 16 GB | 0.203 | Rp2.663 | Rp2.136 | Rp2.114 | Rp2.070 | Rp2.037 | Rp2.026 | Rp2.017 | Rp2.013 | Rp2.011 | Rp2.008 | Rp2.007 |
| RTX 5070 Ti 16 GB | 0.2015 | Rp2.892 | Rp2.175 | Rp2.145 | Rp2.085 | Rp2.040 | Rp2.025 | Rp2.014 | Rp2.008 | Rp2.004 | Rp2.002 | Rp2.000 |
| RTX 4000 Ada 20 GB | 0.2222 | Rp2.759 | Rp2.305 | Rp2.286 | Rp2.248 | Rp2.220 | Rp2.210 | Rp2.203 | Rp2.199 | Rp2.197 | Rp2.195 | Rp2.194 |

### webgl-chrome

- Kebutuhan: VGA GeForce kelas RTX 3060-3070 cukup: di atas RTX 3070 (22 TF) tidak lebih cepat; VRAM 8 GB; CPU 8 inti ke atas berclock tinggi (Chrome headless); Disk 20 GB, unduhan ±2 GB per batch; Kerja per video ±1,6 menit per menit film: waktu pasang setara 2-3 video, jadi batch 20-30 jauh lebih hemat dari 10.
- VGA terbaik: RTX 4060 8 GB, $0.0722/jam, tarif unduhan $0.0026/GB, internet 765 Mb/s; kerja 2.15 menit per video, pasang 4.3 menit.
- Saran isi batch: 9 (produksi 3/hari, tunggu maks 3 hari). Harga satuan $0.0044 (Rp80) = pasang $0.0006 + kerja $0.0026 + unduhan $0.0006; porsi pasang+unduhan 26%. Batas bawah batch sangat besar Rp60.

| VGA | $/jam | batch 1 | batch 5 | batch 9 | batch 10 | batch 20 | batch 30 | batch 50 | batch 75 | batch 100 | batch 150 | batch 200 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| RTX 4060 8 GB | 0.0722 | Rp251 | Rp97 | Rp80 | Rp78 | Rp68 | Rp65 | Rp63 | Rp61 | Rp61 | Rp60 | Rp60 |
| RTX 4060 Ti 8 GB | 0.1037 | Rp298 | Rp109 | Rp88 | Rp86 | Rp74 | Rp70 | Rp67 | Rp65 | Rp64 | Rp64 | Rp63 |
| RTX 3060 12 GB | 0.0856 | Rp290 | Rp122 | Rp103 | Rp101 | Rp91 | Rp87 | Rp84 | Rp83 | Rp82 | Rp82 | Rp81 |
| RTX 4070 Ti 12 GB | 0.1389 | Rp360 | Rp138 | Rp113 | Rp110 | Rp96 | Rp92 | Rp88 | Rp86 | Rp85 | Rp84 | Rp84 |
| RTX 3080 10 GB | 0.1474 | Rp339 | Rp137 | Rp114 | Rp112 | Rp99 | Rp95 | Rp91 | Rp90 | Rp89 | Rp88 | Rp88 |
| RTX 3070 Ti 8 GB | 0.1922 | Rp477 | Rp187 | Rp155 | Rp151 | Rp132 | Rp126 | Rp121 | Rp119 | Rp118 | Rp117 | Rp116 |

