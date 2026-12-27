# Perpustakaan Sekolah — Tampilan Siswa & Guru

![Dashboard siswa](docs/img/siswa.png)

Halaman untuk siswa dan guru: masuk dengan nomor anggota dan password, lanjut membaca, kategori, buku trending, riwayat bacaan, dan perpustakaan digital. Tema cerah/gelap.
Repositori ini **hanya tampilan**. Data dan kode server ada di proyek Apps Script (repositori petugas / `Code.gs` + `Api.gs`).

## Pemasangan
1. Pastikan Web App Apps Script sudah di-deploy dengan **Who has access: Anyone**.
2. Edit `docs/config.js`, isi `window.PERPUS_API` dengan URL Web App (`.../exec`).
3. GitHub: **Settings > Pages > Deploy from a branch > main / docs > Save**.
4. Alamat: `https://USERNAME.github.io/NAMA-REPO/`

Siswa/guru masuk dengan Nomor Anggota (mis. `AG-0001`) atau No. Induk + password. Pertama kali mereka membuat password sendiri (diverifikasi No. Induk di sheet `Anggota`); jika lupa, petugas mereset.

## Keamanan
Repositori ini tidak berisi kode petugas atau kata sandi. Halaman ini hanya bisa memanggil fungsi siswa; fitur petugas ditolak server tanpa kode akses.
