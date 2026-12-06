# Pelajaran otomatis: YT-Motion

Berkas ini ditulis otomatis oleh aplikasi YT-Motion (`server/gpuskill.mjs`) dari catatan tiap mesin GPU yang dihapus. Jangan diedit tangan: perubahan akan tertimpa saat aplikasi memperbarui. Pelajaran tulisan agen masuk ke `../pelajaran.md`; agen atau aplikasi lain menulis berkasnya sendiri di folder ini.

Diperbarui: 2026-12-06 03:38 UTC. Catatan: 0 mesin, biaya $0.0000 (Rp0), terbuang $0.0000 (Rp0, 0%).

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

Dihitung 2026-12-06. Harga satuan = per video jadi (suara: per klip) pada isi batch saran; batch = produksi per hari x lama tunggu maksimal.

### suara-tts

- Kebutuhan: VGA saja: VoxCPM2 bekerja di GPU, CPU cukup 6 inti; VRAM 16 GB (model ±5 GB + cache kalimat; 16 GB = 16 kalimat bersamaan, sudah cukup); GPU Ampere ke atas (flash-attn butuh compute 8.0+): RTX 30xx/40xx/50xx, A-series; Disk 60 GB (torch ±8 GB + model ±5 GB); Internet cepat dan tarif unduhan rendah: ±14 GB diunduh tiap batch; Kerja per klip hanya ±0,2-0,4 menit: biaya pasang paling menentukan, jadi isi batch sebesar mungkin.
- VGA terbaik: RTX 3060 12 GB, $0.0778/jam, tarif unduhan $0.0000/GB, internet 853 Mb/s; kerja 0.71 menit per suara, pasang 7.2 menit.
- Saran isi batch: 48 (produksi 19/hari, tunggu maks 2.5 hari). Harga satuan $0.0011 (Rp20) = pasang $0.0002 + kerja $0.0009 + unduhan $0.0000; porsi pasang+unduhan 18%. Batas bawah batch sangat besar Rp18.

| VGA | $/jam | batch 1 | batch 5 | batch 10 | batch 20 | batch 30 | batch 48 | batch 50 | batch 75 | batch 100 | batch 150 | batch 200 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| RTX 3060 12 GB | 0.0778 | Rp188 | Rp51 | Rp34 | Rp25 | Rp23 | Rp20 | Rp20 | Rp19 | Rp19 | Rp18 | Rp18 |
| RTX 5060 Ti 16 GB | 0.1233 | Rp292 | Rp70 | Rp42 | Rp28 | Rp24 | Rp20 | Rp20 | Rp18 | Rp17 | Rp16 | Rp16 |
| RTX 4070 12 GB | 0.1278 | Rp762 | Rp162 | Rp87 | Rp50 | Rp37 | Rp28 | Rp27 | Rp22 | Rp20 | Rp17 | Rp16 |
| RTX 4070 Ti SUPER 16 GB | 0.1844 | Rp841 | Rp177 | Rp95 | Rp53 | Rp39 | Rp29 | Rp28 | Rp23 | Rp20 | Rp17 | Rp16 |
| RTX 5070 Ti 16 GB | 0.2033 | Rp811 | Rp172 | Rp93 | Rp53 | Rp39 | Rp29 | Rp29 | Rp23 | Rp21 | Rp18 | Rp17 |
| RTX 3080 10 GB | 0.1622 | Rp776 | Rp167 | Rp91 | Rp53 | Rp40 | Rp31 | Rp30 | Rp25 | Rp23 | Rp20 | Rp19 |

### blender-cycles

- Kebutuhan: CPU pengumpan yang kencang: 10 inti efektif ke atas, EPYC Zen3/Zen4 (Zen2 dan Xeon Gold 6342 lambat); VGA sedang cukup: di atas kelas RTX 2000 Ada (±12 TF) hampir tidak lebih cepat; VRAM 16 GB (6 proses Blender sekaligus); Driver NVIDIA 580 ke atas, CUDA 13; Disk 80 GB, unduhan ±3 GB per batch; Kerja per video ±32 menit: harga per jam paling menentukan, waktu pasang kecil jadi batch kecil pun hemat.
- VGA terbaik: RTX 5060 Ti 16 GB, $0.1423/jam, tarif unduhan $0.0286/GB, internet 901 Mb/s; kerja 39.64 menit per video, pasang 6.4 menit.
- Saran isi batch: 6 (produksi 3/hari, tunggu maks 2 hari). Harga satuan $0.1109 (Rp2.040) = pasang $0.0025 + kerja $0.0940 + unduhan $0.0143; porsi pasang+unduhan 15%. Batas bawah batch sangat besar Rp1.739.

