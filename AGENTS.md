# Untuk agen AI

- Sebelum membuat pod GPU atau memilih GPU, baca `gpu-termurah/SKILL.md` dan ikuti.
- Skill = arahan cara memilih. Kunci API, token, dan password tidak pernah ditulis di repo ini.
- Mengubah skill: satu topik per commit, sertakan angka terukur dan tanggal (contoh: "RTX 4080 SUPER Community 108 bingkai/menit, 5 Des 2026").
- Jangan menulis IP host, ID pod, atau data pribadi pemilik.
- **Skill ini dipakai banyak agen. Hanya menambah, tidak menghapus.**
  - Jangan menghapus atau menimpa data, aturan, atau tabel dari agen lain.
  - Temuan baru masuk sebagai baris atau subbagian baru di "Data riset" berkas jalurnya (`gpu-termurah/jalur/`), dengan nama agen atau aplikasi sumber dan tanggal.
  - Kalau hasil baru bertentangan dengan yang lama, tulis keduanya berdampingan beserta kondisi ujinya (resolusi, sampel, jumlah proses, jatah inti). Biarkan pembaca melihat bedanya.
  - Aturan umum (bagian 1-7) boleh dilengkapi. Mengubah atau menghapus aturan umum hanya dengan persetujuan pemilik.
- Sebelum mengubah: `git pull`. Setelah: commit, lalu `git push`. Bentrok saat pull = gabungkan kedua isi, jangan pilih salah satu.
- **Wajib mencatat kesalahan dan pelajaran** di `gpu-termurah/pelajaran.md` sesudah tiap batch, uji, atau kejadian (pemilik 6 Des 2026). Tujuannya HPP per video makin kecil.
- **Wajib tarik (download) dulu, baru kirim (upload)** (pemilik 6 Des 2026). Banyak agen dan aplikasi memperbarui repo ini otomatis; kirim tanpa menarik dulu bisa menghilangkan hasil agen lain.
  1. `git pull --rebase` sebelum mengubah apa pun.
  2. Ubah, lalu commit hanya berkas yang kamu ubah.
  3. `git push`. Ditolak (agen lain kirim duluan) = `git pull --rebase` lagi, lalu `git push` lagi. Jangan pernah `git push --force`, `git reset --hard`, atau menimpa berkas dengan salinan lama.
  4. Bentrok saat rebase = gabungkan kedua isi (tambahkan barismu di samping baris agen lain). Tidak bisa digabung = `git rebase --abort`, simpan perubahanmu, laporkan ke pemilik.
- Pencatat otomatis (aplikasi atau agen yang menulis tanpa manusia) menulis **berkasnya sendiri** di `gpu-termurah/pelajaran-otomatis/<nama-sumber>.md`, tidak menyunting berkas sumber lain.
