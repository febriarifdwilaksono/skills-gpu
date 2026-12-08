# Pelajaran otomatis: YT-Motion

Berkas ini ditulis otomatis oleh aplikasi YT-Motion (`server/gpuskill.mjs`) dari catatan tiap mesin GPU yang dihapus. Jangan diedit tangan: perubahan akan tertimpa saat aplikasi memperbarui. Pelajaran tulisan agen masuk ke `../pelajaran.md`; agen atau aplikasi lain menulis berkasnya sendiri di folder ini.

Diperbarui: 2026-12-08 09:08 UTC. Catatan: 0 mesin, biaya $0.0000 (Rp0), terbuang $0.0000 (Rp0, 0%).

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

Dihitung 2026-12-08. Harga satuan = per video jadi (suara: per klip) pada isi batch saran; batch = produksi per hari x lama tunggu maksimal.

### suara-tts

- Kebutuhan: VGA saja: VoxCPM2 bekerja di GPU, CPU cukup 6 inti; VRAM 16 GB (model ±5 GB + cache kalimat; 16 GB = 16 kalimat bersamaan, sudah cukup); GPU Ampere ke atas (flash-attn butuh compute 8.0+): RTX 30xx/40xx/50xx, A-series; Disk 60 GB (torch ±8 GB + model ±5 GB); Internet cepat dan tarif unduhan rendah: ±14 GB diunduh tiap batch; Kerja per klip hanya ±0,2-0,4 menit: biaya pasang paling menentukan, jadi isi batch sebesar mungkin.
- VGA terbaik: RTX 5060 Ti 16 GB, $0.1460/jam, tarif unduhan $0.0000/GB, internet 816 Mb/s; kerja 0.38 menit per suara, pasang 7.3 menit.
- Saran isi batch: 48 (produksi 19/hari, tunggu maks 2.5 hari). Harga satuan $0.0013 (Rp24) = pasang $0.0004 + kerja $0.0009 + unduhan $0.0000; porsi pasang+unduhan 28%. Batas bawah batch sangat besar Rp19.

| VGA | $/jam | batch 1 | batch 5 | batch 10 | batch 20 | batch 30 | batch 48 | batch 50 | batch 75 | batch 100 | batch 150 | batch 200 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| RTX 5060 Ti 16 GB | 0.146 | Rp344 | Rp83 | Rp50 | Rp34 | Rp28 | Rp24 | Rp24 | Rp22 | Rp21 | Rp20 | Rp19 |
| RTX 4060 Ti 16 GB | 0.1367 | Rp452 | Rp105 | Rp61 | Rp39 | Rp32 | Rp27 | Rp26 | Rp23 | Rp22 | Rp20 | Rp20 |
| RTX 3080 Ti 12 GB | 0.1589 | Rp721 | Rp155 | Rp84 | Rp49 | Rp37 | Rp29 | Rp28 | Rp23 | Rp21 | Rp19 | Rp17 |
| RTX 3080 10 GB | 0.1697 | Rp662 | Rp146 | Rp81 | Rp49 | Rp38 | Rp30 | Rp30 | Rp25 | Rp23 | Rp21 | Rp20 |
| RTX 3070 8 GB | 0.0922 | Rp911 | Rp193 | Rp103 | Rp59 | Rp44 | Rp32 | Rp32 | Rp26 | Rp23 | Rp20 | Rp18 |
| RTX 4070 Ti 12 GB | 0.15 | Rp1.003 | Rp210 | Rp111 | Rp61 | Rp45 | Rp32 | Rp31 | Rp25 | Rp22 | Rp18 | Rp17 |

### blender-cycles

- Kebutuhan: CPU pengumpan yang kencang: 10 inti efektif ke atas, EPYC Zen3/Zen4 (Zen2 dan Xeon Gold 6342 lambat); VGA sedang cukup: di atas kelas RTX 2000 Ada (±12 TF) hampir tidak lebih cepat; VRAM 16 GB (6 proses Blender sekaligus); Driver NVIDIA 580 ke atas, CUDA 13; Disk 80 GB, unduhan ±3 GB per batch; Kerja per video ±32 menit: harga per jam paling menentukan, waktu pasang kecil jadi batch kecil pun hemat.
- VGA terbaik: RTX 5060 Ti 16 GB, $0.1289/jam, tarif unduhan $0.0026/GB, internet 579 Mb/s; kerja 31.71 menit per video, pasang 6.7 menit.
- Saran isi batch: 6 (produksi 3/hari, tunggu maks 2 hari). Harga satuan $0.0729 (Rp1.341) = pasang $0.0024 + kerja $0.0681 + unduhan $0.0013; porsi pasang+unduhan 5%. Batas bawah batch sangat besar Rp1.275.

