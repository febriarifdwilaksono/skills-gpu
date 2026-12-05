# Jalur: `blender-cycles`

Render 3D Blender Cycles di GPU sewaan. Dipakai: YT-Motion "3D Blender".

## Ciri pekerjaan

- **Hambatan utama: kecepatan per inti CPU pengumpan, bukan GPU.** GPU mahal dengan CPU lemah tetap lambat.
- Jalankan banyak proses Blender sekaligus (YT-Motion: 6 proses) dengan NVIDIA MPS supaya GPU terisi.
- Wajib uji kecepatan sebelum render: 120 bingkai. Laju minimum = `bingkai_video * harga_per_jam / (60 * biaya_maks_per_video)`.

## Saringan khusus jalur ini

| Cek | Tolak bila |
|---|---|
| CPU (`/proc/cpuinfo`) | Zen2, Xeon Gold gen 2-3 (6342, 6138, Cascade/Ice Lake), CPU PC rumahan |
| Jatah inti (kuota cgroup) | < 7 inti (bagus >= 10) |
| `loadavg` | > 20 |
| Pasang Blender (bpy + uv) | > 15 menit atau gagal |
| Uji kecepatan | laju < laju minimum, atau uji melewati batas waktu |
| `nvidia-smi` selama uji | GPU 0% 6 kali berturut-turut (Blender jatuh ke CPU) |

Saringan umum (internet, SSH, stok habis) ada di `SKILL.md` bagian 3.

## Data riset

### YT-Motion, 3-5 Des 2026

Kondisi: 720p (1080x1920 diperkecil), 8 sampel, 30 fps, 6 proses + MPS, uji 120 bingkai. Video ±1.850-2.180 bingkai (±62-73 detik). Batas biaya pemilik <= $0,16/video. Sumber: `riwayat_pod.jsonl` dan `cpu_db.json` YT-Motion.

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
- Pasang Blender (bpy 5.3 + uv): 40 detik sampai 7 menit, tergantung host. Internet host terukur 41,9 MB/s, jadi lamanya bukan karena jaringan.
- SSH siap ±1,5 menit setelah pod dibuat.
- Render per video (dikerjakan barengan, menit tumpang tindih): 11-31 menit.

Implementasi: YT-Motion `server/teknik3d/runpod.mjs`:

- `pilihanPod`, `nilaiKomunitas`, `kelasCpu`: memilih host.
- `ukurInternet`: cek internet host.
- `renderAntrean`: antrean render.
