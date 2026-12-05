---
name: gpu-termurah
description: Memilih dan menyewa GPU cloud (RunPod Community/Secure) dengan biaya per hasil serendah mungkin, sesuai jenis pekerjaan (3D Blender/Cycles, 3D WebGL/Chrome headless, suara/TTS, lainnya). Pakai saat agen mana pun perlu membuat pod GPU, memilih GPU termurah, menolak host jelek, atau melaporkan biaya render.
---

# GPU termurah per hasil

Ukuran yang dikejar: **biaya per video (per hasil), bukan harga per jam.** GPU murah yang lambat atau host yang gagal sering lebih mahal.

Rumus: `biaya per video = harga_per_jam / 60 * menit_per_video`. Laju minimum host = `bingkai_video * harga_per_jam / (60 * biaya_maks_per_video)`.

## 1. Profil kebutuhan

| Pekerjaan | Yang menentukan kecepatan | Syarat host | Catatan |
|---|---|---|---|
| 3D Blender (Cycles) | CPU pengumpan + GPU | CPU kuat: jatah >= 10 inti, load rendah, bukan Zen2 / Xeon Gold gen 2-3 | Wajib uji kecepatan (bench) sebelum render |
| 3D WebGL (Chrome headless) | GPU apa saja | Hampir semua GPU cocok | Jangan pakai saringan CPU Blender |
| Suara / TTS | VRAM | VRAM cukup untuk model | Semua GPU umumnya cocok |
| Lainnya | Ukur dulu | Tentukan dari 1 uji kecil | Simpan hasilnya ke riwayat |

Jangan menerapkan aturan satu pekerjaan ke pekerjaan lain. Saringan Blender terlalu ketat untuk WebGL dan suara.

## 2. Urutan memilih GPU

1. Baca katalog RunPod (API v2): harga, `availability`, `cudaVersions`. Buang yang di atas batas harga per jam.
2. Pilih awan: **Community** (paling murah, host PC orang, bisa gagal) atau **Secure** (±1,5-2x lebih mahal, pusat data, stabil). Biarkan pemilik memilih; Secure jadi cadangan kalau semua Community gagal dibuat.
3. Urutkan Community dari riwayat 7 hari:
   - pernah lolos: skor = `harga / laju_terukur` (makin kecil makin murah per hasil);
   - belum dikenal: skor = `100 + harga` (termurah dulu);
   - >= 2 gagal dalam 24 jam tanpa lolos: skor = `1000 + harga` (dicoba paling akhir, tidak dibuang).
4. Buat pod dengan `minVcpuCountPerGpu` dan `minCudaVersion` supaya host lemah tersaring sejak awal. Stok habis (RunPod 400 "no longer any instances") = coba GPU berikutnya, bukan gagal.

## 3. Saringan host (tolak cepat = hemat)

Setiap pemeriksaan gagal: **hapus pod saat itu juga**, catat alasan, coba host berikutnya. Batch tidak boleh berhenti karena satu host.

| Tahap | Cek | Tolak bila |
|---|---|---|
| CPU (±1 menit) | `/proc/cpuinfo`, `nproc`, kuota cgroup, `loadavg` | (Blender) Zen2, Xeon Gold 6342/6138, jatah < 7 inti, load > 20 |
| Internet | Unduh 40 MB (mis. wheel PyPI) dengan `curl -r 0-41943039 --max-time 25` | < 5 MB/s |
| Pasang perangkat | Batas waktu | > 15 menit atau gagal |
| Uji kecepatan (Blender) | 120 bingkai, 6 proses + MPS | Laju < laju minimum |
| Pemakaian GPU saat uji | `nvidia-smi` util | 0% berturut-turut 6 kali (kerja jatuh ke CPU) |
| Koneksi | SSH/scp | Putus atau timeout saat disiapkan |

Tanda host bagus (Blender, terukur): AMD EPYC 9354 / 7443P dengan jatah >= 10 inti. Contoh: RTX 4080 SUPER Community $0,28/jam = 108-190 bingkai/menit, ±$0,05-0,10 per video ±2.000 bingkai 720p 8 spp.

Host yang lolos uji boleh melewati bench berikutnya (catat "lolos uji" di riwayat).

## 4. Saat render

- Isi antrean ke pod yang sudah jalan; jangan buat pod baru per video.
- Unduh tiap hasil **begitu jadi**; jangan menunggu semua selesai. Host Community bisa dicabut kapan saja.
- Host dicabut di tengah jalan: buat pod baru, lanjutkan video yang belum jadi.

## 5. Riwayat (bahan belajar)

Satu baris JSONL per host yang dicoba:

```json
{"waktu":"ISO","gpu":"NVIDIA GeForce RTX 4080 SUPER","harga":0.28,"laju":108.1,"lajuMin":92.5,"lolos":true,"alasan":null,"cpu":"AMD EPYC 7443P","kuota_inti":10.2,"load":["4.7","12.7","17.6"],"net":41.9,"menitSetup":1.2,"host":"IP","dataCenterId":"COMMUNITY"}
```

Kegagalan "nyata" untuk menilai CPU: uji melewati batas waktu, GPU 0%, pasang gagal. Dua kegagalan nyata tanpa satu pun lolos = CPU itu ditandai tidak cocok.

## 6. Wajib setelah selesai

1. `GET https://api.runpod.io/v2/pods` harus 0 pod. Pod yatim = hapus.
2. Laporkan biaya ke pemilik tanpa diminta:
   - per pod: GPU, Community/Secure, menit, $, hasil atau alasan ditolak;
   - total;
   - biaya terbuang (host ditolak, render hilang, render ulang);
   - biaya per video jadi;
   - rupiah (kurs 18.400).
