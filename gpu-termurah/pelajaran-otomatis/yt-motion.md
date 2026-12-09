# Pelajaran otomatis: YT-Motion

Berkas ini ditulis otomatis oleh aplikasi YT-Motion (`server/gpuskill.mjs`) dari catatan tiap mesin GPU yang dihapus. Jangan diedit tangan: perubahan akan tertimpa saat aplikasi memperbarui. Pelajaran tulisan agen masuk ke `../pelajaran.md`; agen atau aplikasi lain menulis berkasnya sendiri di folder ini.

Diperbarui: 2026-12-09 15:42 UTC. Catatan: 7 mesin, biaya $0.4194 (Rp7.717), terbuang $0.1878 (Rp3.456, 45%).

## Larangan (otomatis)

GPU yang gagal 2 kali atau lebih di jalur dan penyedia yang sama tanpa pernah menghasilkan video. Jangan disewa untuk jalur itu sampai ada bukti baru (uji kecil yang lolos).

| Jalur | Penyedia | GPU | Gagal | Terbuang | Alasan | Terakhir |
|---|---|---|---|---|---|---|
| suara-tts | vastai | RTX 3080 Ti (Vast.ai) VAST | 2 | $0.0825 (Rp1.518) | tidak memberi SSH dalam N menit | 2026-12-09 |
| suara-tts | vastai | RTX 3080 (Vast.ai) VAST | 2 | $0.0695 (Rp1.279) | tidak memberi SSH dalam N menit | 2026-12-09 |

## Kesalahan (biaya terbuang)

Urut dari biaya terbuang terbesar. Pencegahan = saran otomatis; aturan rinci ada di `../pelajaran.md`.

| Jalur | Penyedia | Kejadian | Berapa kali | Terbuang | GPU | Pertama | Terakhir | Pencegahan |
|---|---|---|---|---|---|---|---|---|
| suara-tts | vastai | tidak memberi SSH dalam N menit | 6 | $0.1878 (Rp3.456) | RTX 3060 (Vast.ai) VAST, RTX 3080 (Vast.ai) VAST, RTX 3080 Ti (Vast.ai) VAST | 2026-12-09 | 2026-12-09 | Host lambat memberi SSH: dibayar tanpa hasil. Utamakan host andal (keandalan tinggi) dan internet cepat; mesin yang gagal SSH tidak dipilih lagi di batch itu. |

## Biaya per video nyata

Dari mesin yang benar-benar dipakai (termasuk yang terbuang). Pakai untuk mengganti angka perkiraan.

| Jalur | Penyedia | Mesin | Video jadi | Biaya | Per video |
|---|---|---|---|---|---|
| suara-tts | vastai | 7 | 440 | $0.4194 | $0.0010 (Rp18) |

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
| RTX 4070 SUPER 12 GB | 0.0992 | Rp826 | Rp459 | Rp444 | Rp413 | Rp390 | Rp383 | Rp376 | Rp373 | Rp372 | Rp370 | Rp370 |
| RTX 4080 SUPER 16 GB | 0.1369 | Rp952 | Rp593 | Rp578 | Rp548 | Rp526 | Rp518 | Rp512 | Rp509 | Rp507 | Rp506 | Rp505 |
| RTX 5070 Ti 16 GB | 0.1502 | Rp988 | Rp638 | Rp623 | Rp594 | Rp572 | Rp565 | Rp559 | Rp556 | Rp555 | Rp553 | Rp552 |
| RTX 5070 12 GB | 0.1481 | Rp1.164 | Rp705 | Rp685 | Rp647 | Rp618 | Rp609 | Rp601 | Rp597 | Rp595 | Rp594 | Rp592 |
| RTX A4500 20 GB | 0.1618 | Rp1.241 | Rp794 | Rp775 | Rp738 | Rp710 | Rp700 | Rp693 | Rp689 | Rp687 | Rp686 | Rp685 |

### webgl-chrome

- Kebutuhan: VGA GeForce kelas RTX 3060-3070 cukup: di atas RTX 3070 (22 TF) tidak lebih cepat; VRAM 8 GB; CPU 8 inti ke atas berclock tinggi (Chrome headless); Mesin wajib memberi akses grafis GPU ke Chrome (NVIDIA_DRIVER_CAPABILITIES graphics); tanpa itu WebGL jatuh ke CPU; Disk 20 GB, unduhan ±2 GB per batch; Kerja per video ±1,6 menit per menit film: waktu pasang setara 2-3 video, jadi batch 20-30 jauh lebih hemat dari 10.
- VGA terbaik: RTX 4060 Ti 16 GB, $0.0816/jam, tarif unduhan $0.0026/GB, internet 935 Mb/s; kerja 0.39 menit per video, pasang 4.6 menit.
- Saran isi batch: 9 (produksi 3/hari, tunggu maks 3 hari). Harga satuan $0.0028 (Rp52) = pasang $0.0007 + kerja $0.0008 + unduhan $0.0006; porsi pasang+unduhan 45%. Batas bawah batch sangat besar Rp30.

| VGA | $/jam | batch 1 | batch 5 | batch 9 | batch 10 | batch 20 | batch 30 | batch 50 | batch 75 | batch 100 | batch 150 | batch 200 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| RTX 4060 Ti 16 GB | 0.0816 | Rp239 | Rp71 | Rp52 | Rp50 | Rp39 | Rp36 | Rp33 | Rp31 | Rp31 | Rp30 | Rp30 |
| RTX 3060 12 GB | 0.1123 | Rp282 | Rp87 | Rp66 | Rp63 | Rp51 | Rp47 | Rp43 | Rp42 | Rp41 | Rp40 | Rp40 |
| RTX 3070 8 GB | 0.0874 | Rp443 | Rp114 | Rp78 | Rp73 | Rp53 | Rp46 | Rp40 | Rp38 | Rp36 | Rp35 | Rp34 |
| V100 32 GB | 0.1376 | Rp267 | Rp90 | Rp70 | Rp67 | Rp56 | Rp53 | Rp50 | Rp48 | Rp47 | Rp47 | Rp46 |
| RTX 3060 Ti 8 GB | 0.1444 | Rp339 | Rp107 | Rp81 | Rp78 | Rp63 | Rp59 | Rp55 | Rp53 | Rp52 | Rp51 | Rp50 |
| RTX 3090 24 GB | 0.1656 | Rp384 | Rp121 | Rp92 | Rp89 | Rp72 | Rp67 | Rp62 | Rp60 | Rp59 | Rp58 | Rp57 |

