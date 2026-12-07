# Pelajaran otomatis: YT-Motion

Berkas ini ditulis otomatis oleh aplikasi YT-Motion (`server/gpuskill.mjs`) dari catatan tiap mesin GPU yang dihapus. Jangan diedit tangan: perubahan akan tertimpa saat aplikasi memperbarui. Pelajaran tulisan agen masuk ke `../pelajaran.md`; agen atau aplikasi lain menulis berkasnya sendiri di folder ini.

Diperbarui: 2026-12-07 15:42 UTC. Catatan: 0 mesin, biaya $0.0000 (Rp0), terbuang $0.0000 (Rp0, 0%).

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
- VGA terbaik: RTX 3060 12 GB, $0.0778/jam, tarif unduhan $0.0000/GB, internet 895 Mb/s; kerja 0.71 menit per suara, pasang 7.1 menit.
- Saran isi batch: 48 (produksi 19/hari, tunggu maks 2.5 hari). Harga satuan $0.0011 (Rp20) = pasang $0.0002 + kerja $0.0009 + unduhan $0.0000; porsi pasang+unduhan 17%. Batas bawah batch sangat besar Rp18.

| VGA | $/jam | batch 1 | batch 5 | batch 10 | batch 20 | batch 30 | batch 48 | batch 50 | batch 75 | batch 100 | batch 150 | batch 200 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| RTX 3060 12 GB | 0.0778 | Rp186 | Rp51 | Rp34 | Rp25 | Rp23 | Rp20 | Rp20 | Rp19 | Rp19 | Rp18 | Rp18 |
| RTX 5060 Ti 16 GB | 0.1233 | Rp296 | Rp71 | Rp43 | Rp28 | Rp24 | Rp20 | Rp20 | Rp18 | Rp17 | Rp16 | Rp16 |
| RTX 3080 Ti 12 GB | 0.1753 | Rp422 | Rp96 | Rp55 | Rp35 | Rp28 | Rp23 | Rp22 | Rp20 | Rp18 | Rp17 | Rp16 |
| RTX 4060 Ti 8 GB | 0.1367 | Rp448 | Rp103 | Rp60 | Rp39 | Rp31 | Rp26 | Rp26 | Rp23 | Rp21 | Rp20 | Rp19 |
| RTX 3070 Ti 8 GB | 0.1067 | Rp583 | Rp128 | Rp70 | Rp42 | Rp33 | Rp25 | Rp25 | Rp21 | Rp19 | Rp17 | Rp16 |
| RTX 5070 12 GB | 0.1531 | Rp622 | Rp135 | Rp75 | Rp44 | Rp34 | Rp26 | Rp26 | Rp22 | Rp20 | Rp18 | Rp17 |

### blender-cycles

- Kebutuhan: CPU pengumpan yang kencang: 10 inti efektif ke atas, EPYC Zen3/Zen4 (Zen2 dan Xeon Gold 6342 lambat); VGA sedang cukup: di atas kelas RTX 2000 Ada (±12 TF) hampir tidak lebih cepat; VRAM 16 GB (6 proses Blender sekaligus); Driver NVIDIA 580 ke atas, CUDA 13; Disk 80 GB, unduhan ±3 GB per batch; Kerja per video ±32 menit: harga per jam paling menentukan, waktu pasang kecil jadi batch kecil pun hemat.
- VGA terbaik: RTX 5060 Ti 16 GB, $0.1382/jam, tarif unduhan $0.0010/GB, internet 204 Mb/s; kerja 31.71 menit per video, pasang 8 menit.
- Saran isi batch: 6 (produksi 3/hari, tunggu maks 2 hari). Harga satuan $0.0766 (Rp1.409) = pasang $0.0031 + kerja $0.0730 + unduhan $0.0005; porsi pasang+unduhan 5%. Batas bawah batch sangat besar Rp1.346.

