# Pelajaran otomatis: YT-Motion

Berkas ini ditulis otomatis oleh aplikasi YT-Motion (`server/gpuskill.mjs`) dari catatan tiap mesin GPU yang dihapus. Jangan diedit tangan: perubahan akan tertimpa saat aplikasi memperbarui. Pelajaran tulisan agen masuk ke `../pelajaran.md`; agen atau aplikasi lain menulis berkasnya sendiri di folder ini.

Diperbarui: 2026-12-07 04:32 UTC. Catatan: 0 mesin, biaya $0.0000 (Rp0), terbuang $0.0000 (Rp0, 0%).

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
- VGA terbaik: RTX 3060 12 GB, $0.0778/jam, tarif unduhan $0.0000/GB, internet 876 Mb/s; kerja 0.71 menit per suara, pasang 7.1 menit.
- Saran isi batch: 48 (produksi 19/hari, tunggu maks 2.5 hari). Harga satuan $0.0011 (Rp20) = pasang $0.0002 + kerja $0.0009 + unduhan $0.0000; porsi pasang+unduhan 17%. Batas bawah batch sangat besar Rp18.

| VGA | $/jam | batch 1 | batch 5 | batch 10 | batch 20 | batch 30 | batch 48 | batch 50 | batch 75 | batch 100 | batch 150 | batch 200 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| RTX 3060 12 GB | 0.0778 | Rp187 | Rp51 | Rp34 | Rp25 | Rp23 | Rp20 | Rp20 | Rp19 | Rp19 | Rp18 | Rp18 |
| RTX 5060 Ti 16 GB | 0.1233 | Rp291 | Rp70 | Rp42 | Rp28 | Rp24 | Rp20 | Rp20 | Rp18 | Rp17 | Rp16 | Rp16 |
| RTX 4060 Ti 16 GB | 0.1433 | Rp332 | Rp81 | Rp49 | Rp34 | Rp28 | Rp24 | Rp24 | Rp22 | Rp21 | Rp20 | Rp20 |
| RTX 3080 Ti 12 GB | 0.1522 | Rp695 | Rp149 | Rp81 | Rp47 | Rp35 | Rp26 | Rp26 | Rp21 | Rp19 | Rp17 | Rp16 |
| RTX 3080 10 GB | 0.1622 | Rp780 | Rp168 | Rp92 | Rp53 | Rp40 | Rp31 | Rp30 | Rp25 | Rp23 | Rp20 | Rp19 |
| RTX 5070 12 GB | 0.1611 | Rp832 | Rp178 | Rp96 | Rp55 | Rp42 | Rp31 | Rp31 | Rp25 | Rp23 | Rp20 | Rp18 |

### blender-cycles

- Kebutuhan: CPU pengumpan yang kencang: 10 inti efektif ke atas, EPYC Zen3/Zen4 (Zen2 dan Xeon Gold 6342 lambat); VGA sedang cukup: di atas kelas RTX 2000 Ada (±12 TF) hampir tidak lebih cepat; VRAM 16 GB (6 proses Blender sekaligus); Driver NVIDIA 580 ke atas, CUDA 13; Disk 80 GB, unduhan ±3 GB per batch; Kerja per video ±32 menit: harga per jam paling menentukan, waktu pasang kecil jadi batch kecil pun hemat.
- VGA terbaik: RTX A4000 16 GB, $0.1222/jam, tarif unduhan $0.0026/GB, internet 541 Mb/s; kerja 31.71 menit per video, pasang 6.7 menit.
- Saran isi batch: 6 (produksi 3/hari, tunggu maks 2 hari). Harga satuan $0.0682 (Rp1.254) = pasang $0.0023 + kerja $0.0646 + unduhan $0.0013; porsi pasang+unduhan 5%. Batas bawah batch sangat besar Rp1.190.

