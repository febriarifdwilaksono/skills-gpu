# Pelajaran otomatis: YT-Motion

Berkas ini ditulis otomatis oleh aplikasi YT-Motion (`server/gpuskill.mjs`) dari catatan tiap mesin GPU yang dihapus. Jangan diedit tangan: perubahan akan tertimpa saat aplikasi memperbarui. Pelajaran tulisan agen masuk ke `../pelajaran.md`; agen atau aplikasi lain menulis berkasnya sendiri di folder ini.

Diperbarui: 2026-12-06 04:34 UTC. Catatan: 0 mesin, biaya $0.0000 (Rp0), terbuang $0.0000 (Rp0, 0%).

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
| RTX 4070 Ti SUPER 16 GB | 0.1833 | Rp417 | Rp93 | Rp52 | Rp32 | Rp25 | Rp20 | Rp20 | Rp17 | Rp15 | Rp14 | Rp13 |
| RTX 3080 Ti 12 GB | 0.1748 | Rp415 | Rp94 | Rp54 | Rp34 | Rp27 | Rp22 | Rp22 | Rp20 | Rp18 | Rp17 | Rp16 |
| RTX 5070 12 GB | 0.17 | Rp422 | Rp97 | Rp56 | Rp36 | Rp29 | Rp24 | Rp23 | Rp21 | Rp19 | Rp18 | Rp17 |
| RTX 4060 Ti 16 GB | 0.1367 | Rp448 | Rp103 | Rp60 | Rp39 | Rp31 | Rp26 | Rp26 | Rp23 | Rp21 | Rp20 | Rp19 |

### blender-cycles

- Kebutuhan: CPU pengumpan yang kencang: 10 inti efektif ke atas, EPYC Zen3/Zen4 (Zen2 dan Xeon Gold 6342 lambat); VGA sedang cukup: di atas kelas RTX 2000 Ada (±12 TF) hampir tidak lebih cepat; VRAM 16 GB (6 proses Blender sekaligus); Driver NVIDIA 580 ke atas, CUDA 13; Disk 80 GB, unduhan ±3 GB per batch; Kerja per video ±32 menit: harga per jam paling menentukan, waktu pasang kecil jadi batch kecil pun hemat.
- VGA terbaik: RTX A4000 16 GB, $0.1363/jam, tarif unduhan $0.0391/GB, internet 909 Mb/s; kerja 31.71 menit per video, pasang 6.4 menit.
- Saran isi batch: 6 (produksi 3/hari, tunggu maks 2 hari). Harga satuan $0.0940 (Rp1.730) = pasang $0.0024 + kerja $0.0720 + unduhan $0.0196; porsi pasang+unduhan 23%. Batas bawah batch sangat besar Rp1.337.

| VGA | $/jam | batch 1 | batch 5 | batch 6 | batch 10 | batch 20 | batch 30 | batch 50 | batch 75 | batch 100 | batch 150 | batch 200 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| RTX A4000 16 GB | 0.1363 | Rp3.753 | Rp1.811 | Rp1.730 | Rp1.568 | Rp1.447 | Rp1.406 | Rp1.374 | Rp1.358 | Rp1.350 | Rp1.342 | Rp1.337 |
| RTX 5060 Ti 16 GB | 0.1689 | Rp2.104 | Rp1.735 | Rp1.719 | Rp1.689 | Rp1.666 | Rp1.658 | Rp1.652 | Rp1.649 | Rp1.647 | Rp1.646 | Rp1.645 |
| RTX 4060 Ti 16 GB | 0.1422 | Rp2.182 | Rp1.819 | Rp1.804 | Rp1.774 | Rp1.751 | Rp1.744 | Rp1.738 | Rp1.735 | Rp1.733 | Rp1.732 | Rp1.731 |
| RTX 4070 Ti SUPER 16 GB | 0.203 | Rp2.518 | Rp2.083 | Rp2.065 | Rp2.028 | Rp2.001 | Rp1.992 | Rp1.985 | Rp1.981 | Rp1.979 | Rp1.978 | Rp1.977 |
| RTX 5070 Ti 16 GB | 0.2116 | Rp2.577 | Rp2.162 | Rp2.144 | Rp2.110 | Rp2.084 | Rp2.075 | Rp2.068 | Rp2.065 | Rp2.063 | Rp2.061 | Rp2.060 |
| RTX A4500 20 GB | 0.2296 | Rp2.887 | Rp2.364 | Rp2.342 | Rp2.298 | Rp2.265 | Rp2.255 | Rp2.246 | Rp2.241 | Rp2.239 | Rp2.237 | Rp2.236 |

### webgl-chrome

- Kebutuhan: VGA GeForce kelas RTX 3060-3070 cukup: di atas RTX 3070 (22 TF) tidak lebih cepat; VRAM 8 GB; CPU 8 inti ke atas berclock tinggi (Chrome headless); Disk 20 GB, unduhan ±2 GB per batch; Kerja per video ±1,6 menit per menit film: waktu pasang setara 2-3 video, jadi batch 20-30 jauh lebih hemat dari 10.
- VGA terbaik: RTX 3060 12 GB, $0.0722/jam, tarif unduhan $0.0026/GB, internet 934 Mb/s; kerja 2.56 menit per video, pasang 4.3 menit.
- Saran isi batch: 9 (produksi 3/hari, tunggu maks 3 hari). Harga satuan $0.0042 (Rp78) = pasang $0.0006 + kerja $0.0031 + unduhan $0.0006; porsi pasang+unduhan 27%. Batas bawah batch sangat besar Rp58.

| VGA | $/jam | batch 1 | batch 5 | batch 9 | batch 10 | batch 20 | batch 30 | batch 50 | batch 75 | batch 100 | batch 150 | batch 200 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| RTX 3060 12 GB | 0.0722 | Rp247 | Rp95 | Rp78 | Rp76 | Rp66 | Rp63 | Rp60 | Rp59 | Rp59 | Rp58 | Rp58 |
| RTX 4060 8 GB | 0.0844 | Rp268 | Rp98 | Rp79 | Rp77 | Rp66 | Rp63 | Rp60 | Rp59 | Rp58 | Rp57 | Rp57 |
| RTX 3070 8 GB | 0.0856 | Rp395 | Rp113 | Rp81 | Rp77 | Rp60 | Rp54 | Rp49 | Rp47 | Rp45 | Rp44 | Rp44 |
| RTX 3080 Ti 12 GB | 0.1637 | Rp299 | Rp119 | Rp99 | Rp97 | Rp85 | Rp82 | Rp79 | Rp77 | Rp76 | Rp76 | Rp75 |
| RTX 4070 Ti SUPER 16 GB | 0.1522 | Rp374 | Rp130 | Rp103 | Rp99 | Rp84 | Rp79 | Rp75 | Rp73 | Rp72 | Rp71 | Rp70 |
| RTX 3060 Ti 8 GB | 0.0874 | Rp664 | Rp176 | Rp121 | Rp115 | Rp84 | Rp74 | Rp66 | Rp62 | Rp60 | Rp58 | Rp57 |