| VGA | $/jam | batch 1 | batch 5 | batch 6 | batch 10 | batch 20 | batch 30 | batch 50 | batch 75 | batch 100 | batch 150 | batch 200 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| RTX 5060 Ti 16 GB | 0.1382 | Rp1.737 | Rp1.423 | Rp1.409 | Rp1.383 | Rp1.364 | Rp1.357 | Rp1.352 | Rp1.349 | Rp1.348 | Rp1.347 | Rp1.346 |
| RTX A4000 16 GB | 0.1363 | Rp3.753 | Rp1.811 | Rp1.730 | Rp1.568 | Rp1.447 | Rp1.406 | Rp1.374 | Rp1.358 | Rp1.350 | Rp1.342 | Rp1.337 |
| RTX 4060 Ti 16 GB | 0.1422 | Rp2.183 | Rp1.819 | Rp1.804 | Rp1.774 | Rp1.751 | Rp1.744 | Rp1.738 | Rp1.735 | Rp1.733 | Rp1.732 | Rp1.731 |
| RTX 5070 Ti 16 GB | 0.2116 | Rp2.576 | Rp2.161 | Rp2.144 | Rp2.110 | Rp2.084 | Rp2.075 | Rp2.068 | Rp2.065 | Rp2.063 | Rp2.061 | Rp2.060 |
| RTX 4080 16 GB | 0.2311 | Rp2.854 | Rp2.369 | Rp2.348 | Rp2.308 | Rp2.278 | Rp2.268 | Rp2.260 | Rp2.255 | Rp2.253 | Rp2.251 | Rp2.250 |
| RTX 3090 24 GB | 0.2382 | Rp2.789 | Rp2.411 | Rp2.395 | Rp2.364 | Rp2.340 | Rp2.332 | Rp2.326 | Rp2.323 | Rp2.321 | Rp2.320 | Rp2.319 |

### webgl-chrome

- Kebutuhan: VGA GeForce kelas RTX 3060-3070 cukup: di atas RTX 3070 (22 TF) tidak lebih cepat; VRAM 8 GB; CPU 8 inti ke atas berclock tinggi (Chrome headless); Disk 20 GB, unduhan ±2 GB per batch; Kerja per video ±1,6 menit per menit film: waktu pasang setara 2-3 video, jadi batch 20-30 jauh lebih hemat dari 10.
- VGA terbaik: RTX 3070 8 GB, $0.0885/jam, tarif unduhan $0.0026/GB, internet 618 Mb/s; kerja 1.6 menit per video, pasang 4.4 menit.
- Saran isi batch: 9 (produksi 3/hari, tunggu maks 3 hari). Harga satuan $0.0037 (Rp67) = pasang $0.0007 + kerja $0.0024 + unduhan $0.0006; porsi pasang+unduhan 35%. Batas bawah batch sangat besar Rp45.

| VGA | $/jam | batch 1 | batch 5 | batch 9 | batch 10 | batch 20 | batch 30 | batch 50 | batch 75 | batch 100 | batch 150 | batch 200 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| RTX 3070 8 GB | 0.0885 | Rp259 | Rp87 | Rp67 | Rp65 | Rp54 | Rp51 | Rp48 | Rp46 | Rp46 | Rp45 | Rp45 |
| RTX 4060 Ti 8 GB | 0.1256 | Rp240 | Rp93 | Rp77 | Rp75 | Rp66 | Rp63 | Rp61 | Rp59 | Rp59 | Rp58 | Rp58 |
| RTX 4070 SUPER 12 GB | 0.0997 | Rp413 | Rp119 | Rp86 | Rp82 | Rp63 | Rp57 | Rp52 | Rp50 | Rp49 | Rp48 | Rp47 |
| RTX 3080 Ti 12 GB | 0.1642 | Rp294 | Rp118 | Rp99 | Rp96 | Rp85 | Rp82 | Rp79 | Rp77 | Rp77 | Rp76 | Rp75 |
| RTX 3060 12 GB | 0.0846 | Rp420 | Rp137 | Rp106 | Rp102 | Rp84 | Rp78 | Rp73 | Rp71 | Rp70 | Rp69 | Rp68 |
| RTX 3060 Ti 8 GB | 0.0887 | Rp666 | Rp177 | Rp123 | Rp116 | Rp85 | Rp75 | Rp67 | Rp63 | Rp61 | Rp59 | Rp58 |

