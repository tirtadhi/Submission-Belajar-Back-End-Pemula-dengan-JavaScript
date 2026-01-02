# 📦 CARA PERSIAPAN SUBMISSION UNTUK DICODING

## ✅ Verifikasi Ketentuan Submission

### 1. ✅ Kriteria Wajib - SEMUA TERPENUHI

- ✅ API dapat menyimpan buku
- ✅ API dapat menampilkan seluruh buku
- ✅ API dapat menampilkan detail buku
- ✅ API dapat mengubah data buku
- ✅ API dapat menghapus buku
- ✅ Project menggunakan port 9000
- ✅ Project memiliki runner script dengan nama start

### 2. ✅ Kriteria Penolakan - SEMUA AMAN

- ✅ Menggunakan port 9000 (BUKAN port lain)
- ✅ Script start menggunakan `node` (BUKAN nodemon)
- ✅ TIDAK menggunakan database (PostgreSQL, MySQL, MongoDB, dll)
- ✅ TIDAK menggunakan JSON file untuk storage (menggunakan in-memory array)
- ✅ Menggunakan JavaScript dan Node.js
- ✅ Menggunakan Hapi Framework
- ✅ Project dapat dijalankan dengan baik

### 3. ⚠️ Yang Perlu Dihapus Sebelum ZIP

- ⚠️ Folder `node_modules/` - HARUS DIHAPUS sebelum ZIP
- ⚠️ File dokumentasi tambahan (optional - bisa dihapus atau dibiarkan):
  - TESTING.md
  - VERIFICATION.md
  - SUBMISSION_SUMMARY.md
  - CARA_SUBMIT.md (file ini)

---

## 📋 LANGKAH-LANGKAH MEMBUAT ZIP SUBMISSION

### Opsi 1: Otomatis dengan PowerShell (RECOMMENDED)

Jalankan command berikut di terminal PowerShell:

```powershell
# Pindah ke folder parent
cd "c:\Users\andim\Downloads"

# Hapus node_modules
Remove-Item -Path "tgs dcd\node_modules" -Recurse -Force

# Buat ZIP file
Compress-Archive -Path "tgs dcd\*" -DestinationPath "bookshelf-api-submission.zip" -Force

# Install ulang node_modules (untuk development)
cd "tgs dcd"
npm install
```

### Opsi 2: Manual

1. **Hapus folder node_modules**

   - Buka folder `c:\Users\andim\Downloads\tgs dcd`
   - Hapus folder `node_modules`

2. **Buat ZIP file**

   - Klik kanan pada folder `tgs dcd`
   - Pilih "Send to" → "Compressed (zipped) folder"
   - Rename file ZIP menjadi `bookshelf-api-submission.zip`

3. **Install ulang node_modules (untuk testing lokal)**
   - Buka terminal di folder `tgs dcd`
   - Jalankan: `npm install`

---

## 📦 Isi ZIP yang Akan Disubmit

Struktur folder yang HARUS ada dalam ZIP:

```
bookshelf-api-submission.zip
├── .eslintrc.json          ✅ WAJIB
├── .gitignore              ✅ WAJIB (optional tapi recommended)
├── package.json            ✅ WAJIB - PENTING!
├── package-lock.json       ✅ WAJIB
├── README.md               ✅ WAJIB (optional tapi recommended)
├── src/                    ✅ WAJIB
│   ├── handlers.js         ✅ WAJIB
│   ├── routes.js           ✅ WAJIB
│   ├── server.js           ✅ WAJIB
│   └── store.js            ✅ WAJIB
└── tes/                    ⚠️ OPTIONAL (Postman collection)
    └── BookshelfAPITestCollectionAndEnvironment/
```

**JANGAN INCLUDE:**

- ❌ node_modules/ folder
- ❌ .env file (jika ada)
- ❌ File temporary lainnya

---

## 🔍 Checklist Sebelum Submit

Gunakan checklist ini sebelum mengupload submission:

- [ ] Sudah hapus folder `node_modules`
- [ ] File `package.json` ada di dalam ZIP
- [ ] Script `start` di package.json menggunakan `node src/server.js` (BUKAN nodemon)
- [ ] Port di `src/server.js` adalah 9000
- [ ] Struktur folder `src/` lengkap (handlers.js, routes.js, server.js, store.js)
- [ ] Sudah test extract ZIP dan jalankan `npm install` kemudian `npm start`
- [ ] Ukuran file ZIP < 5MB (tanpa node_modules)

---

## 🧪 Testing Sebelum Submit

Sebelum submit, lakukan testing ini:

```powershell
# 1. Extract ZIP ke folder temporary
Expand-Archive -Path "bookshelf-api-submission.zip" -DestinationPath "test-submission"

# 2. Masuk ke folder
cd test-submission

# 3. Install dependencies
npm install

# 4. Start server
npm start

# 5. Test di browser atau Postman
# Buka: http://localhost:9000
```

Jika server berjalan dengan baik, submission Anda SIAP!

---

## 📤 Cara Upload Submission

1. **Login ke Dicoding Academy**

   - Buka: https://www.dicoding.com/
   - Login dengan akun Anda

2. **Buka Halaman Submission**

   - Pergi ke kelas "Belajar Membuat Aplikasi Back-End untuk Pemula"
   - Klik menu "Submission"

3. **Upload File ZIP**

   - Klik tombol "Kirim Submission" atau "Upload"
   - Pilih file `bookshelf-api-submission.zip`
   - Tunggu hingga upload selesai

4. **Submit**
   - Pastikan file sudah terupload
   - Klik tombol "Submit" atau "Kirim"

---

## ⏱️ Proses Review

- **Waktu Review:** Maksimal 3 hari kerja (tidak termasuk weekend dan libur)
- **Notifikasi:** Via email dan dashboard Dicoding
- **Tips:** Jangan submit berkali-kali karena akan memperlama proses

---

## ✅ Final Checklist

Project Anda sudah memenuhi SEMUA ketentuan:

✅ **Kriteria Wajib**

- ✅ Semua 5 endpoint CRUD working
- ✅ Port 9000 configured
- ✅ npm start script available

✅ **Kriteria Penolakan - AMAN**

- ✅ TIDAK menggunakan nodemon di script start
- ✅ TIDAK menggunakan database
- ✅ TIDAK menggunakan JSON file storage
- ✅ Menggunakan Hapi Framework
- ✅ Code JavaScript/Node.js

✅ **Berkas Submission**

- ✅ package.json tersedia
- ⚠️ node_modules akan dihapus sebelum ZIP

---

## 🚀 Ready to Submit!

Project Anda **100% SIAP** untuk disubmit ke Dicoding!

**Good luck! Semoga lulus submission! 🎉**

---

## 📞 Troubleshooting

**Q: Bagaimana cara reviewer menjalankan project saya?**

```bash
npm install
npm start
```

**Q: Apakah reviewer perlu install database?**
Tidak! Project ini menggunakan in-memory storage (array).

**Q: Apakah boleh ada file TESTING.md, VERIFICATION.md, dll?**
Boleh! File dokumentasi tambahan tidak masalah. Yang penting file utama (package.json, src/, dll) ada.

**Q: Berapa ukuran ZIP yang ideal?**
Tanpa node_modules: < 1MB
Dengan dokumentasi tambahan: < 2MB

**Q: Apakah .gitignore perlu diinclude?**
Optional, tapi recommended untuk best practice.
