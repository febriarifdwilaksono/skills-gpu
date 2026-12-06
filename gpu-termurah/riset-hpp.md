# Riset HPP (wajib sebelum menyewa)

Pemilik, 6 Des 2026: "wajib riset terlebih dahulu, misalkan voice butuh nya apa aja, misalkan hanya butuh VGA, VGA berapa yang bisa meminimalisir harga jadi nya, terus per batch ini berapa banyak dan jatuh satuannya hitungannya berapa. begitu pun yang lain, harus menghitung dengan detail untuk meminimalisir harga hpp".

Sebelum memakai jalur baru, mengubah setelan jalur, atau memilih GPU untuk pekerjaan yang belum diriset: jawab lima pertanyaan ini dengan angka. Tidak ada angka = ukur dulu dengan satu uji kecil, bukan tebakan.

## 1. Lima pertanyaan riset

1. **Butuh apa saja?** VGA saja, atau CPU juga? Berapa VRAM, inti CPU, disk, versi CUDA/driver? Berapa GB diunduh tiap batch?
2. **Apa yang membatasi kecepatan?** GPU, CPU pengumpan, internet, atau disk? Di atas kelas GPU mana kecepatan tidak naik lagi (plafon)?
3. **VGA mana yang paling menekan harga jadi?** Untuk tiap jenis VGA yang siap: harga satuan = rumus bagian 2, termasuk pasang dan tarif unduhan host. Bukan harga per jam.
4. **Per batch berapa banyak?** Kurva harga satuan menurut isi batch (1, 5, 10, 20, 30, 50, 100, 200). Batas = produksi per hari x lama video boleh menunggu.
5. **Jatuhnya satuan berapa?** Rincian satu satuan: pasang (dibagi isi batch) + kerja + unduhan (dibagi isi batch), dalam $ dan Rp (kurs 18.400). Plus per hari dan per bulan.

## 2. Rumus

```
kerja_per_satuan = menit kerja satu video/klip di VGA itu (dari ukuran nyata, dibatasi plafon jalur)
menit_pasang     = pasang_jalur + unduhGB * 8000 / internet_Mbps / 60
harga_satuan(n)  = harga_per_jam * (menit_pasang / n + kerja_per_satuan) / 60 + unduhGB * tarif_unduhan / n
batas_bawah      = harga_per_jam * kerja_per_satuan / 60          (batch sangat besar)
porsi_pasang(n)  = (bagian pasang + unduhan) / harga_satuan(n)
```

## 3. Memilih isi batch

- Makin besar batch makin murah per satuan, karena pasang dan unduhan dibagi lebih banyak. Tapi video makin lama menunggu.
- Saran = isi terkecil yang kalau digandakan hemat kurang dari 10%.
- Paling banyak `produksi_per_hari x lama_tunggu_maksimal`. Kalau batas tunggu tercapai lebih dulu, ambil isi terbesar yang masih boleh.
- Porsi pasang tinggi (> 50%) = batch terlalu kecil untuk jalur itu. Porsi pasang < 5% = batch lebih besar hampir tidak menghemat; perkecil supaya video tidak menunggu.

## 4. Hasil riset YT-Motion (6 Des 2026, katalog Vast.ai, host terverifikasi)

Produksi nyata 26 Nov-5 Des 2026: ±20 video tegak per hari (semua kanal), Teknik 3D ±2,7 per hari. Narasi nyata 1,1-1,2 menit per video (batch 30 klip = 33 menit narasi; batch 11 klip = 13 menit).

### suara-tts (VoxCPM2)