3. Jangan pernah mencetak API key. Baca dari penyimpanan rahasia.

## 7. Menambah pekerjaan atau pengalaman baru

- Pekerjaan baru: tambah satu baris di tabel profil (bagian 1). Isi dari 1 uji kecil, bukan tebakan.
- Host baru terbukti bagus atau jelek: tambah ke "Tanda host bagus" atau ke tabel saringan, lengkap dengan angka dan tanggal.
- Ubah repo skill ini (`skills-gpu`), lalu `git pull` di tiap agen. Jangan menyalin skill ke project.
- **Hanya melengkapi, tidak menghapus.** Data agen lain tetap dipertahankan. Kalau temuan baru berbeda, tambahkan barisnya dengan sumber dan tanggal; pertentangan dibiarkan terlihat, bukan ditimpa.

## 8. Data riset (tambahkan, jangan hapus)

Format tiap catatan: angka terukur, kondisi uji, sumber agen, tanggal.

### 8a. YT-Motion: 3D Blender Cycles (3-5 Des 2026)

Kondisi: 720p (1080x1920 diperkecil), 8 sampel, 30 fps, 6 proses Blender + NVIDIA MPS, uji 120 bingkai. Video ±1.850-2.180 bingkai (±62-73 detik). Batas biaya pemilik: <= $0,16 per video. Sumber: `riwayat_pod.jsonl` dan `cpu_db.json` YT-Motion.

**Hambatan utama = kecepatan per inti CPU pengumpan, bukan GPU.**

CPU host:

| CPU | Arsitektur | Status | Bukti |
|---|---|---|---|
| AMD EPYC 9354 / 9354P | Zen4 | pakai | RTX 2000 Ada, jatah 13,6 inti: 96-103,5 bingkai/menit |
| AMD EPYC 7443P | Zen3 | pakai | RTX 4080 SUPER, jatah 10,2 inti: 108 (uji), 120-190 saat antrean |
| AMD EPYC 7443 / 75F3 | Zen3 | belum cukup data | jatah 5,1 inti ditolak |
| AMD EPYC 7502 / 7352 / 7702 / 7K62 / EPYC-Rome (KVM) | Zen2 | jangan | 65-78 bingkai/menit; host sibuk ±10 |
| Intel Xeon Gold 6342 | Ice Lake-SP | jangan | RTX A5000: 7,7-49 bingkai/menit |
| Intel Xeon Gold 6138 / Cascade Lake | Xeon gen 2-3 | jangan | ditolak sebelum uji (sama keluarga dengan 6342) |
| Intel Core i7-11700F (PC rumahan) | Rocket Lake | jangan | RTX 3090 Community: uji tidak selesai (GPU tidak terpakai) |

GPU (harga Des 2026):

| GPU | Awan | $/jam | Hasil |
|---|---|---|---|
| RTX 4080 SUPER | Community | 0,28 | terbaik: 168-190 bingkai/menit pada video ringan; ±$0,05-0,10/video |
| RTX 2000 Ada | Secure | 0,24 | lolos hanya dengan EPYC 9354 (2 dari 9 host) |
| RTX A4500 | Secure | 0,25 | 1 dari 3 lolos (Zen2, bagian ringan saja) |
| RTX A5000 | Secure | 0,27 | 0 dari 7 lolos (selalu Xeon Gold 6342) |
| RTX 4000 Ada / A4000 | Secure | 0,25-0,28 | 0 lolos (Zen2) |
| RTX 3090 / 3090 Ti | Community | 0,22-0,27 | 0 lolos (CPU lemah / GPU 0%) |

Waktu dan biaya nyata:
- Batch 5 Des 2026: 6 video jadi, total $0,594 (±$0,099/video). Rinciannya: 2 pod RTX 4080 SUPER Community dan 4 host ditolak ($0,037). Host Community sempat dicabut di tengah render; aplikasi lanjut di pod baru.
- Pasang Blender (bpy 5.3 + uv): 40 detik sampai 7 menit tergantung host. Internet host diukur 41,9 MB/s, jadi lamanya bukan karena jaringan.
- SSH siap ±1,5 menit setelah pod dibuat.
- Stok Community sering habis ("no longer any instances"): coba GPU berikutnya, bukan gagal.

### 8b. YT-Motion: suara / TTS (4-5 Des 2026)

| GPU | Awan | Pasang | Kerja | Biaya |
|---|---|---|---|---|
| RTX 5080 | Community | - | 30 klip dalam 33 menit total | $0,139 (±$0,0046/klip) |
| RTX A5000 | Community | 8,6 menit | 3,1 menit untuk 11 klip | $0,031 (±$0,0028/klip) |

- Batas: <= $0,5/jam, <= Rp60 per menit audio.
- Waktu pasang (unduh model) lebih besar dari waktu kerja. Kumpulkan banyak klip per pod.
- Kunci API tanpa `billing:read`: biaya dihitung dari lama pod x harga.
- Pod bisa tertinggal kalau proses agen dibunuh (pernah 55 menit, ±$0,52). Selalu cek `GET /pods` setelah selesai.

### 8c. YT-Motion: 3D WebGL (Chrome headless)

Belum ada data biaya pod. Menurut pemilik, semua GPU kemungkinan cocok. Jangan pakai saringan CPU Blender di sini. Isi bagian ini setelah render pertama.

## Rujukan implementasi

YT-Motion: `server/teknik3d/runpod.mjs`:
- `pilihanPod`, `nilaiKomunitas`, `kelasCpu`: pemilihan host.
- `ukurInternet`: cek internet host.
- `renderAntrean`: antrean render.

Riwayat: `data/teknik3d/bench/riwayat_pod.jsonl`.
