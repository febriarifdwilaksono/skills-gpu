# Vast.ai: memilih mesin termurah per hasil

Ditambahkan YT-Motion, 6 Des 2026, atas permintaan pemilik. Vast.ai = penyedia GPU kedua di samping RunPod. Mesinnya milik perorangan dan pusat data kecil di banyak negara, jadi filternya beda dengan RunPod.

## 1. Prinsip: yang menentukan HPP biaya pasang, bukan harga per jam

Kata pemilik (6 Des 2026): "yang paling menentukan HPP bukan harga per jam, tapi biaya pasang, terutama tarif unduhan host. Mesin $0,16/jam bisa lebih mahal per klip daripada mesin $0,32/jam."

Sebabnya:

- Vast.ai menagih unduhan per GB (`inet_down_cost`). RunPod tidak.
- Tiap batch mengunduh paket dan model. Waktu unduh dan waktu pasang ikut dibayar dengan harga per jam.

Jadi:

- Urutkan dari **biaya per video jadi**, bukan dari harga per jam.
- Filter harga per jam, internet, dan bandwidth **dibuat longgar**, supaya mesin yang mahal per jam tapi murah per klip tidak gugur sebelum dihitung.
- Rumus per video yang memilih.

## 2. Rumus per video (semua jalur)

```
menit_unduh   = unduhGB * 8000 / internet_host_Mbps / 60
menit_pasang  = pasang_jalur + menit_unduh
menit_mesin   = menit_pasang + kerja_per_video * isi_batch
biaya_batch   = harga_per_jam * menit_mesin / 60 + unduhGB * tarif_unduhan_per_GB
per_video     = biaya_batch / isi_batch
skor          = per_video * (1 + 2 * (1 - keandalan))
```

- `harga_per_jam` = `dph_total` Vast, sudah termasuk disk sebesar `allocated_storage`.
- Denda keandalan: tiap 1% peluang host putus menambah 2%, karena host gagal = biaya pasang terbuang. Host 98% andal setara 4% lebih mahal dari host 100% di harga yang sama.
- Urut `skor` dari kecil. Skor sama: tidak perlu aturan lain.
- Pembanding RunPod memakai rumus yang sama dengan tarif unduhan 0, internet 1.000 Mb/s, CPU 10 inti.

Angka per jalur (`pasang_jalur`, `unduhGB`, `kerja_per_video`, isi batch): lihat subbagian "Vast.ai" di berkas jalur masing-masing.

| Jalur | Berkas | pasang (menit, tanpa unduhan) | unduhGB | disk GB | kerja per video |
|---|---|---|---|---|---|
| suara | `jalur/suara-tts.md` | 5 | 14 | 60 | `menit_narasi * 7,5 / min(TF, 90)` |
| 3D Blender | `jalur/blender-cycles.md` | 6 | 3 | 80 | `3171 / (100 * min(1, TF/12) * min(1, inti/10))` |
| 3D WebGL | `jalur/webgl-chrome.md` | 4 | 2 | 20 | `menit_film * 1,6 * 20,3 / min(TF, 22)` |

TF = TFLOPS FP32 pabrik dari tabel kartu YT-Motion (`server/gpujalur.mjs`, `KARTU`).

## 3. Filter (bawaan YT-Motion, 6 Des 2026)

**Host terverifikasi selalu wajib** (`verified: {eq: true}`). Tidak bisa dimatikan pemilik maupun agen.

| Filter | suara | 3D Blender | 3D WebGL | Kenapa |
|---|---|---|---|---|
| Harga maks ($/jam, termasuk disk) | 0,6 | 0,5 | 0,4 | longgar; per video yang memilih |
| VRAM min (GB) | 16 | 16 | 8 | kebutuhan model / adegan |
| CPU min (inti efektif) | 6 | 8 | 8 | inti yang diberikan ke mesin, bukan total host |
| Isi batch untuk perkiraan | 30 | 10 | 10 | waktu pasang dibagi sebanyak ini |
| Menit per video | 1,2 narasi | - | 1 film | untuk kerja per video |
| Keandalan min (`reliability2`) | 0,98 | 0,98 | 0,98 | di bawahnya sering putus di tengah batch |
| Internet unduh min (Mb/s) | 300 | 200 | 200 | longgar; waktu unduh sudah masuk rumus |
| Tarif unduhan maks ($/GB) | 0,05 | 0,05 | 0,05 | longgar; tarif sudah masuk rumus |
| CUDA min (`cuda_max_good`) | 12,8 | 13,0 | 12,0 | versi paket |
| Driver NVIDIA min | bebas | 580 | bebas | Blender 5.x |
| Mesin tersedia min (jam, `duration`) | 3 | 8 | 3 | host yang segera ditarik dilewati |
| Negara ditolak | CN | CN | CN | unduhan GitHub/HuggingFace lambat atau terblokir |
| Kelas GPU | GeForce, kerja, pusat (Ampere ke atas, `compute_cap >= 800`) | GeForce, kerja | GeForce | sesuai jalur |
| Lainnya | - | tolak RTX PRO 4000 Blackwell (lambat di Blender) | - | |

