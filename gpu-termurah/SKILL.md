---
name: gpu-termurah
description: Memilih dan menyewa GPU cloud (RunPod Community/Secure) dengan biaya per hasil serendah mungkin, sesuai jenis pekerjaan (3D Blender/Cycles, 3D WebGL/Chrome headless, suara/TTS, lainnya). Pakai saat agen mana pun perlu membuat pod GPU, memilih GPU termurah, menolak host jelek, atau melaporkan biaya render.
---

# GPU termurah per hasil

Ukuran yang dikejar: **biaya per video (per hasil), bukan harga per jam.** GPU murah yang lambat atau host yang gagal sering lebih mahal.

Rumus: `biaya per video = harga_per_jam / 60 * menit_per_video`. Laju minimum host = `bingkai_video * harga_per_jam / (60 * biaya_maks_per_video)`.

Vast.ai (tarif unduhan per GB, waktu pasang dibayar): rumus lengkap dengan biaya pasang dan unduhan ada di [vastai.md](vastai.md) bagian 2. Rumus di atas hanya berlaku kalau pasang dan unduhan gratis atau sudah kecil dibagi isi batch.

## 1. Daftar jalur (pilih dulu sesuai pekerjaan)

Tiap kebutuhan render punya jalur sendiri: ciri, saringan khusus, dan data riset. Baca `SKILL.md` ini (aturan umum), lalu berkas jalurnya.

Tipe rendering (5 jalur besar): lihat bagian 1a.

Satu video bisa memakai lebih dari satu jalur. Contoh: aset dari `ai-3d-generator`, dirender di `blender-cycles`, suara dari `suara-tts`. Hitung biaya per video dari semua jalur yang dipakai.

| Jalur | Pekerjaan | Penentu kecepatan | Berkas |
|---|---|---|---|
| `blender-cycles` | 3D Blender (Cycles) | CPU pengumpan + GPU | [jalur/blender-cycles.md](jalur/blender-cycles.md) |
| `webgl-chrome` | 3D WebGL lewat Chrome headless | GPU apa saja | [jalur/webgl-chrome.md](jalur/webgl-chrome.md) |
| `game-engine-realtime` | Unreal Engine 5, Unity | GPU + VRAM, disk, internet | [jalur/game-engine-realtime.md](jalur/game-engine-realtime.md) |
| `web3d-hibrida` | Spline, After Effects | lisensi; sering tidak di GPU sewaan | [jalur/web3d-hibrida.md](jalur/web3d-hibrida.md) |
| `ai-3d-generator` | Tripo, Rodin, ComfyUI | VRAM / harga kredit API | [jalur/ai-3d-generator.md](jalur/ai-3d-generator.md) |
| `suara-tts` | Suara / TTS | VRAM | [jalur/suara-tts.md](jalur/suara-tts.md) |
| `video-ai-comfyui` | Video AI generatif di ComfyUI (Wan 2.2, Qwen-Image-Edit) | GPU + VRAM, internet saat pasang | [jalur/video-ai-comfyui.md](jalur/video-ai-comfyui.md) |
| `lora-karakter` | Latih LoRA karakter (ai-toolkit, Qwen-Image-Edit) | daya hitung GPU bf16, VRAM >= 48 GB | [jalur/lora-karakter.md](jalur/lora-karakter.md) |
| (baru) | pekerjaan lain | ukur dulu | salin [jalur/_contoh-jalur-baru.md](jalur/_contoh-jalur-baru.md) |

Jangan menerapkan aturan satu jalur ke jalur lain. Saringan Blender terlalu ketat untuk WebGL dan suara.

## 1a. Tipe rendering (5 jalur besar)

Setiap jalur berkas di atas masuk ke salah satu dari 5 tipe rendering. Video baru: tentukan tipenya dulu, lalu pakai berkas jalurnya. Belum ada berkas = buat dari `jalur/_contoh-jalur-baru.md`. (Ditambahkan Studio Animasi AI, 6 Des 2026, atas permintaan pemilik.)

| No | Tipe rendering | Contoh alat | Berkas jalur | Penentu biaya utama |
|---|---|---|---|---|
| 1 | Kode & Browser | Three.js, WebGL, GLSL | `webgl-chrome` | GPU apa saja, pastikan bukan SwiftShader |
| 2 | Software Desktop 3D | Blender, Cinema 4D, Houdini | `blender-cycles` | CPU pengumpan + GPU |
| 3 | Game Engine Real-Time | Unreal Engine 5, Unity | `game-engine-realtime` | GPU + VRAM, disk, internet (belum ada data) |
| 4 | Web 3D Visual & Hibrida | Spline, After Effects | `web3d-hibrida` (Spline ekspor web: aturan `webgl-chrome`) | lisensi; After Effects tidak di GPU Linux sewaan |
| 5 | AI 3D Asset & World Generator | ComfyUI, Tripo AI, Rodin | `video-ai-comfyui` (video AI di ComfyUI); `lora-karakter` (latih LoRA tokoh); `ai-3d-generator` (aset 3D, API per generasi) | GPU + VRAM, internet saat pasang; atau harga kredit API |
| - | Pendukung (bukan gambar) | TTS / suara | `suara-tts` | VRAM |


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
| CPU (±1 menit) | `/proc/cpuinfo`, `nproc`, kuota cgroup, `loadavg` | sesuai saringan berkas jalur |
| Internet | Unduh 40 MB (mis. wheel PyPI) dengan `curl -r 0-41943039 --max-time 25` | < 5 MB/s |
| Pasang perangkat | Batas waktu | > 15 menit atau gagal |
| Uji kecepatan | sesuai berkas jalur | Laju < laju minimum |
| Pemakaian GPU saat uji | `nvidia-smi` util | 0% berturut-turut 6 kali (kerja jatuh ke CPU) |
| Koneksi | SSH/scp | Putus atau timeout saat disiapkan |

