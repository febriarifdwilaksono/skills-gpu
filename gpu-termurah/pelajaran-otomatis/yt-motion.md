# Pelajaran otomatis: YT-Motion

Berkas ini ditulis otomatis oleh aplikasi YT-Motion (`server/gpuskill.mjs`) dari catatan tiap mesin GPU yang dihapus. Jangan diedit tangan: perubahan akan tertimpa saat aplikasi memperbarui. Pelajaran tulisan agen masuk ke `../pelajaran.md`; agen atau aplikasi lain menulis berkasnya sendiri di folder ini.

Diperbarui: 2026-12-09 04:26 UTC. Catatan: 6 mesin, biaya $0.1878 (Rp3.456), terbuang $0.1878 (Rp3.456, 100%).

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

- Kebutuhan: VGA saja: VoxCPM2 bekerja di GPU, CPU cukup 6 inti; VRAM 16 GB (model ±5 GB + cache kalimat; 16 GB = 16 kalimat bersamaan, sudah cukup); GPU Ampere ke atas (flash-attn butuh compute 8.0+): RTX 30xx/40xx/50xx, A-series; Kecepatan ditentukan bandwidth memori VGA (bukan TFLOPS): RTX 3090/5060 Ti cepat, RTX 4060 Ti (288 GB/s) lambat; Disk 60 GB (torch ±8 GB + model ±5 GB); Internet cepat dan tarif unduhan rendah: ±14 GB diunduh tiap batch (host bertarif $0,05/GB menambah $0,7 per batch); Kerja per klip hanya ±0,3-0,9 menit: biaya pasang paling menentukan, jadi isi batch sebesar mungkin.
- VGA terbaik: RTX 3060 12 GB, $0.0711/jam, tarif unduhan $0.0007/GB, internet 768 Mb/s; kerja 0.66 menit per suara, pasang 9.9 menit.
- Saran isi batch: 48 (produksi 19/hari, tunggu maks 2.5 hari). Harga satuan $0.0013 (Rp23) = pasang $0.0002 + kerja $0.0008 + unduhan $0.0002; porsi pasang+unduhan 36%. Batas bawah batch sangat besar Rp17.

| VGA | $/jam | batch 1 | batch 5 | batch 10 | batch 20 | batch 30 | batch 48 | batch 50 | batch 75 | batch 100 | batch 150 | batch 200 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| RTX 3060 12 GB | 0.0711 | Rp410 | Rp94 | Rp54 | Rp35 | Rp28 | Rp23 | Rp23 | Rp20 | Rp19 | Rp17 | Rp17 |
| RTX 3080 10 GB | 0.1391 | Rp594 | Rp130 | Rp72 | Rp43 | Rp33 | Rp26 | Rp26 | Rp22 | Rp20 | Rp18 | Rp17 |
| RTX 5060 Ti 16 GB | 0.1233 | Rp389 | Rp96 | Rp59 | Rp41 | Rp35 | Rp30 | Rp30 | Rp28 | Rp26 | Rp25 | Rp25 |
| RTX 3080 Ti 12 GB | 0.1522 | Rp821 | Rp175 | Rp95 | Rp54 | Rp41 | Rp31 | Rp30 | Rp25 | Rp22 | Rp19 | Rp18 |
| RTX 5070 12 GB | 0.1531 | Rp673 | Rp150 | Rp85 | Rp52 | Rp41 | Rp33 | Rp33 | Rp28 | Rp26 | Rp24 | Rp23 |
| RTX 4070 12 GB | 0.1278 | Rp857 | Rp188 | Rp104 | Rp62 | Rp48 | Rp38 | Rp37 | Rp31 | Rp29 | Rp26 | Rp25 |

### blender-cycles

- Kebutuhan: CPU host paling menentukan: Zen3/Zen4 (Ryzen 5000+, EPYC 7xx3/9xx4), Intel gen 12-14 atau Core Ultra, 10 vCPU ke atas. Zen2 dan Xeon E5/Gold lama ±45% lebih lambat; VGA 16 GB termurah cukup (RTX 4060 Ti / 5060 Ti): GPU lebih kencang tidak mempercepat karena CPU yang membatasi; VRAM 16 GB (6 proses Blender sekaligus); Driver NVIDIA 580 ke atas, CUDA 13; Disk 80 GB, unduhan ±3 GB per batch; Kerja per video ±14 menit (1.950 bingkai, 137 bingkai/menit): harga per jam dan CPU paling menentukan, waktu pasang kecil.
- VGA terbaik: RTX 5060 Ti 16 GB, $0.1356/jam, tarif unduhan $0.0001/GB, internet 399 Mb/s; kerja 17.14 menit per video, pasang 8 menit.
- Saran isi batch: 6 (produksi 3/hari, tunggu maks 2 hari). Harga satuan $0.0427 (Rp786) = pasang $0.0030 + kerja $0.0387 + unduhan $0.0001; porsi pasang+unduhan 7%. Batas bawah batch sangat besar Rp731.

