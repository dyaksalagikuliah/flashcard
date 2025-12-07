# 📸 Quick Guide - Manage Gambar Trainee

## 🚀 Quick Start

### 1. Buka Mode Manage
- Buka `trainee_flashcard.html` di browser
- Klik tombol **"📋 Manage Images"**

### 2. Upload Gambar
- Klik **"📸 Upload"** pada card trainee
- **Drag & drop** gambar ATAU klik area upload untuk browse
- Klik **"💾 Simpan"**

### 3. Tukar Gambar
- **Drag** gambar dari card A
- **Drop** ke card B
- Gambar akan swap otomatis! ✨

### 4. Hapus Gambar
- Klik **"🗑️ Delete"** pada card
- Konfirmasi OK

---

## 🎯 Fitur Utama

| Fitur | Cara Pakai |
|-------|------------|
| 📤 **Upload** | Klik "Upload" → Drag/Browse gambar → Simpan |
| 🔄 **Swap** | Drag gambar dari card A → Drop ke card B |
| 🗑️ **Delete** | Klik "Delete" → Konfirmasi |
| 🔍 **Search** | Ketik nama/nomor di search bar |
| 🎛️ **Filter** | Pilih jurusan/angkatan dari dropdown |
| 💾 **Export** | Klik "Export Data" → Save JSON |
| 📥 **Import** | Klik "Import Data" → Pilih JSON file |

---

## ⚡ Keyboard Shortcuts

Di **Flashcard Mode**:
- `SPACE` - Flip kartu
- `←` / `→` - Navigasi previous/next

---

## 💡 Tips

### Upload Gambar
- **Format:** JPG, PNG, GIF
- **Ukuran:** Max 5MB
- **Ideal:** 500x500px, 1:1 ratio
- **Kompres:** Gunakan TinyPNG sebelum upload

### Swap Gambar
- Hanya bisa drag card yang sudah ada gambar
- Lebih cepat dari delete + upload ulang
- Auto-save setelah swap

### Backup Data
- **Export** setelah upload banyak gambar
- Simpan JSON di cloud storage
- **Export** sebelum clear cache browser

---

## ⚠️ Troubleshooting

| Problem | Solution |
|---------|----------|
| Gambar hilang setelah refresh | Jangan pakai incognito mode |
| LocalStorage penuh | Export data → Clear localStorage → Import |
| Drag tidak bekerja | Pastikan card ada gambar & browser modern |
| Import gagal | Pastikan file JSON valid dari export |

---

## 📊 Statistik

Di bagian atas Manage Images:
- **Total Trainee** - Jumlah total
- **📸 Dengan Gambar** - Badge hijau
- **❌ Belum Ada Gambar** - Badge merah

---

## 🔄 Workflow

### First Time Upload
1. Prepare photos → Compress
2. Open "Manage Images"
3. Upload one by one
4. **Export data** (backup!)
5. Test in Flashcard Mode

### Update/Fix Images
1. Open "Manage Images"
2. Search trainee
3. Upload new OR drag to swap
4. **Export data**

---

## 💾 Files

- `trainee_flashcard.html` - Main application
- `trainee_flashcard_backup.html` - Original backup
- `trainee_image_manager.html` - Standalone manager (optional)
- `images/` - Reference folder
- `PANDUAN_MANAGE_GAMBAR.md` - Full documentation
- `QUICK_GUIDE.md` - This file

---

## 🎨 Interface

```
┌─────────────────────────────────────────┐
│  TRAINEE FLASHCARD                      │
│                                         │
│  [Flashcard Mode] [📋 Manage Images]   │
├─────────────────────────────────────────┤
│                                         │
│  Total: 50 | 📸 30 | ❌ 20             │
│                                         │
│  🔍 Search...   [Jurusan▼] [Angkatan▼] │
│                                         │
│  ┌────┐ ┌────┐ ┌────┐ ┌────┐          │
│  │ 📷 │ │ 📷 │ │ 👤 │ │ 📷 │          │
│  │Name│ │Name│ │Name│ │Name│          │
│  │📸  │ │📸  │ │📸  │ │🗑️  │          │
│  └────┘ └────┘ └────┘ └────┘          │
│                                         │
│  💾 Export Data  📥 Import Data        │
└─────────────────────────────────────────┘
```

---

**Need help? Check `PANDUAN_MANAGE_GAMBAR.md` for detailed guide!**
