# Memasang fitur baca nota

Cukup sekali, sekitar 10 menit, paling mudah lewat laptop. Server Kas Keluarga yang lama tidak diubah.

1. **Buat kunci pembaca nota.** Buka https://aistudio.google.com/apikey, masuk dengan akun Google, lalu buat kunci API. Simpan kuncinya untuk langkah 3. Paket gratis (Free Tier) sudah cukup, tidak perlu mengisi pembayaran. Jangan menaruh kunci ini di GitHub karena repositorinya publik.
2. **Buat proyek Apps Script baru.** Buka https://script.google.com/create dengan akun pemilik Google Sheet keuangan. Hapus isi yang ada, tempel seluruh isi [server/Nota.gs](server/Nota.gs), lalu simpan.
3. **Isi Properti Skrip.** Buka Setelan Proyek (ikon roda gigi), cari Properti Skrip, lalu tambahkan:

   | Properti | Isi |
   | --- | --- |
   | `GEMINI_KEY` | kunci dari langkah 1 |
   | `SPREADSHEET_ID` | bagian alamat Google Sheet di antara `/d/` dan `/edit` |
   | `EMAILS` | email yang boleh memakai, dipisah koma |
   | `CLIENT_ID` | `clientId` yang ada di `config.js` |

4. **Beri izin dan periksa.** Kembali ke Editor, pilih fungsi `periksaPemasangan`, klik Jalankan, lalu setujui izinnya. Google akan menampilkan peringatan bahwa aplikasi belum diverifikasi karena skrip ini buatan sendiri. Pilih Lanjutan, lalu lanjutkan. Bila log menulis "Pemasangan benar", tab `Database Harga` sudah ada di Google Sheet.
5. **Terbitkan.** Klik Terapkan > Deployment baru > Aplikasi web. Jalankan sebagai: Saya. Yang memiliki akses: Siapa saja. Salin alamat yang berakhiran `/exec`. Server tetap menolak email di luar daftar `EMAILS`.
6. **Hubungkan.** Tempel alamat itu di `notaUrl` pada `config.js`.

## Gratis atau berbayar

Di paket gratis, isi nota boleh dipakai Google untuk meningkatkan produknya. Jatah hariannya terbatas. Skrip mendahulukan model ringan yang cepat dan jatahnya lebih banyak, lalu meminta model yang lebih teliti membaca ulang bila jumlah harga tidak cocok dengan total. Selain itu, pencatatan tanpa nota selalu bisa dipakai.

Untuk pindah ke berbayar, buka https://aistudio.google.com/apikey, klik Set up billing di baris proyek kuncinya, lalu isi saldo (minimal 5 dolar AS). Kunci, skrip, dan aplikasi tidak perlu diubah.

## Bila ada masalah

- Bila `periksaPemasangan` gagal dan log menyebut `FREE_TIER_VERIFICATION_REQUIRED`, Google meminta akun diverifikasi dulu. Selesaikan verifikasinya di Google AI Studio, lalu jalankan lagi.
- Penyebab kegagalan tercatat di menu Eksekusi pada proyek Apps Script.
- Setelah mengubah kode skrip: Terapkan > Kelola deployment > Edit > Versi baru. Mengubah Properti Skrip tidak perlu menerbitkan ulang.
- Untuk mengganti model pembaca, isi properti `MODEL`, misalnya `gemini-3.5-flash-lite,gemini-3.8-flash`. Model dicoba berurutan bila yang pertama sibuk, terlalu lama, atau jatahnya habis.
