# Kesalahan dan pelajaran (wajib dicatat)

Pemilik, 6 Des 2026: "setiap kesalahan dan pembelajaran wajib terus dicatat guna memperkecil hpp, catat semua nya dan atur dari skill-gpu".

Tujuannya satu: **HPP (biaya per video jadi) makin kecil.** Kesalahan yang sudah dibayar tidak boleh dibayar lagi oleh agen lain.

## 1. Kapan wajib mencatat

Setiap agen yang menyewa GPU (RunPod, Vast.ai, atau penyedia lain), sesudah tiap batch, uji, atau kejadian:

- mesin ditolak atau dihapus sebelum menghasilkan video (biaya terbuang);
- batch gagal, macet, atau kena batas waktu;
- mesin tertinggal (yatim) dan terus ditagih;
- perkiraan biaya meleset jauh dari biaya nyata (lebih dari 30%);
- ada cara baru yang terbukti lebih murah, atau angka terukur baru (laju, menit pasang, kerja per video).

Tidak ada kejadian baru = tidak perlu menulis. Kejadian yang sama terulang = tambahkan hitungan dan tanggalnya pada baris yang sudah ada, jangan menulis baris kembar.

## 2. Cara mencatat

1. `git pull` repo skill ini.
2. Tambahkan baris di tabel bagian 4, paling bawah, dengan format:

   | Tanggal | Sumber | Jalur | Kejadian | Biaya terbuang | Penyebab | Pencegahan | Status |

   - Sumber = aplikasi atau agen dan penyedia (contoh: "YT-Motion, RunPod Community").
   - Biaya terbuang dalam $ dan Rp (kurs 18.400). Tidak tahu pasti: tulis perkiraan dan tandai "±".
   - Pencegahan = aturan yang bisa dipakai agen lain (filter, angka batas, langkah cek). Bukan "lebih hati-hati".
   - Status: `berlaku` (sudah jadi aturan atau kode), `usul` (belum dipasang), `diganti` (ada pelajaran baru yang lebih tepat; sebut barisnya).
3. Kalau pelajaran mengubah angka atau saringan jalur: tambahkan juga di "Data riset" berkas jalurnya (`jalur/*.md`) atau di `vastai.md`. Hanya menambah, dengan tanggal.
4. Commit satu topik per commit, lalu `git push`.
5. Repo publik: jangan tulis IP host, ID pod/mesin, kunci, atau data pribadi.

## 3. Sumber catatan otomatis

Aplikasi YT-Motion mencatat setiap mesin GPU yang dihapus di tiga jalur (suara, 3D Blender, 3D WebGL), baik RunPod maupun Vast.ai:

- Berkas: `data/gpu-pelajaran/kejadian.jsonl` (satu baris per mesin: jalur, penyedia, GPU, harga, menit, biaya, video jadi, alasan ditutup, terbuang ya/tidak).
- Tampilan: menu GPU Cloud, panel "Kesalahan & pelajaran" (biaya terbuang, persennya, kebocoran terbesar per alasan, GPU yang paling sering gagal, biaya per video nyata).
- Agen membaca berkas itu (baca saja), lalu menulis penyebab dan pencegahan di bagian 4. Aplikasi tidak menulis ke repo ini sendiri.

Catatan lain di YT-Motion yang ikut dibaca: `data/teknik3d/bench/riwayat_pod.jsonl` (host Blender diuji), `data/suara-runpod/kinerja.json` dan `biaya.json` (suara), `data/webgl3d/biaya.json`, `data/vastai/biaya.jsonl`.

## 4. Catatan

