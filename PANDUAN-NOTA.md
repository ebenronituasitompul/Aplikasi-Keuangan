# Memasang fitur baca nota

Cukup sekali, sekitar 15 menit, paling mudah lewat laptop. Server Kas Keluarga yang lama tidak diubah.

1. **Buat kunci pembaca nota.** Buka https://aistudio.google.com/apikey, masuk dengan akun Google, lalu buat kunci API. Simpan kuncinya untuk langkah 4. Jangan menaruh kunci ini di GitHub karena repositorinya publik.
2. **Aktifkan paket berbayar.** Di halaman yang sama, pada kolom Billing Tier di baris proyek kunci tadi, klik Set up billing. Pilih negara, isi data pembayaran, lalu isi saldo awal (minimal 5 dolar AS). Pastikan kolom Billing Tier tidak lagi bertuliskan Free Tier, karena di paket gratis isi nota boleh dipakai Google untuk meningkatkan produknya. Batas belanja bulanan bisa diatur di halaman Spend. Isi ulang otomatis tidak wajib. Bila saldo habis, aplikasi akan memberi tahu dan pencatatan tanpa nota tetap jalan.
3. **Buat proyek Apps Script baru.** Buka https://script.google.com/create dengan akun pemilik Google Sheet keuangan. Hapus isi yang ada, tempel seluruh isi [server/Nota.gs](server/Nota.gs), lalu simpan.
4. **Isi Properti Skrip.** Buka Setelan Proyek (ikon roda gigi), cari Properti Skrip, lalu tambahkan:

   | Properti | Isi |
   | --- | --- |
   | `GEMINI_KEY` | kunci dari langkah 1 |
   | `SPREADSHEET_ID` | bagian alamat Google Sheet di antara `/d/` dan `/edit` |
   | `EMAILS` | email yang boleh memakai, dipisah koma |
   | `CLIENT_ID` | `clientId` yang ada di `config.js` |

5. **Beri izin dan periksa.** Kembali ke Editor, pilih fungsi `periksaPemasangan`, klik Jalankan, lalu setujui izinnya. Google akan menampilkan peringatan bahwa aplikasi belum diverifikasi karena skrip ini buatan sendiri. Pilih Lanjutan, lalu lanjutkan. Bila log menulis "Pemasangan benar", tab `Database Harga` sudah ada di Google Sheet.
6. **Terbitkan.** Klik Terapkan > Deployment baru > Aplikasi web. Jalankan sebagai: Saya. Yang memiliki akses: Siapa saja. Salin alamat yang berakhiran `/exec`. Server tetap menolak email di luar daftar `EMAILS`.
7. **Hubungkan.** Tempel alamat itu di `notaUrl` pada `config.js`.

## Bila ada masalah

- Penyebab kegagalan tercatat di menu Eksekusi pada proyek Apps Script.
- Setelah mengubah kode skrip: Terapkan > Kelola deployment > Edit > Versi baru. Mengubah Properti Skrip tidak perlu menerbitkan ulang.
- Untuk mengganti model pembaca, isi properti `MODEL`, misalnya `gemini-3.8-flash,gemini-3.5-flash-lite`. Model dicoba berurutan bila yang pertama sibuk atau jatahnya habis.
