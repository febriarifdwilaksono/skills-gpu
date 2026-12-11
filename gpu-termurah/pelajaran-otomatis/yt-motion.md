# Pelajaran otomatis: YT-Motion

Berkas ini ditulis otomatis oleh aplikasi YT-Motion (`server/gpuskill.mjs`) dari catatan tiap mesin GPU yang dihapus. Jangan diedit tangan: perubahan akan tertimpa saat aplikasi memperbarui. Pelajaran tulisan agen masuk ke `../pelajaran.md`; agen atau aplikasi lain menulis berkasnya sendiri di folder ini.

Diperbarui: 2026-12-11 20:37 UTC. Catatan: 21 mesin, biaya $0.7562 (Rp13.914), terbuang $0.2878 (Rp5.296, 38%).

## Larangan (otomatis)

GPU yang gagal 2 kali atau lebih di jalur dan penyedia yang sama tanpa pernah menghasilkan video. Jangan disewa untuk jalur itu sampai ada bukti baru (uji kecil yang lolos).

| Jalur | Penyedia | GPU | Gagal | Terbuang | Alasan | Terakhir |
|---|---|---|---|---|---|---|
| suara-tts | vastai | RTX 3080 Ti (Vast.ai) VAST | 2 | $0.0825 (Rp1.518) | tidak memberi SSH dalam N menit | 2026-12-09 |
| suara-tts | vastai | RTX 3080 (Vast.ai) VAST | 2 | $0.0695 (Rp1.279) | tidak memberi SSH dalam N menit | 2026-12-09 |
| blender-cycles | vastai | RTX A4000 (Vast.ai) | 6 | $0.0501 (Rp922) | pasang Blender gagal/lama; tidak memberi SSH / driver tua; host terlalu lambat; host sudah diketahui lambat; CPU tidak masuk database | 2026-12-10 |
| blender-cycles | vastai | RTX 4060 Ti (Vast.ai) | 3 | $0.0120 (Rp221) | host terlalu lambat; host sudah diketahui lambat | 2026-12-10 |

## Kesalahan (biaya terbuang)

Urut dari biaya terbuang terbesar. Pencegahan = saran otomatis; aturan rinci ada di `../pelajaran.md`.

| Jalur | Penyedia | Kejadian | Berapa kali | Terbuang | GPU | Pertama | Terakhir | Pencegahan |
|---|---|---|---|---|---|---|---|---|
| suara-tts | vastai | tidak memberi SSH dalam N menit | 6 | $0.1878 (Rp3.456) | RTX 3060 (Vast.ai) VAST, RTX 3080 (Vast.ai) VAST, RTX 3080 Ti (Vast.ai) VAST | 2026-12-09 | 2026-12-09 | Host lambat memberi SSH: dibayar tanpa hasil. Utamakan host andal (keandalan tinggi) dan internet cepat; mesin yang gagal SSH tidak dipilih lagi di batch itu. |
| blender-cycles | vastai | pasang Blender gagal/lama | 2 | $0.0560 (Rp1.030) | RTX A4000 (Vast.ai), RTX 5060 Ti (Vast.ai) | 2026-12-10 | 2026-12-10 | Pasang gagal/lama: periksa internet host dan versi CUDA/driver sebelum memasang; host berinternet pelan menaikkan biaya pasang. |
| blender-cycles | vastai | host terlalu lambat | 3 | $0.0340 (Rp626) | RTX 5060 Ti (Vast.ai), RTX A4000 (Vast.ai), RTX 4060 Ti (Vast.ai) | 2026-12-10 | 2026-12-10 | Host terlalu lambat: tambahkan CPU/GPU-nya ke data riset jalur supaya dilewati sejak pencarian. |
| blender-cycles | vastai | host sudah diketahui lambat | 6 | $0.0066 (Rp121) | RTX 5060 Ti (Vast.ai), RTX A4000 (Vast.ai), RTX 4060 Ti (Vast.ai) | 2026-12-10 | 2026-12-10 | Host terlalu lambat: tambahkan CPU/GPU-nya ke data riset jalur supaya dilewati sejak pencarian. |
| blender-cycles | vastai | tidak memberi SSH / driver tua | 1 | $0.0020 (Rp37) | RTX A4000 (Vast.ai) | 2026-12-10 | 2026-12-10 | Host lambat memberi SSH: dibayar tanpa hasil. Utamakan host andal (keandalan tinggi) dan internet cepat; mesin yang gagal SSH tidak dipilih lagi di batch itu. |
| blender-cycles | vastai | CPU tidak masuk database | 1 | $0.0014 (Rp26) | RTX A4000 (Vast.ai) | 2026-12-10 | 2026-12-10 | Host CPU lemah ditolak setelah dibayar: perketat filter CPU/inti di pencarian supaya tidak sempat disewa. |

## Biaya per video nyata

Dari mesin yang benar-benar dipakai (termasuk yang terbuang). Pakai untuk mengganti angka perkiraan.

| Jalur | Penyedia | Mesin | Video jadi | Biaya | Per video |
|---|---|---|---|---|---|
| suara-tts | vastai | 7 | 440 | $0.4194 | $0.0010 (Rp18) |
| blender-cycles | vastai | 14 | 0 | $0.3368 | - |

## Riset HPP terakhir (katalog Vast.ai, host terverifikasi)

Dihitung 2026-12-11. Harga satuan = per video jadi (suara: per klip) pada isi batch saran; batch = produksi per hari x lama tunggu maksimal.

### suara-tts

Tidak ada VGA yang lolos saat dihitung.

### blender-cycles

