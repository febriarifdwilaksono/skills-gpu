# Pelajaran otomatis: YT-Motion

Berkas ini ditulis otomatis oleh aplikasi YT-Motion (`server/gpuskill.mjs`) dari catatan tiap mesin GPU yang dihapus. Jangan diedit tangan: perubahan akan tertimpa saat aplikasi memperbarui. Pelajaran tulisan agen masuk ke `../pelajaran.md`; agen atau aplikasi lain menulis berkasnya sendiri di folder ini.

Diperbarui: 2026-12-09 09:57 UTC. Catatan: 6 mesin, biaya $0.1878 (Rp3.456), terbuang $0.1878 (Rp3.456, 100%).

## Larangan (otomatis)

GPU yang gagal 2 kali atau lebih di jalur dan penyedia yang sama tanpa pernah menghasilkan video. Jangan disewa untuk jalur itu sampai ada bukti baru (uji kecil yang lolos).

| Jalur | Penyedia | GPU | Gagal | Terbuang | Alasan | Terakhir |
|---|---|---|---|---|---|---|
| suara-tts | vastai | RTX 3080 Ti (Vast.ai) VAST | 2 | $0.0825 (Rp1.518) | tidak memberi SSH dalam N menit | 2026-12-09 |
| suara-tts | vastai | RTX 3080 (Vast.ai) VAST | 2 | $0.0695 (Rp1.279) | tidak memberi SSH dalam N menit | 2026-12-09 |
| suara-tts | vastai | RTX 3060 (Vast.ai) VAST | 2 | $0.0358 (Rp659) | tidak memberi SSH dalam N menit | 2026-12-09 |

## Kesalahan (biaya terbuang)

Urut dari biaya terbuang terbesar. Pencegahan = saran otomatis; aturan rinci ada di `../pelajaran.md`.

| Jalur | Penyedia | Kejadian | Berapa kali | Terbuang | GPU | Pertama | Terakhir | Pencegahan |
|---|---|---|---|---|---|---|---|---|
| suara-tts | vastai | tidak memberi SSH dalam N menit | 6 | $0.1878 (Rp3.456) | RTX 3060 (Vast.ai) VAST, RTX 3080 (Vast.ai) VAST, RTX 3080 Ti (Vast.ai) VAST | 2026-12-09 | 2026-12-09 | Host lambat memberi SSH: dibayar tanpa hasil. Utamakan host andal (keandalan tinggi) dan internet cepat; mesin yang gagal SSH tidak dipilih lagi di batch itu. |

## Biaya per video nyata

Dari mesin yang benar-benar dipakai (termasuk yang terbuang). Pakai untuk mengganti angka perkiraan.

| Jalur | Penyedia | Mesin | Video jadi | Biaya | Per video |
|---|---|---|---|---|---|
| suara-tts | vastai | 6 | 0 | $0.1878 | - |

## Riset HPP terakhir (katalog Vast.ai, host terverifikasi)

Dihitung 2026-12-09. Harga satuan = per video jadi (suara: per klip) pada isi batch saran; batch = produksi per hari x lama tunggu maksimal.

### suara-tts

Tidak ada VGA yang lolos saat dihitung.

### blender-cycles

- Kebutuhan: CPU host paling menentukan: Zen3/Zen4 (Ryzen 5000+, EPYC 7xx3/9xx4), Intel gen 12-14 atau Core Ultra, 10 vCPU ke atas. Zen2 dan Xeon E5/Gold lama ±45% lebih lambat; VGA 16 GB termurah cukup (RTX 4060 Ti / 5060 Ti): GPU lebih kencang tidak mempercepat karena CPU yang membatasi; VRAM 16 GB (6 proses Blender sekaligus); Driver NVIDIA 580 ke atas, CUDA 13; Disk 80 GB, unduhan ±3 GB per batch; Kerja per video ±14 menit (1.950 bingkai, 137 bingkai/menit): harga per jam dan CPU paling menentukan, waktu pasang kecil.
- VGA terbaik: RTX 3060 12 GB, $0.0563/jam, tarif unduhan $0.0026/GB, internet 919 Mb/s; kerja 20.55 menit per video, pasang 6.9 menit.
- Saran isi batch: 6 (produksi 3/hari, tunggu maks 2 hari). Harga satuan $0.0223 (Rp411) = pasang $0.0011 + kerja $0.0193 + unduhan $0.0013; porsi pasang+unduhan 11%. Batas bawah batch sangat besar Rp368.