| VGA | $/jam | batch 1 | batch 5 | batch 6 | batch 10 | batch 20 | batch 30 | batch 50 | batch 75 | batch 100 | batch 150 | batch 200 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| RTX 5060 Ti 16 GB | 0.1423 | Rp3.590 | Rp2.102 | Rp2.040 | Rp1.916 | Rp1.823 | Rp1.792 | Rp1.767 | Rp1.754 | Rp1.748 | Rp1.742 | Rp1.739 |
| RTX 4060 Ti 16 GB | 0.1822 | Rp3.208 | Rp2.059 | Rp2.011 | Rp1.915 | Rp1.844 | Rp1.820 | Rp1.800 | Rp1.791 | Rp1.786 | Rp1.781 | Rp1.779 |
| RTX 4070 Ti SUPER 16 GB | 0.203 | Rp2.518 | Rp2.083 | Rp2.065 | Rp2.028 | Rp2.001 | Rp1.992 | Rp1.985 | Rp1.981 | Rp1.979 | Rp1.978 | Rp1.977 |
| RTX 4000 Ada 20 GB | 0.2222 | Rp2.729 | Rp2.274 | Rp2.255 | Rp2.218 | Rp2.189 | Rp2.180 | Rp2.172 | Rp2.168 | Rp2.166 | Rp2.165 | Rp2.164 |
| A10 22 GB | 0.2489 | Rp3.066 | Rp2.550 | Rp2.528 | Rp2.485 | Rp2.453 | Rp2.442 | Rp2.433 | Rp2.429 | Rp2.427 | Rp2.425 | Rp2.424 |
| RTX 4080 16 GB | 0.2516 | Rp3.304 | Rp2.618 | Rp2.589 | Rp2.532 | Rp2.490 | Rp2.475 | Rp2.464 | Rp2.458 | Rp2.455 | Rp2.452 | Rp2.451 |

### webgl-chrome

- Kebutuhan: VGA GeForce kelas RTX 3060-3070 cukup: di atas RTX 3070 (22 TF) tidak lebih cepat; VRAM 8 GB; CPU 8 inti ke atas berclock tinggi (Chrome headless); Disk 20 GB, unduhan ±2 GB per batch; Kerja per video ±1,6 menit per menit film: waktu pasang setara 2-3 video, jadi batch 20-30 jauh lebih hemat dari 10.
- VGA terbaik: RTX 4060 8 GB, $0.0844/jam, tarif unduhan $0.0026/GB, internet 522 Mb/s; kerja 2.15 menit per video, pasang 4.5 menit.
- Saran isi batch: 9 (produksi 3/hari, tunggu maks 3 hari). Harga satuan $0.0043 (Rp79) = pasang $0.0007 + kerja $0.0030 + unduhan $0.0006; porsi pasang+unduhan 30%. Batas bawah batch sangat besar Rp57.

| VGA | $/jam | batch 1 | batch 5 | batch 9 | batch 10 | batch 20 | batch 30 | batch 50 | batch 75 | batch 100 | batch 150 | batch 200 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| RTX 4060 8 GB | 0.0844 | Rp268 | Rp98 | Rp79 | Rp77 | Rp66 | Rp63 | Rp60 | Rp59 | Rp58 | Rp57 | Rp57 |
| RTX 3060 12 GB | 0.0837 | Rp224 | Rp97 | Rp83 | Rp82 | Rp74 | Rp71 | Rp69 | Rp68 | Rp67 | Rp67 | Rp66 |
| RTX 3070 8 GB | 0.1256 | Rp383 | Rp126 | Rp97 | Rp94 | Rp78 | Rp72 | Rp68 | Rp66 | Rp65 | Rp64 | Rp63 |
| RTX 3080 Ti 12 GB | 0.1681 | Rp407 | Rp142 | Rp113 | Rp109 | Rp93 | Rp87 | Rp83 | Rp81 | Rp79 | Rp78 | Rp78 |
| RTX 4070 Ti SUPER 16 GB | 0.1807 | Rp415 | Rp148 | Rp119 | Rp115 | Rp98 | Rp93 | Rp89 | Rp86 | Rp85 | Rp84 | Rp84 |
| RTX 4070 SUPER 12 GB | 0.1174 | Rp776 | Rp198 | Rp134 | Rp125 | Rp89 | Rp77 | Rp68 | Rp63 | Rp60 | Rp58 | Rp57 |