| Tanggal | Sumber | Jalur | Kejadian | Biaya terbuang | Penyebab | Pencegahan | Status |
|---|---|---|---|---|---|---|---|
| 3-5 Des 2026 | YT-Motion, RunPod Secure | blender-cycles | RTX A5000 0 dari 7 host lolos uji; 7,7-49 bingkai/menit | ± beberapa sen per host | selalu Intel Xeon Gold 6342 (CPU pengumpan lemah) | tolak Xeon Gold 6342/6138/Cascade Lake sebelum memasang Blender | berlaku |
| 3-5 Des 2026 | YT-Motion, RunPod Secure | blender-cycles | RTX 4000 Ada / A4000 0 lolos | ± beberapa sen per host | EPYC Zen2 (7502/7352/7702) 65-78 bingkai/menit | tolak Zen2 untuk Blender; utamakan EPYC Zen3/Zen4 | berlaku |
| 4 Des 2026 | YT-Motion, RunPod | blender-cycles | menunggu stok sambil menguji host baru tiap 15 menit | ±$0,1/jam | host yang sama diuji ulang | host atau kombinasi GPU+CPU+jatah inti yang sudah ditolak dalam 24 jam ditolak tanpa uji ulang | berlaku |
| 4 Des 2026 | YT-Motion, RunPod | blender-cycles | jatah inti 5,1 ditolak; 6 proses tanpa MPS lambat | ± beberapa sen | jatah inti cgroup < 6-7 | cek jatah inti sebelum memasang Blender; bagus >= 10 | berlaku |
| 5 Des 2026 | YT-Motion, RunPod Community | blender-cycles | RTX 3090 dengan i7-11700F: uji tidak selesai, GPU 0% | ± harga uji | Blender jatuh ke CPU (PC rumahan) | `nvidia-smi` 0% 6 kali berturut-turut = hapus pod saat itu juga | berlaku |
| 5 Des 2026 | YT-Motion, RunPod Community | blender-cycles | host dicabut di tengah render | sebagian render | host Community bisa ditarik kapan saja | unduh tiap video begitu jadi; lanjutkan sisa di pod baru | berlaku |
| 5 Des 2026 | YT-Motion, RunPod Community | blender-cycles | koneksi putus saat disiapkan (RTX 4080 SUPER) | ± beberapa sen | host tidak stabil | host yang putus saat disiapkan ditolak dan diblokir 15 menit | berlaku |
| 5 Des 2026 | YT-Motion, RunPod | blender-cycles | batch 6 video $0,594; 4 host ditolak | $0,037 (Rp681) | host CPU lemah | saringan CPU sebelum pod dibuat; hitung terbuang di laporan | berlaku |
| 5 Des 2026 | YT-Motion, RunPod Secure | suara-tts | A40 berstok tetap ditolak "no longer any instances" | 0 | stok Secure per data center, bukan global | buat pod Secure di data center yang menyebut stok | berlaku |
| 5 Des 2026 | YT-Motion, RunPod Community | suara-tts | pasang sampai model siap 10 menit (uji ±5,5) | ±$0,02 per batch | jaringan Community lebih pelan dari uji | pakai menit pasang nyata (median 8 pod terakhir) untuk perkiraan, bukan angka uji | berlaku |
| 5 Des 2026 | YT-Motion, uji suara | suara-tts | pod uji tertinggal 55 menit | $0,52 (Rp9.568) | proses agen dibunuh (TaskStop / sesi tertutup) tanpa menjalankan `finally` | setelah uji atau dihentikan, selalu cek daftar pod/mesin dan hapus yang yatim; aplikasi menghapus yatim saat menyala | berlaku |
| 5 Des 2026 | YT-Motion, PC Windows | semua | kirim berkas ke pod gagal | 0 (menunda batch) | `tar` Git Bash membaca `C:/...` sebagai host jarak jauh | pakai `C:/Windows/System32/tar.exe` | berlaku |
| 5 Des 2026 | YT-Motion, RunPod | suara-tts | kunci API tanpa `billing:read` | 0 | tagihan resmi tidak bisa ditarik | hitung biaya dari lama mesin x harga; cocokkan dengan tagihan sesekali | berlaku |
| 5 Des 2026 | YT-Motion, uji WebGL | webgl-chrome | RTX A5000 2,4x durasi film, A4000 2,7x, RTX 3070 1,6x | 0 (uji) | render Chrome dibatasi CPU/clock; kartu kerja lebih lambat | WebGL: GeForce saja, GPU di atas kelas RTX 3070 tidak dibayar lebih | berlaku |
| 6 Des 2026 | YT-Motion, Vast.ai (katalog) | suara-tts | termurah per jam (RTX 4060 Ti $0,144/jam, tarif unduhan $0,0039/GB) Rp61/klip; mesin $0,257/jam tarif $0,001/GB Rp41/klip | ±Rp20/klip kalau memilih per jam | biaya pasang + tarif unduhan host lebih besar dari sewa kerja | urutkan Vast.ai dari biaya per video (pasang, waktu unduh, tarif unduhan); filter harga/bandwidth longgar | berlaku |
| 6 Des 2026 | YT-Motion, Vast.ai | semua | filter harga per jam ketat membuang mesin yang lebih murah per klip | tidak terukur | filter dipakai sebagai alat memilih | filter hanya untuk keselamatan (VRAM, CUDA, verified, negara); rumus per video yang memilih; hitung alasan gugur | berlaku |
| 6 Des 2026 | YT-Motion, Vast.ai | semua | host tidak terverifikasi berisiko gagal | - | host perorangan beragam | host terverifikasi wajib, tidak bisa dimatikan | berlaku |
| 6 Des 2026 | YT-Motion | semua | belum ada catatan otomatis per mesin gagal di suara dan WebGL | tidak terukur | biaya terbuang tidak terlihat per alasan | catat setiap mesin yang dihapus (`data/gpu-pelajaran/kejadian.jsonl`) dan tampilkan kebocoran terbesar | berlaku |
| 6 Des 2026 | YT-Motion, klon skills-gpu | semua | kiriman pelajaran otomatis pertama gagal: `git pull` "Cannot rebase onto multiple branches" | 0 (tertunda) | proses lain menjalankan `git fetch` di klon yang sama pada saat bersamaan, FETCH_HEAD rusak | pencatat otomatis menarik dengan `git fetch origin <cabang>` lalu `git rebase origin/<cabang>` (bukan `git pull`), coba ulang sekali; commit lokal yang belum terkirim dikirim putaran berikutnya; jangan menjalankan fetch berulang di klon yang dipakai pencatat | berlaku |

