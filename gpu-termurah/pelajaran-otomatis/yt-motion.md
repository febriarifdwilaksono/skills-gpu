# Pelajaran otomatis: YT-Motion

Berkas ini ditulis otomatis oleh aplikasi YT-Motion (`server/gpuskill.mjs`) dari catatan tiap mesin GPU yang dihapus. Jangan diedit tangan: perubahan akan tertimpa saat aplikasi memperbarui. Pelajaran tulisan agen masuk ke `../pelajaran.md`; agen atau aplikasi lain menulis berkasnya sendiri di folder ini.

Diperbarui: 2026-12-12 07:51 UTC. Catatan: 21 mesin, biaya $0.7562 (Rp13.914), terbuang $0.2878 (Rp5.296, 38%).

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

Dihitung 2026-12-12. Harga satuan = per video jadi (suara: per klip) pada isi batch saran; batch = produksi per hari x lama tunggu maksimal.

### suara-tts

Tidak ada VGA yang lolos saat dihitung.

### blender-cycles

- Kebutuhan: CPU host paling menentukan: Zen3/Zen4 (Ryzen 5000+, EPYC 7xx3/9xx4), Intel gen 12-14 atau Core Ultra, 10 vCPU ke atas. Zen2 dan Xeon E5/Gold lama ±45% lebih lambat; VGA 16 GB termurah cukup (RTX 4060 Ti / 5060 Ti): GPU lebih kencang tidak mempercepat karena CPU yang membatasi; VRAM 16 GB (6 proses Blender sekaligus); Driver NVIDIA 580 ke atas, CUDA 13; Disk 28-48 GB (disk ditagih di atas tawaran), unduhan ±3 GB per batch; Kerja per video ±14 menit (1.950 bingkai, 137 bingkai/menit): harga per jam dan CPU paling menentukan, waktu pasang kecil.
- VGA terbaik: RTX 4080 16 GB, $0.1156/jam, tarif unduhan $0.0026/GB, internet 837 Mb/s; kerja 11.39 menit per video, pasang 7 menit.
- Saran isi batch: 6 (produksi 3/hari, tunggu maks 2 hari). Harga satuan $0.0266 (Rp490) = pasang $0.0022 + kerja $0.0219 + unduhan $0.0013; porsi pasang+unduhan 13%. Batas bawah batch sangat besar Rp427.

| VGA | $/jam | batch 1 | batch 5 | batch 6 | batch 10 | batch 20 | batch 30 | batch 50 | batch 75 | batch 100 | batch 150 | batch 200 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| RTX 4080 16 GB | 0.1156 | Rp815 | Rp503 | Rp490 | Rp464 | Rp445 | Rp438 | Rp433 | Rp430 | Rp429 | Rp428 | Rp427 |
| RTX 5070 Ti 16 GB | 0.1502 | Rp990 | Rp638 | Rp624 | Rp594 | Rp572 | Rp565 | Rp559 | Rp556 | Rp555 | Rp553 | Rp552 |
| RTX 5060 Ti 16 GB | 0.1378 | Rp1.144 | Rp683 | Rp664 | Rp626 | Rp597 | Rp587 | Rp580 | Rp576 | Rp574 | Rp572 | Rp571 |
| RTX 5070 12 GB | 0.1586 | Rp1.059 | Rp677 | Rp661 | Rp630 | Rp606 | Rp598 | Rp592 | Rp588 | Rp587 | Rp585 | Rp584 |
| RTX A4000 16 GB | 0.1245 | Rp1.075 | Rp749 | Rp735 | Rp708 | Rp688 | Rp681 | Rp676 | Rp673 | Rp671 | Rp670 | Rp669 |
| RTX 3090 24 GB | 0.1997 | Rp1.595 | Rp909 | Rp880 | Rp823 | Rp780 | Rp765 | Rp754 | Rp748 | Rp746 | Rp743 | Rp741 |

### webgl-chrome

- Kebutuhan: VGA GeForce kelas RTX 3060-3070 cukup: di atas RTX 3070 (22 TF) tidak lebih cepat; VRAM 8 GB; CPU 8 inti ke atas berclock tinggi (Chrome headless); Mesin wajib memberi akses grafis GPU ke Chrome (NVIDIA_DRIVER_CAPABILITIES graphics); tanpa itu WebGL jatuh ke CPU; Disk 20 GB, unduhan ±2 GB per batch; Kerja per video ±1,6 menit per menit film: waktu pasang setara 2-3 video, jadi batch 20-30 jauh lebih hemat dari 10.
- VGA terbaik: RTX 3060 12 GB, $0.0723/jam, tarif unduhan $0.0026/GB, internet 939 Mb/s; kerja 0.31 menit per video, pasang 4.6 menit.
- Saran isi batch: 9 (produksi 3/hari, tunggu maks 3 hari). Harga satuan $0.0025 (Rp45) = pasang $0.0006 + kerja $0.0005 + unduhan $0.0006; porsi pasang+unduhan 49%. Batas bawah batch sangat besar Rp24.

| VGA | $/jam | batch 1 | batch 5 | batch 9 | batch 10 | batch 20 | batch 30 | batch 50 | batch 75 | batch 100 | batch 150 | batch 200 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| RTX 3060 12 GB | 0.0723 | Rp220 | Rp63 | Rp45 | Rp43 | Rp33 | Rp30 | Rp27 | Rp26 | Rp25 | Rp25 | Rp24 |
| RTX 4060 Ti 16 GB | 0.0803 | Rp237 | Rp70 | Rp52 | Rp49 | Rp39 | Rp35 | Rp33 | Rp31 | Rp30 | Rp30 | Rp29 |
| TITAN RTX 24 GB | 0.1226 | Rp308 | Rp93 | Rp70 | Rp66 | Rp53 | Rp49 | Rp45 | Rp43 | Rp42 | Rp41 | Rp41 |
| V100 32 GB | 0.1256 | Rp314 | Rp97 | Rp73 | Rp70 | Rp56 | Rp52 | Rp48 | Rp47 | Rp46 | Rp45 | Rp44 |
| RTX 3090 24 GB | 0.1377 | Rp286 | Rp90 | Rp68 | Rp66 | Rp53 | Rp49 | Rp46 | Rp44 | Rp43 | Rp43 | Rp42 |
| RTX 4090 24 GB | 0.1643 | Rp390 | Rp118 | Rp88 | Rp84 | Rp67 | Rp61 | Rp57 | Rp55 | Rp54 | Rp52 | Rp52 |