| Pertanyaan | Jawaban |
|---|---|
| Butuh apa | VGA saja. VRAM 16 GB (model ±5 GB + cache 16 kalimat bersamaan), Ampere ke atas (flash-attn butuh compute 8.0+), CPU 6 inti cukup, disk 60 GB, unduhan ±14 GB per batch |
| Pembatas | Bukan kecepatan GPU: kerja hanya ±0,2-0,4 menit per klip. Yang menentukan biaya pasang (±5 menit + waktu unduh) dan tarif unduhan host |
| VGA terbaik | VGA 16 GB termurah per jam dengan tarif unduhan ±$0/GB dan internet >= 800 Mb/s. Katalog 6 Des: RTX 5060 Ti 16 GB $0,123/jam, RTX 4060 Ti 16 GB $0,143/jam. VGA 24 GB atau lebih kencang tidak menurunkan harga satuan |
| Isi batch | Kurva RTX 5060 Ti: batch 10 Rp42, 20 Rp28, 30 Rp24, 48 Rp20, 100 Rp17, 200 Rp16 per klip. Saran 48 (19 per hari x 2,5 hari tunggu). Porsi pasang+unduhan 29% di batch 48 |
| Harga satuan | ±$0,0011 (Rp20) per klip = pasang $0,0003 + kerja $0,0008 + unduhan $0. Batas bawah ±Rp16. ±Rp400 per hari, ±Rp11.500 per bulan untuk 19 klip per hari |

Pembanding nyata RunPod Community (5 Des): RTX 5080 30 klip $0,139 ($0,0046 = Rp85 per klip); RTX A5000 11 klip $0,031 ($0,0028 = Rp52).

### blender-cycles

| Pertanyaan | Jawaban |
|---|---|
| Butuh apa | CPU pengumpan kencang: 10 inti efektif ke atas, EPYC Zen3/Zen4. VGA sedang, VRAM 16 GB, driver 580+, CUDA 13, disk 80 GB, unduhan ±3 GB |
| Pembatas | CPU. Di atas kelas RTX 2000 Ada (±12 TF) hampir tidak lebih cepat (RTX 2000 Ada 103 bingkai/menit, RTX 4080 SUPER 108). Jatah 5 inti turun ke 65 |
| VGA terbaik | VGA 16 GB termurah per jam dengan CPU >= 10 inti. Katalog 6 Des: RTX 5060 Ti 16 GB $0,169/jam, RTX 4060 Ti 16 GB $0,142/jam |
| Isi batch | Kerja ±32 menit per video jauh di atas pasang ±6,5 menit: batch 1 Rp2.104, 5 Rp1.735, 6 Rp1.719, 10 Rp1.689, 200 Rp1.645. **Batch 5-6 sudah cukup** (hanya ±2% lebih mahal dari 10, video menunggu setengahnya) |
| Harga satuan | ±$0,093 (Rp1.719) per video di batch 6; porsi pasang+unduhan 4%. Yang menekan HPP di sini harga per jam dan CPU, bukan isi batch |

### webgl-chrome

| Pertanyaan | Jawaban |
|---|---|
| Butuh apa | VGA GeForce kelas RTX 3060-3070, VRAM 8 GB, CPU 8 inti berclock tinggi, disk 20 GB, unduhan ±2 GB |
| Pembatas | CPU/clock: di atas RTX 3070 (22 TF) tidak lebih cepat; kartu kerja (A5000/A4000) lebih lambat |
| VGA terbaik | RTX 3070 8 GB $0,076/jam (katalog 6 Des) |
| Isi batch | Pasang setara 2-3 video: batch 5 Rp79, 9 Rp61, 10 Rp58, 20 Rp48, 30 Rp44, 50 Rp41. Saran dibatasi produksi (±3 per hari x 3 hari = 9). Kalau produksi WebGL naik, batch 20-30 hemat 20-30% |
| Harga satuan | ±$0,0033 (Rp61) per video di batch 9 = pasang $0,0007 + kerja $0,0020 + unduhan $0,0006 |

Angka di atas berubah tiap hari mengikuti katalog. Riset terbaru dihitung ulang otomatis tiap hari oleh YT-Motion dan ditulis di `pelajaran-otomatis/yt-motion.md` bagian "Riset HPP terakhir".

## 5. Jalur baru: isi tabel ini dulu

| Pertanyaan | Jawaban (angka + sumber + tanggal) |
|---|---|
| Butuh apa | |
| Pembatas | |
| VGA terbaik | |
| Isi batch | |
| Harga satuan | |

## Rujukan implementasi

YT-Motion `server/vastai.mjs`: `riset`, `saranBatch`, `rincianSatuan`, `JALUR[...].kebutuhan`, `PRODUKSI`. Tampilan: menu GPU Cloud, tab Vast.ai, panel "Riset HPP".