Selalu juga: `rentable`, `rented: false`, `num_gpus: 1`, `direct_port_count >= 1`, `disk_space >= disk jalur`, `type: ondemand`.

Saringan sebelum dihitung gampang terlalu ketat. Hitung dan tampilkan alasan tiap mesin gugur (contoh: "9 GPU tidak dikenal / laptop", "4 negara CN ditolak").

## 4. Pilihan manual

- Tampilkan 30 mesin siap teratas, urut per video termurah, dengan harga per jam, per batch, menit mesin (termasuk pasang), keandalan, internet, tarif unduhan, CPU, dan lokasi.
- Pemilik boleh memilih satu mesin per jalur ("Pakai ini"). Saat batch menyewa, mesin itu dicoba dulu kalau masih siap dan lolos filter.
- Kalau sudah disewa orang: kembali ke termurah otomatis, dan catat di log. Pilihan tetap tersimpan sampai pemilik menekan "Kembali otomatis".

## 5. API Vast.ai (docs.vast.ai, dicek 6 Des 2026)

- Basis `https://console.vast.ai/api/v0`, header `Authorization: Bearer <kunci>`. Jangan pernah mencetak kunci.
- Cari: `POST /bundles/` dengan objek filter (operator `eq`/`gte`/`lte`/`in`), `order: [["dph_total","asc"]]`, `limit`. Tanpa kunci pun bisa dibaca.
- Sewa: `PUT /asks/{id}/` dengan `{client_id:"me", image, disk, label, runtype:"ssh_direct", onstart, env, cancel_unavail:true}`. `new_contract` = nomor mesin.
- Status: `GET /instances/{id}/`. SSH: `ports["22/tcp"][0].HostPort` di `public_ipaddr`, cadangan `ssh_host`/`ssh_port`.
- Kunci SSH: `POST /instances/{id}/ssh/` dan juga tulis lewat `onstart` (salah satu cukup).
- Hapus: `DELETE /instances/{id}/`. Disk tetap ditagih saat mesin berhenti, jadi **selalu hapus, jangan hentikan.**
- Saldo: `GET /users/current` (`balance`). Saldo prabayar; di bawah $2 mesin bisa berhenti di tengah batch.
- Satuan: `gpu_ram` MB, `inet_down` Mb/s, `inet_down_cost` $/GB, `duration` detik, `storage_cost` $/GB/bulan.
- Nama GPU gaya Vast: `RTX 4070S Ti` = RTX 4070 Ti SUPER, `RTX 4080S` = RTX 4080 SUPER, `RTX 4500Ada` = RTX 4500 Ada.

## 6. Setelah batch

- Mesin yang tercatat tapi tidak dipakai batch mana pun (aplikasi tertutup di tengah batch) dihapus saat aplikasi menyala.
- Laporkan biaya seperti `SKILL.md` bagian 6. Tagihan unduhan terpisah dan terlihat di cloud.vast.ai > Billing.

## 7. Contoh katalog nyata (YT-Motion, 6 Des 2026, katalog publik)

| Jalur | Termurah per jam | Per video | Pilihan rumus | Per video |
|---|---|---|---|---|
| suara (30 klip) | RTX 4060 Ti $0,144/jam, tarif $0,0039/GB | $0,0033 (Rp61) | RTX 4080S $0,257/jam, tarif $0,001/GB | $0,0022 (Rp41) |
| 3D Blender (10 video) | RTX 5060 Ti $0,142/jam | $0,096 (Rp1.763) | sama | $0,096 |
| 3D WebGL (10 video) | RTX 3060 $0,072/jam | $0,0044 (Rp81) | RTX 3070 $0,091/jam | $0,0036 (Rp67) |

Suara memperlihatkan prinsip bagian 1: mesin hampir 2x lebih mahal per jam ternyata 33% lebih murah per klip.

## Rujukan implementasi

YT-Motion `server/vastai.mjs`:

- `JALUR`, `BAWAAN`: angka di atas.
- `perkiraan`: rumus per video.
- `nilai`: alasan gugur.
- `rekomendasi`: urutan skor.
- `sewa`, `aturManual`, `urutManual`: sewa dan pilihan manual.

Tampilan: `public/js/gpucloud.mjs` (menu GPU Cloud, tab Vast.ai).
