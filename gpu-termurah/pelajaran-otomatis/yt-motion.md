# Pelajaran otomatis: YT-Motion

Berkas ini ditulis otomatis oleh aplikasi YT-Motion (`server/gpuskill.mjs`) dari catatan tiap mesin GPU yang dihapus. Jangan diedit tangan: perubahan akan tertimpa saat aplikasi memperbarui. Pelajaran tulisan agen masuk ke `../pelajaran.md`; agen atau aplikasi lain menulis berkasnya sendiri di folder ini.

Diperbarui: 2026-12-10 15:53 UTC. Catatan: 20 mesin, biaya $0.5194 (Rp9.557), terbuang $0.2878 (Rp5.296, 55%).

## Larangan (otomatis)

GPU yang gagal 2 kali atau lebih di jalur dan penyedia yang sama tanpa pernah menghasilkan video. Jangan disewa untuk jalur itu sampai ada bukti baru (uji kecil yang lolos).

| Jalur | Penyedia | GPU | Gagal | Terbuang | Alasan | Terakhir |
|---|---|---|---|---|---|---|
| suara-tts | vastai | RTX 3080 Ti (Vast.ai) VAST | 2 | $0.0825 (Rp1.518) | tidak memberi SSH dalam N menit | 2026-12-09 |
| suara-tts | vastai | RTX 3080 (Vast.ai) VAST | 2 | $0.0695 (Rp1.279) | tidak memberi SSH dalam N menit | 2026-12-09 |
| blender-cycles | vastai | RTX A4000 (Vast.ai) | 6 | $0.0501 (Rp922) | pasang Blender gagal/lama; tidak memberi SSH / driver tua; host terlalu lambat; host sudah diketahui lambat; CPU tidak masuk database | 2026-12-10 |
| blender-cycles | vastai | RTX 5060 Ti (Vast.ai) | 4 | $0.0379 (Rp697) | host terlalu lambat; pasang Blender gagal/lama; host sudah diketahui lambat | 2026-12-10 |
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
| blender-cycles | vastai | 13 | 0 | $0.1000 | - |

## Riset HPP terakhir (katalog Vast.ai, host terverifikasi)

Dihitung 2026-12-10. Harga satuan = per video jadi (suara: per klip) pada isi batch saran; batch = produksi per hari x lama tunggu maksimal.

### suara-tts

Tidak ada VGA yang lolos saat dihitung.

### blender-cycles

- Kebutuhan: CPU host paling menentukan: Zen3/Zen4 (Ryzen 5000+, EPYC 7xx3/9xx4), Intel gen 12-14 atau Core Ultra, 10 vCPU ke atas. Zen2 dan Xeon E5/Gold lama ±45% lebih lambat; VGA 16 GB termurah cukup (RTX 4060 Ti / 5060 Ti): GPU lebih kencang tidak mempercepat karena CPU yang membatasi; VRAM 16 GB (6 proses Blender sekaligus); Driver NVIDIA 580 ke atas, CUDA 13; Disk 28-48 GB (disk ditagih di atas tawaran), unduhan ±3 GB per batch; Kerja per video ±14 menit (1.950 bingkai, 137 bingkai/menit): harga per jam dan CPU paling menentukan, waktu pasang kecil.
- VGA terbaik: RTX 5070 12 GB, $0.1481/jam, tarif unduhan $0.0052/GB, internet 2899 Mb/s; kerja 12.33 menit per video, pasang 6.3 menit.
- Saran isi batch: 6 (produksi 3/hari, tunggu maks 2 hari). Harga satuan $0.0372 (Rp685) = pasang $0.0026 + kerja $0.0304 + unduhan $0.0026; porsi pasang+unduhan 14%. Batas bawah batch sangat besar Rp592.