| VGA | $/jam | batch 1 | batch 5 | batch 6 | batch 10 | batch 20 | batch 30 | batch 50 | batch 75 | batch 100 | batch 150 | batch 200 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| RTX 5060 Ti 16 GB | 0.1289 | Rp1.681 | Rp1.354 | Rp1.341 | Rp1.313 | Rp1.293 | Rp1.286 | Rp1.281 | Rp1.278 | Rp1.277 | Rp1.275 | Rp1.275 |
| RTX 4060 Ti 16 GB | 0.1422 | Rp2.058 | Rp1.808 | Rp1.798 | Rp1.777 | Rp1.762 | Rp1.756 | Rp1.752 | Rp1.750 | Rp1.749 | Rp1.748 | Rp1.747 |
| RTX A4000 16 GB | 0.1824 | Rp4.363 | Rp2.349 | Rp2.265 | Rp2.097 | Rp1.971 | Rp1.929 | Rp1.896 | Rp1.879 | Rp1.870 | Rp1.862 | Rp1.858 |
| RTX 4000 Ada 20 GB | 0.2222 | Rp2.759 | Rp2.305 | Rp2.286 | Rp2.248 | Rp2.220 | Rp2.210 | Rp2.203 | Rp2.199 | Rp2.197 | Rp2.195 | Rp2.194 |
| RTX 5070 Ti 16 GB | 0.2222 | Rp2.779 | Rp2.309 | Rp2.289 | Rp2.250 | Rp2.221 | Rp2.211 | Rp2.203 | Rp2.199 | Rp2.197 | Rp2.195 | Rp2.194 |
| RTX 4080 SUPER 16 GB | 0.2622 | Rp3.248 | Rp2.718 | Rp2.696 | Rp2.651 | Rp2.618 | Rp2.607 | Rp2.598 | Rp2.594 | Rp2.592 | Rp2.590 | Rp2.589 |

### webgl-chrome

- Kebutuhan: VGA GeForce kelas RTX 3060-3070 cukup: di atas RTX 3070 (22 TF) tidak lebih cepat; VRAM 8 GB; CPU 8 inti ke atas berclock tinggi (Chrome headless); Disk 20 GB, unduhan ±2 GB per batch; Kerja per video ±1,6 menit per menit film: waktu pasang setara 2-3 video, jadi batch 20-30 jauh lebih hemat dari 10.
- VGA terbaik: RTX 3070 8 GB, $0.0885/jam, tarif unduhan $0.0026/GB, internet 602 Mb/s; kerja 1.6 menit per video, pasang 4.4 menit.
- Saran isi batch: 9 (produksi 3/hari, tunggu maks 3 hari). Harga satuan $0.0044 (Rp81) = pasang $0.0007 + kerja $0.0024 + unduhan $0.0006; porsi pasang+unduhan 30%. Batas bawah batch sangat besar Rp58.

| VGA | $/jam | batch 1 | batch 5 | batch 9 | batch 10 | batch 20 | batch 30 | batch 50 | batch 75 | batch 100 | batch 150 | batch 200 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| RTX 3070 8 GB | 0.0885 | Rp273 | Rp100 | Rp81 | Rp78 | Rp68 | Rp64 | Rp61 | Rp60 | Rp59 | Rp58 | Rp58 |
| RTX 4060 Ti 8 GB | 0.1037 | Rp298 | Rp109 | Rp88 | Rp86 | Rp74 | Rp70 | Rp67 | Rp65 | Rp64 | Rp64 | Rp63 |
| RTX 4070 SUPER 12 GB | 0.097 | Rp374 | Rp123 | Rp95 | Rp92 | Rp76 | Rp71 | Rp67 | Rp65 | Rp63 | Rp63 | Rp62 |
| RTX 4060 8 GB | 0.0922 | Rp295 | Rp118 | Rp99 | Rp97 | Rp86 | Rp82 | Rp79 | Rp77 | Rp77 | Rp76 | Rp76 |
| RTX 3060 Ti 8 GB | 0.0976 | Rp307 | Rp121 | Rp100 | Rp98 | Rp86 | Rp82 | Rp79 | Rp77 | Rp77 | Rp76 | Rp76 |
| RTX 4070 12 GB | 0.1207 | Rp335 | Rp125 | Rp101 | Rp98 | Rp85 | Rp81 | Rp77 | Rp75 | Rp75 | Rp74 | Rp73 |