| VGA | $/jam | batch 1 | batch 5 | batch 6 | batch 10 | batch 20 | batch 30 | batch 50 | batch 75 | batch 100 | batch 150 | batch 200 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| RTX 3060 12 GB | 0.0563 | Rp629 | Rp419 | Rp411 | Rp393 | Rp380 | Rp376 | Rp372 | Rp370 | Rp370 | Rp369 | Rp368 |
| RTX 4000 Ada 20 GB | 0.1052 | Rp710 | Rp486 | Rp477 | Rp458 | Rp444 | Rp439 | Rp436 | Rp434 | Rp433 | Rp432 | Rp431 |
| RTX 4080 SUPER 16 GB | 0.1391 | Rp990 | Rp607 | Rp591 | Rp559 | Rp535 | Rp527 | Rp521 | Rp518 | Rp516 | Rp514 | Rp514 |
| RTX 5060 Ti 16 GB | 0.0767 | Rp2.693 | Rp828 | Rp750 | Rp595 | Rp478 | Rp440 | Rp408 | Rp393 | Rp385 | Rp377 | Rp374 |
| RTX 5070 12 GB | 0.1533 | Rp1.051 | Rp660 | Rp644 | Rp612 | Rp587 | Rp579 | Rp573 | Rp569 | Rp568 | Rp566 | Rp565 |
| RTX A4000 16 GB | 0.1227 | Rp1.065 | Rp739 | Rp726 | Rp698 | Rp678 | Rp671 | Rp666 | Rp663 | Rp662 | Rp661 | Rp660 |

### webgl-chrome

- Kebutuhan: VGA GeForce kelas RTX 3060-3070 cukup: di atas RTX 3070 (22 TF) tidak lebih cepat; VRAM 8 GB; CPU 8 inti ke atas berclock tinggi (Chrome headless); Mesin wajib memberi akses grafis GPU ke Chrome (NVIDIA_DRIVER_CAPABILITIES graphics); tanpa itu WebGL jatuh ke CPU; Disk 20 GB, unduhan ±2 GB per batch; Kerja per video ±1,6 menit per menit film: waktu pasang setara 2-3 video, jadi batch 20-30 jauh lebih hemat dari 10.
- VGA terbaik: RTX 3060 Ti 8 GB, $0.0856/jam, tarif unduhan $0.0001/GB, internet 633 Mb/s; kerja 1.2 menit per video, pasang 4.8 menit.
- Saran isi batch: 9 (produksi 3/hari, tunggu maks 3 hari). Harga satuan $0.0032 (Rp60) = pasang $0.0008 + kerja $0.0017 + unduhan $0.0000; porsi pasang+unduhan 24%. Batas bawah batch sangat besar Rp46.

| VGA | $/jam | batch 1 | batch 5 | batch 9 | batch 10 | batch 20 | batch 30 | batch 50 | batch 75 | batch 100 | batch 150 | batch 200 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| RTX 3060 Ti 8 GB | 0.0856 | Rp176 | Rp71 | Rp60 | Rp58 | Rp52 | Rp49 | Rp48 | Rp47 | Rp46 | Rp46 | Rp46 |
| RTX 3060 12 GB | 0.0759 | Rp255 | Rp91 | Rp73 | Rp70 | Rp60 | Rp57 | Rp54 | Rp53 | Rp52 | Rp51 | Rp51 |
| RTX 3080 Ti 12 GB | 0.1256 | Rp329 | Rp111 | Rp86 | Rp83 | Rp70 | Rp65 | Rp61 | Rp60 | Rp59 | Rp58 | Rp57 |
| RTX 4060 8 GB | 0.0722 | Rp264 | Rp104 | Rp86 | Rp84 | Rp74 | Rp71 | Rp68 | Rp67 | Rp66 | Rp66 | Rp65 |
| RTX 3070 8 GB | 0.0885 | Rp293 | Rp108 | Rp88 | Rp85 | Rp74 | Rp70 | Rp67 | Rp65 | Rp65 | Rp64 | Rp63 |
| RTX 3080 10 GB | 0.1474 | Rp331 | Rp118 | Rp94 | Rp91 | Rp78 | Rp73 | Rp70 | Rp68 | Rp67 | Rp66 | Rp66 |