- Kebutuhan: CPU host paling menentukan: Zen3/Zen4 (Ryzen 5000+, EPYC 7xx3/9xx4), Intel gen 12-14 atau Core Ultra, 10 vCPU ke atas. Zen2 dan Xeon E5/Gold lama ±45% lebih lambat; VGA 16 GB termurah cukup (RTX 4060 Ti / 5060 Ti): GPU lebih kencang tidak mempercepat karena CPU yang membatasi; VRAM 16 GB (6 proses Blender sekaligus); Driver NVIDIA 580 ke atas, CUDA 13; Disk 28-48 GB (disk ditagih di atas tawaran), unduhan ±3 GB per batch; Kerja per video ±14 menit (1.950 bingkai, 137 bingkai/menit): harga per jam dan CPU paling menentukan, waktu pasang kecil.
- VGA terbaik: RTX 4070 SUPER 12 GB, $0.0992/jam, tarif unduhan $0.0039/GB, internet 393 Mb/s; kerja 11.39 menit per video, pasang 8 menit.
- Saran isi batch: 6 (produksi 3/hari, tunggu maks 2 hari). Harga satuan $0.0241 (Rp444) = pasang $0.0022 + kerja $0.0188 + unduhan $0.0019; porsi pasang+unduhan 17%. Batas bawah batch sangat besar Rp370.

| VGA | $/jam | batch 1 | batch 5 | batch 6 | batch 10 | batch 20 | batch 30 | batch 50 | batch 75 | batch 100 | batch 150 | batch 200 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| RTX 4070 SUPER 12 GB | 0.0992 | Rp827 | Rp459 | Rp444 | Rp413 | Rp390 | Rp383 | Rp376 | Rp374 | Rp372 | Rp370 | Rp370 |
| RTX A4000 15 GB | 0.1032 | Rp992 | Rp656 | Rp642 | Rp614 | Rp593 | Rp586 | Rp581 | Rp578 | Rp576 | Rp575 | Rp574 |
| RTX 4060 Ti 16 GB | 0.1289 | Rp1.051 | Rp669 | Rp653 | Rp622 | Rp598 | Rp590 | Rp583 | Rp580 | Rp579 | Rp577 | Rp576 |
| RTX 5060 Ti 16 GB | 0.1659 | Rp1.135 | Rp770 | Rp755 | Rp724 | Rp702 | Rp694 | Rp688 | Rp685 | Rp683 | Rp682 | Rp681 |
| RTX 5070 Ti 16 GB | 0.1881 | Rp1.152 | Rp781 | Rp765 | Rp734 | Rp711 | Rp703 | Rp697 | Rp694 | Rp693 | Rp691 | Rp690 |
| RTX 3090 24 GB | 0.1863 | Rp1.415 | Rp832 | Rp808 | Rp759 | Rp723 | Rp710 | Rp701 | Rp696 | Rp693 | Rp691 | Rp690 |

### webgl-chrome

- Kebutuhan: VGA GeForce kelas RTX 3060-3070 cukup: di atas RTX 3070 (22 TF) tidak lebih cepat; VRAM 8 GB; CPU 8 inti ke atas berclock tinggi (Chrome headless); Mesin wajib memberi akses grafis GPU ke Chrome (NVIDIA_DRIVER_CAPABILITIES graphics); tanpa itu WebGL jatuh ke CPU; Disk 20 GB, unduhan ±2 GB per batch; Kerja per video ±1,6 menit per menit film: waktu pasang setara 2-3 video, jadi batch 20-30 jauh lebih hemat dari 10.
- VGA terbaik: RTX 3060 12 GB, $0.0723/jam, tarif unduhan $0.0026/GB, internet 939 Mb/s; kerja 0.31 menit per video, pasang 4.6 menit.
- Saran isi batch: 9 (produksi 3/hari, tunggu maks 3 hari). Harga satuan $0.0025 (Rp45) = pasang $0.0006 + kerja $0.0005 + unduhan $0.0006; porsi pasang+unduhan 49%. Batas bawah batch sangat besar Rp24.

| VGA | $/jam | batch 1 | batch 5 | batch 9 | batch 10 | batch 20 | batch 30 | batch 50 | batch 75 | batch 100 | batch 150 | batch 200 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| RTX 3060 12 GB | 0.0723 | Rp220 | Rp63 | Rp45 | Rp43 | Rp33 | Rp30 | Rp27 | Rp26 | Rp25 | Rp25 | Rp24 |
| RTX 4090 24 GB | 0.1643 | Rp390 | Rp118 | Rp88 | Rp84 | Rp67 | Rp61 | Rp57 | Rp55 | Rp54 | Rp52 | Rp52 |
| RTX 3060 Ti 8 GB | 0.1444 | Rp339 | Rp107 | Rp81 | Rp78 | Rp63 | Rp59 | Rp55 | Rp53 | Rp52 | Rp51 | Rp50 |
| RTX 3090 24 GB | 0.1656 | Rp383 | Rp121 | Rp92 | Rp89 | Rp72 | Rp67 | Rp62 | Rp60 | Rp59 | Rp58 | Rp57 |
| RTX 4060 Ti 16 GB | 0.1123 | Rp638 | Rp165 | Rp112 | Rp106 | Rp76 | Rp66 | Rp59 | Rp55 | Rp53 | Rp51 | Rp50 |
| RTX 3070 8 GB | 0.1656 | Rp499 | Rp147 | Rp108 | Rp103 | Rp81 | Rp73 | Rp68 | Rp65 | Rp63 | Rp62 | Rp61 |

