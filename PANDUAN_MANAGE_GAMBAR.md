# 📸 Panduan Manage Gambar Trainee

## Fitur Baru yang Ditambahkan

File **trainee_flashcard.html** sekarang memiliki fitur lengkap untuk mengelola gambar trainee!

### ✨ Fitur Utama

1. **Mode Manage Images** - Halaman khusus untuk mengelola semua gambar trainee
2. **Drag & Drop Upload** - Upload gambar dengan cara drag and drop
3. **Swap Images** - Tukar gambar antar trainee dengan drag & drop
4. **Delete Images** - Hapus gambar individual
5. **Search & Filter** - Cari dan filter trainee
6. **Export/Import** - Backup dan restore data
7. **Auto Save** - Semua perubahan tersimpan otomatis di browser

---

## 🚀 Cara Menggunakan

### 1. Membuka Mode Manage Images

1. Buka file **trainee_flashcard.html** di browser
2. Di bagian controls, klik tombol **"📋 Manage Images"**
3. Anda akan melihat grid card semua trainee

![Mode Toggle](https://via.placeholder.com/800x100/0a0a0a/00ff88?text=Flashcard+Mode+|+Manage+Images)

### 2. Upload Gambar Trainee

#### Cara 1: Drag & Drop
1. Klik tombol **"📸 Upload"** pada card trainee
2. Modal akan terbuka
3. **Drag and drop** file gambar ke area upload (kotak dengan border putus-putus)
4. Preview gambar akan muncul
5. Klik **"💾 Simpan"**

#### Cara 2: Browse File
1. Klik tombol **"📸 Upload"** pada card trainee
2. Modal akan terbuka
3. **Klik** pada area upload
4. Pilih file gambar dari komputer
5. Preview gambar akan muncul
6. Klik **"💾 Simpan"**

**Format yang didukung:** JPG, PNG, GIF
**Ukuran maksimal:** 5MB per gambar

### 3. Menukar Gambar Antar Trainee

Fitur paling keren! Anda bisa menukar gambar jika ada yang salah upload.

**Langkah-langkah:**

1. Pastikan Anda di **Manage Images** mode
2. Cari trainee yang gambarnya mau ditukar (misal: Trainee A dan Trainee B)
3. **Klik dan tahan** gambar di card Trainee A
4. **Drag** ke card Trainee B
5. **Drop** (lepas mouse)
6. Gambar akan bertukar secara otomatis! ✨

**Catatan:**
- Hanya card yang sudah ada gambarnya yang bisa di-drag
- Card tanpa gambar tetap bisa menerima drop untuk swap

### 4. Hapus Gambar

1. Cari card trainee yang gambarnya mau dihapus
2. Klik tombol **"🗑️ Delete"**
3. Konfirmasi dengan klik **OK**
4. Gambar akan terhapus

### 5. Mencari Trainee

Di bagian atas Manage Images, ada search bar:

```
🔍 Cari trainee (nama atau nomor)...
```

Ketik nama atau nomor trainee untuk filter:
- Contoh: "Darrell" - akan tampil trainee bernama Darrell
- Contoh: "T003" - akan tampil trainee dengan nomor T003

### 6. Filter Trainee

Gunakan dropdown filter untuk:

- **Filter Jurusan**: Computer Science, Data Science, dll
- **Filter Angkatan**: B27, B28, B29, dll

Kombinasikan filter untuk hasil lebih spesifik!

### 7. Statistik

Di bagian atas, Anda bisa lihat:

- **Total Trainee**: Jumlah total trainee
- **📸 Dengan Gambar**: Berapa yang sudah upload gambar (badge hijau)
- **❌ Belum Ada Gambar**: Berapa yang belum upload (badge merah)

### 8. Export Data (Backup)

**Sangat disarankan untuk backup data secara rutin!**

1. Klik tombol **"💾 Export Data"**
2. File JSON akan ter-download
3. Simpan file ini di tempat aman

**Isi file:** Semua data trainee + gambar (dalam format Base64)

### 9. Import Data (Restore)

Untuk restore data dari backup:

1. Klik tombol **"📥 Import Data"**
2. Pilih file JSON yang sudah di-export sebelumnya
3. Data akan ter-restore, termasuk semua gambar
4. Halaman akan refresh otomatis

---

## 🎯 Tips & Tricks

### Tips Upload Gambar

1. **Ukuran Ideal**: 500x500px atau 1:1 aspect ratio
2. **Kompres Gambar**: Gunakan tools seperti TinyPNG untuk kompres gambar sebelum upload
3. **Format Terbaik**: JPG untuk foto, PNG untuk gambar dengan transparansi
4. **Rename File**: Beri nama file yang jelas (contoh: "darrell_trainee.jpg")

### Tips Organize Gambar

1. **Upload Bertahap**: Upload gambar sedikit-sedikit, jangan sekaligus
2. **Verifikasi**: Setelah upload, cek di Flashcard Mode apakah gambarnya sudah benar
3. **Backup Rutin**: Export data setiap selesai upload banyak gambar
4. **Swap Jika Salah**: Jangan delete dan upload ulang, gunakan fitur swap!

### Tips Performance

1. **Kompres Gambar**: Jaga ukuran total gambar < 5MB untuk performa optimal
2. **Clear Cache**: Jika lambat, export data → clear cache browser → import kembali
3. **Batch Upload**: Upload 10-20 gambar per sesi, lalu export sebagai checkpoint

---

## 🔧 Technical Details

### Penyimpanan Data

**LocalStorage Browser:**
- Semua data tersimpan di `localStorage` browser
- Key: `traineeData`
- Format: JSON dengan imageData sebagai Base64 string

**Kapasitas:**
- LocalStorage limit: ~5-10MB (tergantung browser)
- Dengan gambar 500x500px compressed: ~50-100 trainee
- Untuk lebih banyak trainee, pertimbangkan server backend

### Struktur Data

```json
{
  "id": 1,
  "noTrainee": "T003",
  "name": "Darrell Nicholas Tandean",
  "major": "Computer Science",
  "binusian": "B28",
  "status": "Active",
  "noWA": "",
  "image": "trainee_2.png",
  "imageData": "data:image/png;base64,iVBORw0KGg..."
}
```

### Drag & Drop Implementation

**Source Card (yang di-drag):**
```javascript
onDragStart={(e) => {
    setDraggedImage({ id: trainee.id, imageData: trainee.imageData });
    e.currentTarget.style.opacity = '0.5';
}}
```

**Target Card (yang menerima drop):**
```javascript
onDrop={(e) => {
    e.preventDefault();
    // Swap imageData antara source dan target
    swapImages(draggedImage.id, trainee.id);
}}
```

---

## ⚠️ Troubleshooting

### Gambar tidak tersimpan setelah refresh

**Penyebab:** Browser mode incognito/private
**Solusi:** Gunakan browser mode normal (bukan incognito)

### LocalStorage penuh

**Gejala:** Error saat upload gambar baru
**Solusi:**
1. Export data terlebih dahulu
2. Buka Console (F12) dan jalankan: `localStorage.clear()`
3. Import data kembali
4. Atau kompres gambar yang sudah ada

### Gambar tidak muncul di Flashcard Mode

**Penyebab:** ImageData tidak tersimpan dengan benar
**Solusi:**
1. Kembali ke Manage Images
2. Delete gambar yang bermasalah
3. Upload ulang dengan ukuran lebih kecil

### Drag & Drop tidak bekerja

**Penyebab:** Browser tidak support atau card tidak memiliki gambar
**Solusi:**
1. Pastikan menggunakan Chrome, Firefox, atau Edge modern
2. Pastikan card source sudah ada gambarnya
3. Pastikan tidak drag placeholder (card tanpa gambar)

### Import Data gagal

**Penyebab:** File JSON corrupt atau format salah
**Solusi:**
1. Cek file JSON dengan text editor, pastikan valid
2. Pastikan file JSON hasil export dari aplikasi yang sama
3. Jangan edit manual file JSON

---

## 📋 Workflow Recommended

### Untuk Upload Gambar Pertama Kali

1. ✅ Siapkan semua foto trainee di folder
2. ✅ Kompres semua foto (optional tapi disarankan)
3. ✅ Buka trainee_flashcard.html
4. ✅ Klik "Manage Images"
5. ✅ Upload foto satu per satu atau beberapa sekaligus
6. ✅ **Export data** setelah selesai
7. ✅ Test di Flashcard Mode

### Untuk Update Gambar

1. ✅ Buka "Manage Images"
2. ✅ Cari trainee yang mau diupdate
3. ✅ Klik "Upload" untuk replace gambar
4. ✅ **Export data** setelah selesai

### Untuk Menukar Gambar yang Salah

1. ✅ Buka "Manage Images"
2. ✅ Identifikasi 2 trainee yang gambarnya tertukar
3. ✅ Drag gambar dari card pertama
4. ✅ Drop ke card kedua
5. ✅ Gambar akan swap otomatis
6. ✅ **Export data** setelah selesai

---

## 🎨 Customization

### Mengubah Ukuran Maksimal Upload

Edit di line ~990:

```javascript
// Validasi ukuran (max 5MB)
if (file.size > 5 * 1024 * 1024) {
    alert('Ukuran gambar maksimal 5MB!');
    return;
}
```

Ubah `5` menjadi angka lain (dalam MB).

### Mengubah Format yang Diterima

Edit di line ~983:

```javascript
// Validasi file
if (!file.type.startsWith('image/')) {
    alert('File harus berupa gambar!');
    return;
}
```

Untuk lebih spesifik:

```javascript
const allowedTypes = ['image/jpeg', 'image/png', 'image/gif'];
if (!allowedTypes.includes(file.type)) {
    alert('Hanya JPG, PNG, dan GIF yang diperbolehkan!');
    return;
}
```

---

## 🔐 Backup Strategy

### Backup Harian
Jika Anda upload gambar setiap hari:
- Export data di akhir hari
- Simpan dengan nama: `trainee_backup_2024_01_15.json`

### Backup Mingguan
- Export data setiap akhir minggu
- Simpan di cloud storage (Google Drive, Dropbox, dll)

### Backup Sebelum Clear Cache
- **SELALU** export data sebelum clear cache browser
- Save file di multiple lokasi (local + cloud)

---

## 🆘 Support

Jika mengalami masalah:

1. **Export data** terlebih dahulu (jaga-jaga)
2. Cek bagian Troubleshooting di atas
3. Cek Console browser (F12) untuk error message
4. Buat backup file trainee_flashcard.html yang asli

---

## 📝 Changelog

### Version 2.0 (Latest)
- ✅ Added Manage Images mode
- ✅ Drag & drop upload
- ✅ Swap images via drag & drop
- ✅ Delete individual images
- ✅ Search & filter trainees
- ✅ Export/Import functionality
- ✅ Auto-save to localStorage
- ✅ Statistics dashboard

### Version 1.0 (Original)
- Basic flashcard functionality
- Photo/Number/Name modes
- Filters by major, binusian, status

---

**Selamat mengelola gambar trainee! 🎉**

Jika ada pertanyaan atau butuh fitur tambahan, silakan hubungi developer!
