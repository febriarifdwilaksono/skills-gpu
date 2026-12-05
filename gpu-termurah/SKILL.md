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

## Rujukan implementasi

YT-Motion: `server/teknik3d/runpod.mjs`:
- `pilihanPod`, `nilaiKomunitas`, `kelasCpu`: pemilihan host.
- `ukurInternet`: cek internet host.
- `renderAntrean`: antrean render.

Riwayat: `data/teknik3d/bench/riwayat_pod.jsonl`.