| VGA | $/jam | batch 1 | batch 5 | batch 6 | batch 10 | batch 20 | batch 30 | batch 50 | batch 75 | batch 100 | batch 150 | batch 200 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| RTX A4000 16 GB | 0.1222 | Rp1.584 | Rp1.268 | Rp1.254 | Rp1.228 | Rp1.208 | Rp1.202 | Rp1.196 | Rp1.194 | Rp1.192 | Rp1.191 | Rp1.190 |
| RTX 4070 Ti SUPER 16 GB | 0.157 | Rp2.003 | Rp1.622 | Rp1.606 | Rp1.574 | Rp1.551 | Rp1.543 | Rp1.536 | Rp1.533 | Rp1.531 | Rp1.530 | Rp1.529 |
| RTX 4000 Ada 20 GB | 0.237 | Rp2.830 | Rp2.410 | Rp2.392 | Rp2.357 | Rp2.331 | Rp2.322 | Rp2.315 | Rp2.312 | Rp2.310 | Rp2.308 | Rp2.307 |
| A10 22 GB | 0.2489 | Rp3.063 | Rp2.549 | Rp2.527 | Rp2.485 | Rp2.453 | Rp2.442 | Rp2.433 | Rp2.429 | Rp2.427 | Rp2.425 | Rp2.424 |
| RTX A4500 20 GB | 0.263 | Rp3.274 | Rp2.701 | Rp2.677 | Rp2.629 | Rp2.593 | Rp2.581 | Rp2.572 | Rp2.567 | Rp2.565 | Rp2.562 | Rp2.561 |
| RTX 5060 Ti 16 GB | 0.2444 | Rp5.028 | Rp2.907 | Rp2.819 | Rp2.642 | Rp2.509 | Rp2.465 | Rp2.430 | Rp2.412 | Rp2.403 | Rp2.394 | Rp2.390 |

### webgl-chrome

- Kebutuhan: VGA GeForce kelas RTX 3060-3070 cukup: di atas RTX 3070 (22 TF) tidak lebih cepat; VRAM 8 GB; CPU 8 inti ke atas berclock tinggi (Chrome headless); Disk 20 GB, unduhan ±2 GB per batch; Kerja per video ±1,6 menit per menit film: waktu pasang setara 2-3 video, jadi batch 20-30 jauh lebih hemat dari 10.
- VGA terbaik: RTX 3070 8 GB, $0.0852/jam, tarif unduhan $0.0026/GB, internet 934 Mb/s; kerja 1.6 menit per video, pasang 4.3 menit.
- Saran isi batch: 9 (produksi 3/hari, tunggu maks 3 hari). Harga satuan $0.0035 (Rp65) = pasang $0.0007 + kerja $0.0023 + unduhan $0.0006; porsi pasang+unduhan 36%. Batas bawah batch sangat besar Rp43.

| VGA | $/jam | batch 1 | batch 5 | batch 9 | batch 10 | batch 20 | batch 30 | batch 50 | batch 75 | batch 100 | batch 150 | batch 200 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| RTX 3070 8 GB | 0.0852 | Rp250 | Rp83 | Rp65 | Rp63 | Rp52 | Rp49 | Rp46 | Rp45 | Rp44 | Rp43 | Rp43 |
| RTX 3060 Ti 8 GB | 0.0722 | Rp287 | Rp93 | Rp71 | Rp69 | Rp56 | Rp52 | Rp49 | Rp48 | Rp47 | Rp46 | Rp46 |
| RTX 4070 SUPER 12 GB | 0.0997 | Rp413 | Rp119 | Rp86 | Rp82 | Rp63 | Rp57 | Rp52 | Rp50 | Rp49 | Rp48 | Rp47 |
| RTX 3060 12 GB | 0.0727 | Rp392 | Rp124 | Rp94 | Rp91 | Rp74 | Rp68 | Rp64 | Rp61 | Rp60 | Rp59 | Rp59 |
| RTX 4070 Ti 12 GB | 0.1389 | Rp341 | Rp118 | Rp94 | Rp91 | Rp77 | Rp72 | Rp68 | Rp67 | Rp66 | Rp65 | Rp64 |
| RTX 3080 10 GB | 0.1474 | Rp320 | Rp117 | Rp95 | Rp92 | Rp79 | Rp75 | Rp72 | Rp70 | Rp69 | Rp68 | Rp68 |