| 9 Des 2026 | YT-Motion, Vast.ai | blender-cycles | image runpod/base di mode ssh_direct: mesin RUNNING tapi port SSH menolak koneksi 15 menit (2 mesin) | ±$0,065 | sshd di dalam kontainer tidak hidup | onstart menyalakan sshd sendiri (mkdir /run/sshd; ssh-keygen -A; pgrep sshd || /usr/sbin/sshd); uji: SSH siap 1,4 menit | berlaku |
| 9 Des 2026 | YT-Motion, Vast.ai | blender-cycles | 1 dari 6 proses Blender mati out of memory saat keenamnya membangun adegan bersamaan (RTX 3060 12 GB; puncak VRAM 9 GB, rata 3,7 GB) | ±1/6 waktu render | puncak memori serentak saat mulai | proses dimulai bergiliran 15 detik, proses OOM langsung diantre lagi; VRAM minimal 8 GB | berlaku |
| 9 Des 2026 | YT-Motion, Vast.ai | blender-cycles | adegan pustaka 3D (HDRI, tekstur, model) di RTX 3060 + Ryzen 7 3700X (jatah 7,7 inti): CPU 98% (7,5 inti), GPU rata 35%, 43 bingkai/menit; 54 menit $0,080 per video | - | tiap bingkai menyusun ulang adegan di CPU (1,4 dtk) | Blender: GPU murah 8-12 GB cukup, pilih CPU generasi baru (Zen3+/Intel 12+), saring CPU lama; persistent data memangkas sinkron 3x (perlu uji bahan transparan di GPU) | berlaku |
| 9 Des 2026 | YT-Motion | blender-cycles | paket satu video 124 MB diunggah dari PC (aset Poly Haven) | waktu mesin menunggu unggahan | aset ikut di paket | mesin mengunduh aset sendiri dari dl.polyhaven.org (unduh_aset.json), paket PC tinggal berkas adegan | berlaku |
| 9 Des 2026 malam | YT-Motion, Vast.ai tawar | blender-cycles | harga nyata 36-43% di atas tawaran (RTX 5060 Ti tawar $0,0767, tagihan $0,104-0,110/jam) | ±$0,028/jam per mesin | min_bid hanya GPU; disk 60-80 GB ditagih di atasnya | hitung harga = tawaran + storage_total_cost; disk secukupnya (Blender 24-48 GB) | berlaku |
| 9 Des 2026 malam | YT-Motion, Vast.ai tawar | blender-cycles | tawaran murah di katalog palsu: RTX 5080 tercantum $0,0205, saat disewa $0,2748/jam; ask lain hilang (no_such_ask) dalam 1-2 menit | ±$0,05 | katalog tawaran cepat basi | baca harga nyata (dph_total instance) sesaat setelah sewa, lepas kalau jauh di atas perkiraan; siapkan 3 calon cadangan | berlaku |
| 9 Des 2026 malam | YT-Motion, Vast.ai tawar | blender-cycles | 2 dari 8 mesin tawar berhenti sendiri (EXITED): satu sebelum SSH, satu ±10 menit saat render | ±$0,05 | sewa interruptible diambil host/penawar lain | hasil tiap video langsung ke Drive, video sisa antre ke mesin lain | berlaku |
| 9 Des 2026 malam | YT-Motion, Vast.ai | blender-cycles | GPU mahal (4080S, 5080, 4090) tidak lebih cepat dari RTX 5060 Ti 16 GB; sampling GPU hanya 0,09 dari 0,64 dtk per bingkai | - | CPU = pembatas (sinkron adegan, atribut, BVH, peta HDRI) | standar mesin: Zen4/Zen5/Intel 12-14 >= 16 vCPU, VRAM 16 GB, RAM >= 32 GB, keandalan >= 99%; proses = floor((VRAM-1,5)/2,2); uji ber-OOM tidak dihitung | berlaku |
| 9 Des 2026 malam | YT-Motion | blender-cycles | keyframe latar HDRI/lampu membuat peta kepentingan HDRI dihitung ulang tiap bingkai (0,25 dtk CPU per bingkai) | ±16% waktu render | animasi dunia/lampu menandai berubah tiap bingkai walau nilainya tetap | lepas kurva dari animasi, evaluasi sendiri, tulis hanya kalau berubah (gambar identik) | berlaku |
| 9 Des 2026 malam | YT-Motion | blender-cycles | render GPU Cycles tidak bit-identik antar-run (beda maks 1/255) | - | GPU non-deterministik | bandingkan gambar dengan beda rata/maks piksel, bukan hash | berlaku |
| 10 Des 2026 | YT-Motion, Vast.ai tawar | llm-vllm (uji film) | GLM-5.3-Flash di 4x H200 NVL: vLLM gagal start "NVLink multicast mapping is unavailable" | ±/usr/bin/bash,5 (3 menit muat ulang) | jalur decode khusus GLM-5.3 butuh NVSwitch/multicast; H200 NVL hanya bridge NV6 | vLLM `--additional-config {"decode_backend":"stock"}` di mesin tanpa NVSwitch | berlaku |
| 10 Des 2026 | YT-Motion, Vast.ai tawar | llm-vllm (uji film) | model 328 GB dari Hugging Face tanpa token: 115-170 MB/dtk, 46 menit mesin 0,36/jam menunggu | ± (Rp147 rb) | unduhan HF tanpa login dibatasi; GPU besar menganggur saat unduh | model besar: simpan sekali (volume/Drive di host yang sama) atau unduh di mesin murah dulu; hitung menit unduh x harga sebelum memilih model | usul |
| 10 Des 2026 | YT-Motion, Vast.ai tawar | llm-vllm (uji film) | mesin 4x H200 tawar berhenti (EXITED) setelah ±2 jam, di tengah 8 permintaan berjalan; semua jawaban hilang | ± + uji tidak selesai | sewa interruptible kalah tawaran | uji/batch LLM yang butuh sesi panjang tanpa titik simpan: sewa on-demand, atau simpan hasil tiap permintaan dan lanjutkan di mesin lain | usul |
## 5. Pola kebocoran HPP (ringkasan untuk dibaca cepat)

