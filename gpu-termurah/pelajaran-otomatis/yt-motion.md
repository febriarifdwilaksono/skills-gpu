# Pelajaran otomatis: YT-Motion

Berkas ini ditulis otomatis oleh aplikasi YT-Motion (`server/gpuskill.mjs`) dari catatan tiap mesin GPU yang dihapus. Jangan diedit tangan: perubahan akan tertimpa saat aplikasi memperbarui. Pelajaran tulisan agen masuk ke `../pelajaran.md`; agen atau aplikasi lain menulis berkasnya sendiri di folder ini.

Diperbarui: 2026-12-09 05:18 UTC. Catatan: 6 mesin, biaya $0.1878 (Rp3.456), terbuang $0.1878 (Rp3.456, 100%).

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
- VGA terbaik: RTX 5060 Ti 8 GB, $0.1296/jam, tarif unduhan $0.0039/GB, internet 433 Mb/s; kerja 12.78 menit per video, pasang 7.8 menit.
- Saran isi batch: 6 (produksi 3/hari, tunggu maks 2 hari). Harga satuan $0.0335 (Rp617) = pasang $0.0028 + kerja $0.0276 + unduhan $0.0019; porsi pasang+unduhan 14%. Batas bawah batch sangat besar Rp531.

| VGA | $/jam | batch 1 | batch 5 | batch 6 | batch 10 | batch 20 | batch 30 | batch 50 | batch 75 | batch 100 | batch 150 | batch 200 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| RTX 5060 Ti 8 GB | 0.1296 | Rp1.056 | Rp634 | Rp617 | Rp581 | Rp555 | Rp546 | Rp539 | Rp536 | Rp534 | Rp532 | Rp531 |
| RTX 4060 Ti 16 GB | 0.1556 | Rp1.250 | Rp799 | Rp780 | Rp742 | Rp714 | Rp705 | Rp697 | Rp693 | Rp691 | Rp690 | Rp689 |
| RTX 4070 SUPER 12 GB | 0.197 | Rp3.337 | Rp1.276 | Rp1.190 | Rp1.019 | Rp890 | Rp847 | Rp813 | Rp796 | Rp787 | Rp778 | Rp774 |
| RTX 4000 Ada 20 GB | 0.2385 | Rp1.528 | Rp1.078 | Rp1.059 | Rp1.021 | Rp993 | Rp984 | Rp976 | Rp972 | Rp971 | Rp969 | Rp968 |
| RTX 5080 16 GB | 0.2889 | Rp1.696 | Rp1.176 | Rp1.154 | Rp1.111 | Rp1.078 | Rp1.068 | Rp1.059 | Rp1.055 | Rp1.052 | Rp1.050 | Rp1.049 |
| RTX A4500 20 GB | 0.329 | Rp2.285 | Rp1.553 | Rp1.523 | Rp1.462 | Rp1.416 | Rp1.401 | Rp1.388 | Rp1.382 | Rp1.379 | Rp1.376 | Rp1.375 |

### webgl-chrome

- Kebutuhan: VGA GeForce kelas RTX 3060-3070 cukup: di atas RTX 3070 (22 TF) tidak lebih cepat; VRAM 8 GB; CPU 8 inti ke atas berclock tinggi (Chrome headless); Mesin wajib memberi akses grafis GPU ke Chrome (NVIDIA_DRIVER_CAPABILITIES graphics); tanpa itu WebGL jatuh ke CPU; Disk 20 GB, unduhan ±2 GB per batch; Kerja per video ±1,6 menit per menit film: waktu pasang setara 2-3 video, jadi batch 20-30 jauh lebih hemat dari 10.
- VGA terbaik: RTX 4060 Ti 8 GB, $0.1256/jam, tarif unduhan $0.0000/GB, internet 356 Mb/s; kerja 0.89 menit per video, pasang 5.5 menit.
- Saran isi batch: 9 (produksi 3/hari, tunggu maks 3 hari). Harga satuan $0.0040 (Rp73) = pasang $0.0013 + kerja $0.0019 + unduhan $0.0000; porsi pasang+unduhan 32%. Batas bawah batch sangat besar Rp51.

| VGA | $/jam | batch 1 | batch 5 | batch 9 | batch 10 | batch 20 | batch 30 | batch 50 | batch 75 | batch 100 | batch 150 | batch 200 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| RTX 4060 Ti 8 GB | 0.1256 | Rp261 | Rp92 | Rp73 | Rp71 | Rp60 | Rp57 | Rp54 | Rp52 | Rp52 | Rp51 | Rp51 |
| RTX 3060 12 GB | 0.0826 | Rp266 | Rp94 | Rp75 | Rp73 | Rp62 | Rp59 | Rp56 | Rp54 | Rp54 | Rp53 | Rp52 |
| RTX 4060 8 GB | 0.0722 | Rp262 | Rp102 | Rp84 | Rp82 | Rp72 | Rp68 | Rp66 | Rp64 | Rp64 | Rp63 | Rp63 |
| RTX 3070 8 GB | 0.0885 | Rp287 | Rp105 | Rp85 | Rp82 | Rp71 | Rp67 | Rp64 | Rp62 | Rp61 | Rp61 | Rp60 |
| RTX 3080 10 GB | 0.1512 | Rp306 | Rp110 | Rp88 | Rp85 | Rp73 | Rp69 | Rp66 | Rp64 | Rp63 | Rp62 | Rp62 |
| RTX 3060 Ti 8 GB | 0.1246 | Rp390 | Rp130 | Rp101 | Rp97 | Rp81 | Rp75 | Rp71 | Rp69 | Rp68 | Rp67 | Rp66 |