| VGA | $/jam | batch 1 | batch 5 | batch 6 | batch 10 | batch 20 | batch 30 | batch 50 | batch 75 | batch 100 | batch 150 | batch 200 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| RTX 5070 12 GB | 0.1481 | Rp1.162 | Rp704 | Rp685 | Rp647 | Rp618 | Rp609 | Rp601 | Rp597 | Rp595 | Rp593 | Rp592 |
| RTX A4000 16 GB | 0.1156 | Rp1.011 | Rp713 | Rp701 | Rp676 | Rp657 | Rp651 | Rp646 | Rp644 | Rp643 | Rp641 | Rp641 |
| RTX 4070 Ti SUPER 16 GB | 0.1108 | Rp2.849 | Rp933 | Rp853 | Rp693 | Rp573 | Rp533 | Rp501 | Rp485 | Rp477 | Rp469 | Rp465 |
| RTX 3090 24 GB | 0.1997 | Rp1.565 | Rp902 | Rp875 | Rp819 | Rp778 | Rp764 | Rp753 | Rp748 | Rp745 | Rp742 | Rp741 |
| RTX 5080 16 GB | 0.2314 | Rp1.704 | Rp1.023 | Rp994 | Rp937 | Rp895 | Rp881 | Rp869 | Rp864 | Rp861 | Rp858 | Rp857 |
| RTX 5070 Ti 16 GB | 0.3363 | Rp2.088 | Rp1.402 | Rp1.373 | Rp1.316 | Rp1.273 | Rp1.259 | Rp1.248 | Rp1.242 | Rp1.239 | Rp1.236 | Rp1.235 |

### webgl-chrome

- Kebutuhan: VGA GeForce kelas RTX 3060-3070 cukup: di atas RTX 3070 (22 TF) tidak lebih cepat; VRAM 8 GB; CPU 8 inti ke atas berclock tinggi (Chrome headless); Mesin wajib memberi akses grafis GPU ke Chrome (NVIDIA_DRIVER_CAPABILITIES graphics); tanpa itu WebGL jatuh ke CPU; Disk 20 GB, unduhan ±2 GB per batch; Kerja per video ±1,6 menit per menit film: waktu pasang setara 2-3 video, jadi batch 20-30 jauh lebih hemat dari 10.
- VGA terbaik: V100 32 GB, $0.1376/jam, tarif unduhan $0.0013/GB, internet 4920 Mb/s; kerja 0.39 menit per video, pasang 4.1 menit.
- Saran isi batch: 9 (produksi 3/hari, tunggu maks 3 hari). Harga satuan $0.0038 (Rp70) = pasang $0.0010 + kerja $0.0013 + unduhan $0.0003; porsi pasang+unduhan 35%. Batas bawah batch sangat besar Rp46.

| VGA | $/jam | batch 1 | batch 5 | batch 9 | batch 10 | batch 20 | batch 30 | batch 50 | batch 75 | batch 100 | batch 150 | batch 200 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| V100 32 GB | 0.1376 | Rp266 | Rp89 | Rp70 | Rp67 | Rp56 | Rp53 | Rp50 | Rp48 | Rp47 | Rp47 | Rp46 |
| RTX 3090 24 GB | 0.1529 | Rp381 | Rp118 | Rp89 | Rp85 | Rp68 | Rp63 | Rp59 | Rp56 | Rp55 | Rp54 | Rp54 |
| RTX 4060 Ti 16 GB | 0.1123 | Rp638 | Rp165 | Rp112 | Rp106 | Rp76 | Rp66 | Rp59 | Rp55 | Rp53 | Rp51 | Rp50 |
| RTX 4090 24 GB | 0.2176 | Rp486 | Rp150 | Rp112 | Rp108 | Rp87 | Rp80 | Rp74 | Rp71 | Rp70 | Rp68 | Rp68 |
| RTX 3060 12 GB | 0.1923 | Rp769 | Rp207 | Rp144 | Rp137 | Rp101 | Rp90 | Rp80 | Rp76 | Rp73 | Rp71 | Rp70 |
| RTX 4080 SUPER 32 GB | 0.2567 | Rp817 | Rp237 | Rp173 | Rp164 | Rp128 | Rp116 | Rp107 | Rp102 | Rp99 | Rp97 | Rp96 |

