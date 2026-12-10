# Pelajaran otomatis: YT-Motion

Berkas ini ditulis otomatis oleh aplikasi YT-Motion (`server/gpuskill.mjs`) dari catatan tiap mesin GPU yang dihapus. Jangan diedit tangan: perubahan akan tertimpa saat aplikasi memperbarui. Pelajaran tulisan agen masuk ke `../pelajaran.md`; agen atau aplikasi lain menulis berkasnya sendiri di folder ini.

Diperbarui: 2026-12-10 15:29 UTC. Catatan: 19 mesin, biaya $0.5180 (Rp9.531), terbuang $0.2864 (Rp5.270, 55%).

## Larangan (otomatis)

GPU yang gagal 2 kali atau lebih di jalur dan penyedia yang sama tanpa pernah menghasilkan video. Jangan disewa untuk jalur itu sampai ada bukti baru (uji kecil yang lolos).

| Jalur | Penyedia | GPU | Gagal | Terbuang | Alasan | Terakhir |
|---|---|---|---|---|---|---|
| suara-tts | vastai | RTX 3080 Ti (Vast.ai) VAST | 2 | $0.0825 (Rp1.518) | tidak memberi SSH dalam N menit | 2026-12-09 |
| suara-tts | vastai | RTX 3080 (Vast.ai) VAST | 2 | $0.0695 (Rp1.279) | tidak memberi SSH dalam N menit | 2026-12-09 |
| blender-cycles | vastai | RTX A4000 (Vast.ai) | 6 | $0.0501 (Rp922) | pasang Blender gagal/lama; tidak memberi SSH / driver tua; host terlalu lambat; host sudah diketahui lambat; CPU tidak masuk database | 2026-12-10 |
| blender-cycles | vastai | RTX 5060 Ti (Vast.ai) | 4 | $0.0379 (Rp697) | host terlalu lambat; pasang Blender gagal/lama; host sudah diketahui lambat | 2026-12-10 |
| blender-cycles | vastai | RTX 4060 Ti (Vast.ai) | 2 | $0.0106 (Rp195) | host terlalu lambat; host sudah diketahui lambat | 2026-12-10 |

## Kesalahan (biaya terbuang)

Urut dari biaya terbuang terbesar. Pencegahan = saran otomatis; aturan rinci ada di `../pelajaran.md`.

| Jalur | Penyedia | Kejadian | Berapa kali | Terbuang | GPU | Pertama | Terakhir | Pencegahan |
|---|---|---|---|---|---|---|---|---|
| suara-tts | vastai | tidak memberi SSH dalam N menit | 6 | $0.1878 (Rp3.456) | RTX 3060 (Vast.ai) VAST, RTX 3080 (Vast.ai) VAST, RTX 3080 Ti (Vast.ai) VAST | 2026-12-09 | 2026-12-09 | Host lambat memberi SSH: dibayar tanpa hasil. Utamakan host andal (keandalan tinggi) dan internet cepat; mesin yang gagal SSH tidak dipilih lagi di batch itu. |
| blender-cycles | vastai | pasang Blender gagal/lama | 2 | $0.0560 (Rp1.030) | RTX A4000 (Vast.ai), RTX 5060 Ti (Vast.ai) | 2026-12-10 | 2026-12-10 | Pasang gagal/lama: periksa internet host dan versi CUDA/driver sebelum memasang; host berinternet pelan menaikkan biaya pasang. |
| blender-cycles | vastai | host terlalu lambat | 3 | $0.0340 (Rp626) | RTX 5060 Ti (Vast.ai), RTX A4000 (Vast.ai), RTX 4060 Ti (Vast.ai) | 2026-12-10 | 2026-12-10 | Host terlalu lambat: tambahkan CPU/GPU-nya ke data riset jalur supaya dilewati sejak pencarian. |
| blender-cycles | vastai | host sudah diketahui lambat | 5 | $0.0052 (Rp96) | RTX 5060 Ti (Vast.ai), RTX A4000 (Vast.ai), RTX 4060 Ti (Vast.ai) | 2026-12-10 | 2026-12-10 | Host terlalu lambat: tambahkan CPU/GPU-nya ke data riset jalur supaya dilewati sejak pencarian. |
| blender-cycles | vastai | tidak memberi SSH / driver tua | 1 | $0.0020 (Rp37) | RTX A4000 (Vast.ai) | 2026-12-10 | 2026-12-10 | Host lambat memberi SSH: dibayar tanpa hasil. Utamakan host andal (keandalan tinggi) dan internet cepat; mesin yang gagal SSH tidak dipilih lagi di batch itu. |
| blender-cycles | vastai | CPU tidak masuk database | 1 | $0.0014 (Rp26) | RTX A4000 (Vast.ai) | 2026-12-10 | 2026-12-10 | Host CPU lemah ditolak setelah dibayar: perketat filter CPU/inti di pencarian supaya tidak sempat disewa. |

## Biaya per video nyata

Dari mesin yang benar-benar dipakai (termasuk yang terbuang). Pakai untuk mengganti angka perkiraan.

| Jalur | Penyedia | Mesin | Video jadi | Biaya | Per video |
|---|---|---|---|---|---|
| suara-tts | vastai | 7 | 440 | $0.4194 | $0.0010 (Rp18) |
| blender-cycles | vastai | 12 | 0 | $0.0986 | - |

## Riset HPP terakhir (katalog Vast.ai, host terverifikasi)

Dihitung 2026-12-09. Harga satuan = per video jadi (suara: per klip) pada isi batch saran; batch = produksi per hari x lama tunggu maksimal.

### suara-tts