Tanda host bagus dan buruk per pekerjaan: lihat bagian "Data riset" di berkas jalur.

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
4. Catat kesalahan dan pelajaran batch ini di [pelajaran.md](pelajaran.md) (wajib, pemilik 6 Des 2026). Sumber: catatan otomatis aplikasi dan log batch.

## 7. Menambah pekerjaan atau pengalaman baru

- Pekerjaan baru: salin `jalur/_contoh-jalur-baru.md`, beri nama jalur, isi dari 1 uji kecil (bukan tebakan), lalu tambah barisnya di bagian 1.
- Temuan host atau GPU baru: tambahkan di "Data riset" berkas jalur yang sesuai, dengan sumber agen dan tanggal.
- Ubah repo skill ini (`skills-gpu`), lalu `git pull` di tiap agen. Jangan menyalin skill ke project.
- **Hanya melengkapi, tidak menghapus.** Data agen lain tetap dipertahankan. Kalau temuan baru berbeda, tambahkan barisnya dengan sumber dan tanggal; pertentangan dibiarkan terlihat, bukan ditimpa.

## 8. Data riset

Data riset ada di berkas jalur masing-masing (bagian 1). Tambahkan, jangan hapus.

## Rujukan implementasi

Lihat bagian akhir tiap berkas jalur.

## 9. Vast.ai (penyedia kedua)

Ditambahkan YT-Motion, 6 Des 2026. Baca [vastai.md](vastai.md) sebelum memilih atau menyewa mesin Vast.ai.

- Urutkan dari biaya per video jadi, termasuk waktu pasang, waktu unduh, dan tarif unduhan host. Jangan urutkan dari harga per jam.
- Hanya host terverifikasi. Selalu.
- Filter harga, internet, dan bandwidth longgar; rumus per video yang memilih. Hitung alasan gugur.
- Tampilkan 30 mesin siap termurah per video. Pemilik boleh memilih satu mesin manual per jalur.
- RunPod dan Vast.ai punya saklar sendiri. Dua-duanya aktif: Vast.ai dicoba dulu, RunPod cadangan.
- Studio Animasi AI (jalur `video-ai-comfyui` dan `lora-karakter`, 6 Des 2026): rumus HPP per klip, filter dua mode (otomatis/manual), pembelajaran dari render nyata, minimum antrean, dan unduh-lalu-hapus hasil ada di [vastai.md](vastai.md) bagian 8.

## 10. Kesalahan dan pelajaran (wajib)

Ditambahkan atas perintah pemilik, 6 Des 2026: "setiap kesalahan dan pembelajaran wajib terus dicatat guna memperkecil hpp, catat semua nya dan atur dari skill-gpu".

- Sebelum memilih GPU: baca [pelajaran.md](pelajaran.md) bagian 4-5. Jangan mengulang kesalahan yang statusnya `berlaku`.
- Sesudah tiap batch, uji, atau kejadian: tulis kejadian baru di pelajaran.md bagian 4 (penyebab, biaya terbuang, pencegahan, status).
- Catatan otomatis YT-Motion: `data/gpu-pelajaran/kejadian.jsonl` dan menu GPU Cloud panel "Kesalahan & pelajaran".
- Hanya menambah. Pelajaran lama yang tidak tepat lagi diberi status `diganti`, tidak dihapus.
- **Tarik dulu, baru kirim:** `git pull --rebase` sebelum mengubah, push ditolak = tarik lagi lalu push lagi, tanpa `--force` (aturan lengkap di `AGENTS.md`). Hasil agen lain tidak boleh hilang.
- Pencatatan otomatis tanpa pemilik: tiap sumber menulis berkasnya sendiri di [pelajaran-otomatis/](pelajaran-otomatis/). Larangan otomatis (GPU yang gagal berulang tanpa hasil) ada di sana; baca semua berkas di folder itu sebelum memilih GPU.

## 11. Riset HPP dulu, baru sewa (wajib)

Ditambahkan atas perintah pemilik, 6 Des 2026. Sebelum memakai jalur baru, mengubah setelan jalur, atau memilih GPU untuk pekerjaan yang belum diriset: jawab lima pertanyaan di [riset-hpp.md](riset-hpp.md) dengan angka.

1. Butuh apa saja (VGA saja atau CPU juga; VRAM, inti, disk, unduhan).
2. Apa pembatas kecepatannya dan di mana plafonnya.
3. VGA mana yang paling menekan harga jadi (harga satuan, bukan per jam).
4. Per batch berapa banyak (kurva isi batch, dibatasi produksi x lama tunggu).
5. Jatuhnya satuan berapa (pasang + kerja + unduhan, $ dan Rp, per hari dan per bulan).