| VGA | $/jam | batch 1 | batch 5 | batch 6 | batch 10 | batch 20 | batch 30 | batch 50 | batch 75 | batch 100 | batch 150 | batch 200 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| RTX 5060 Ti 16 GB | 0.1356 | Rp1.068 | Rp797 | Rp786 | Rp763 | Rp746 | Rp741 | Rp736 | Rp734 | Rp733 | Rp732 | Rp731 |
| RTX 4060 Ti 16 GB | 0.1422 | Rp1.270 | Rp869 | Rp852 | Rp818 | Rp793 | Rp785 | Rp778 | Rp775 | Rp773 | Rp772 | Rp771 |
| RTX 5070 Ti 16 GB | 0.2116 | Rp1.355 | Rp884 | Rp865 | Rp825 | Rp796 | Rp786 | Rp778 | Rp774 | Rp772 | Rp770 | Rp769 |
| RTX 4000 Ada 20 GB | 0.2519 | Rp1.611 | Rp1.137 | Rp1.118 | Rp1.078 | Rp1.049 | Rp1.039 | Rp1.031 | Rp1.027 | Rp1.025 | Rp1.023 | Rp1.022 |
| RTX 5080 16 GB | 0.2756 | Rp1.926 | Rp1.185 | Rp1.154 | Rp1.092 | Rp1.046 | Rp1.030 | Rp1.018 | Rp1.012 | Rp1.009 | Rp1.006 | Rp1.004 |
| RTX A4000 16 GB | 0.1778 | Rp3.519 | Rp1.520 | Rp1.437 | Rp1.271 | Rp1.146 | Rp1.104 | Rp1.071 | Rp1.054 | Rp1.046 | Rp1.038 | Rp1.033 |

### webgl-chrome

- Kebutuhan: VGA GeForce kelas RTX 3060-3070 cukup: di atas RTX 3070 (22 TF) tidak lebih cepat; VRAM 8 GB; CPU 8 inti ke atas berclock tinggi (Chrome headless); Mesin wajib memberi akses grafis GPU ke Chrome (NVIDIA_DRIVER_CAPABILITIES graphics); tanpa itu WebGL jatuh ke CPU; Disk 20 GB, unduhan ±2 GB per batch; Kerja per video ±1,6 menit per menit film: waktu pasang setara 2-3 video, jadi batch 20-30 jauh lebih hemat dari 10.
- VGA terbaik: RTX 4060 Ti 16 GB, $0.1237/jam, tarif unduhan $0.0026/GB, internet 669 Mb/s; kerja 0.89 menit per video, pasang 4.8 menit.
- Saran isi batch: 9 (produksi 3/hari, tunggu maks 3 hari). Harga satuan $0.0045 (Rp82) = pasang $0.0011 + kerja $0.0018 + unduhan $0.0006; porsi pasang+unduhan 38%. Batas bawah batch sangat besar Rp53.

| VGA | $/jam | batch 1 | batch 5 | batch 9 | batch 10 | batch 20 | batch 30 | batch 50 | batch 75 | batch 100 | batch 150 | batch 200 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| RTX 4060 Ti 16 GB | 0.1237 | Rp329 | Rp107 | Rp82 | Rp79 | Rp65 | Rp60 | Rp57 | Rp55 | Rp54 | Rp53 | Rp53 |
| RTX 3070 8 GB | 0.1348 | Rp442 | Rp137 | Rp103 | Rp99 | Rp80 | Rp74 | Rp68 | Rp66 | Rp65 | Rp63 | Rp63 |
| RTX 3080 10 GB | 0.1317 | Rp292 | Rp122 | Rp104 | Rp101 | Rp91 | Rp87 | Rp84 | Rp83 | Rp82 | Rp81 | Rp81 |
| RTX 4060 8 GB | 0.0922 | Rp309 | Rp124 | Rp104 | Rp101 | Rp90 | Rp86 | Rp83 | Rp81 | Rp80 | Rp80 | Rp79 |
| RTX 4070 SUPER 12 GB | 0.0997 | Rp442 | Rp143 | Rp110 | Rp106 | Rp87 | Rp81 | Rp76 | Rp74 | Rp72 | Rp71 | Rp71 |
| RTX 4070 12 GB | 0.1207 | Rp360 | Rp135 | Rp110 | Rp107 | Rp93 | Rp88 | Rp84 | Rp82 | Rp81 | Rp80 | Rp80 |