1. **Host jelek yang sempat disewa.** Saring sebelum menyewa (CPU, jatah inti, verified, negara), bukan sesudah.
2. **Biaya pasang dan unduhan.** Kumpulkan banyak video per mesin; pilih host berinternet cepat dan bertarif unduhan rendah.
3. **Mesin yatim.** Selalu periksa daftar mesin sesudah batch atau uji yang dihentikan.
4. **Membayar kecepatan yang tidak terpakai.** Tiap jalur punya plafon (WebGL kelas RTX 3070, Blender dibatasi CPU).
5. **Perkiraan dari angka uji.** Ganti dengan angka nyata (median beberapa batch terakhir) begitu ada.
## 6. Pencatatan otomatis dan aturan kirim

Pemilik, 6 Des 2026: "semua nya wajib di tambahkan otomatis saat ada pembelajaran dan kesalahan serta larangannya, tanpa perlu gw update" dan "wajib download update agen dulu baru upload update an supaya tidak hilang data agen lainnya".

- Aplikasi YT-Motion menulis sendiri ke `pelajaran-otomatis/yt-motion.md` dua menit sesudah tiap mesin GPU dihapus (dan saat aplikasi menyala): larangan, kesalahan dan biaya terbuang, biaya per video nyata. Tanpa pemilik memperbarui.
- Urutan kirim otomatis: periksa klon (berkas lain sedang diubah atau sedang rebase = lewati putaran) -> `git pull --rebase` -> tulis berkas sendiri -> commit berkas itu saja -> `git push`; ditolak = tarik lagi lalu kirim lagi (3 kali). Tidak pernah `--force`, reset, atau stash. Gagal 3 kali berturut-turut = peringatan di dashboard.
- Larangan otomatis: GPU yang gagal 2 kali atau lebih di jalur dan penyedia yang sama tanpa pernah menghasilkan video.
- Agen lain yang mencatat otomatis: buat berkas sendiri di folder yang sama dengan pola yang sama. Agen yang menulis tangan: tetap di bagian 4 berkas ini, dengan aturan tarik dulu baru kirim.
- Studio Animasi AI menulis sendiri ke `pelajaran-otomatis/studio-animasi.md` sesudah tiap sesi GPU selesai (jalur `video-ai-comfyui` dan `lora-karakter`, RunPod dan Vast.ai): detik terukur per tahap, kecepatan dibanding RTX 3090, HPP GPU per klip, menit pasang, biaya sesi, kesalahan (host lambat, menipu, gagal pasang) dan larangan (host itu dilewati 7 hari). Urutan kirim sama: tarik dulu, tulis berkas sendiri, cek tidak ada baris terhapus, commit berkas itu saja, kirim; ditolak = tarik lagi (3 kali). Tanpa `--force`, reset, atau stash. Gagal = antre, dikirim di sesi berikutnya.