Tidak ada VGA yang lolos saat dihitung.

### blender-cycles

- Kebutuhan: CPU host paling menentukan: Zen3/Zen4 (Ryzen 5000+, EPYC 7xx3/9xx4), Intel gen 12-14 atau Core Ultra, 10 vCPU ke atas. Zen2 dan Xeon E5/Gold lama ±45% lebih lambat; VGA 16 GB termurah cukup (RTX 4060 Ti / 5060 Ti): GPU lebih kencang tidak mempercepat karena CPU yang membatasi; VRAM 16 GB (6 proses Blender sekaligus); Driver NVIDIA 580 ke atas, CUDA 13; Disk 28-48 GB (disk ditagih di atas tawaran), unduhan ±3 GB per batch; Kerja per video ±14 menit (1.950 bingkai, 137 bingkai/menit): harga per jam dan CPU paling menentukan, waktu pasang kecil.
- VGA terbaik: RTX 4000 Ada 20 GB, $0.0847/jam, tarif unduhan $0.0010/GB, internet 845 Mb/s; kerja 12.78 menit per video, pasang 6.9 menit.
- Saran isi batch: 6 (produksi 3/hari, tunggu maks 2 hari). Harga satuan $0.0210 (Rp386) = pasang $0.0016 + kerja $0.0180 + unduhan $0.0005; porsi pasang+unduhan 10%. Batas bawah batch sangat besar Rp348.

| VGA | $/jam | batch 1 | batch 5 | batch 6 | batch 10 | batch 20 | batch 30 | batch 50 | batch 75 | batch 100 | batch 150 | batch 200 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| RTX 4000 Ada 20 GB | 0.0847 | Rp582 | Rp394 | Rp386 | Rp370 | Rp358 | Rp354 | Rp351 | Rp350 | Rp349 | Rp348 | Rp348 |
| RTX 5070 Ti 16 GB | 0.1502 | Rp988 | Rp638 | Rp623 | Rp594 | Rp572 | Rp565 | Rp559 | Rp556 | Rp555 | Rp553 | Rp552 |
| RTX 4070 Ti SUPER 16 GB | 0.1238 | Rp2.925 | Rp986 | Rp905 | Rp743 | Rp622 | Rp582 | Rp549 | Rp533 | Rp525 | Rp517 | Rp513 |
| RTX 5080 16 GB | 0.1889 | Rp1.236 | Rp801 | Rp783 | Rp747 | Rp720 | Rp711 | Rp703 | Rp700 | Rp698 | Rp696 | Rp695 |
| RTX A4500 20 GB | 0.2088 | Rp1.538 | Rp1.010 | Rp988 | Rp944 | Rp912 | Rp900 | Rp892 | Rp887 | Rp885 | Rp883 | Rp882 |
| RTX 4090 24 GB | 0.2904 | Rp2.284 | Rp1.316 | Rp1.275 | Rp1.195 | Rp1.134 | Rp1.114 | Rp1.098 | Rp1.090 | Rp1.086 | Rp1.082 | Rp1.080 |

### webgl-chrome

- Kebutuhan: VGA GeForce kelas RTX 3060-3070 cukup: di atas RTX 3070 (22 TF) tidak lebih cepat; VRAM 8 GB; CPU 8 inti ke atas berclock tinggi (Chrome headless); Mesin wajib memberi akses grafis GPU ke Chrome (NVIDIA_DRIVER_CAPABILITIES graphics); tanpa itu WebGL jatuh ke CPU; Disk 20 GB, unduhan ±2 GB per batch; Kerja per video ±1,6 menit per menit film: waktu pasang setara 2-3 video, jadi batch 20-30 jauh lebih hemat dari 10.
- VGA terbaik: RTX 3070 8 GB, $0.0874/jam, tarif unduhan $0.0078/GB, internet 882 Mb/s; kerja 0.43 menit per video, pasang 4.6 menit.
- Saran isi batch: 9 (produksi 3/hari, tunggu maks 3 hari). Harga satuan $0.0042 (Rp78) = pasang $0.0007 + kerja $0.0006 + unduhan $0.0017; porsi pasang+unduhan 59%. Batas bawah batch sangat besar Rp34.

| VGA | $/jam | batch 1 | batch 5 | batch 9 | batch 10 | batch 20 | batch 30 | batch 50 | batch 75 | batch 100 | batch 150 | batch 200 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| RTX 3070 8 GB | 0.0874 | Rp443 | Rp114 | Rp78 | Rp73 | Rp53 | Rp46 | Rp40 | Rp38 | Rp36 | Rp35 | Rp34 |
| V100 32 GB | 0.1376 | Rp267 | Rp90 | Rp70 | Rp67 | Rp56 | Rp53 | Rp50 | Rp48 | Rp47 | Rp47 | Rp46 |
| RTX 4090 24 GB | 0.1646 | Rp395 | Rp119 | Rp89 | Rp85 | Rp68 | Rp62 | Rp57 | Rp55 | Rp54 | Rp53 | Rp52 |
| RTX 3060 12 GB | 0.0989 | Rp612 | Rp156 | Rp106 | Rp99 | Rp71 | Rp61 | Rp54 | Rp50 | Rp48 | Rp46 | Rp45 |
| RTX 3090 24 GB | 0.1656 | Rp384 | Rp121 | Rp92 | Rp89 | Rp72 | Rp67 | Rp62 | Rp60 | Rp59 | Rp58 | Rp57 |
| RTX 4070 12 GB | 0.1578 | Rp489 | Rp139 | Rp100 | Rp95 | Rp73 | Rp66 | Rp60 | Rp57 | Rp56 | Rp54 | Rp53 |

