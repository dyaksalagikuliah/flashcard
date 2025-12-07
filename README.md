# 🎴 Trainee Flashcard System

Sistem flashcard interaktif untuk mengingat trainee dengan fitur lengkap manajemen gambar.

---

## 📁 File Structure

```
flashcard/
├── trainee_flashcard.html          ⭐ Main application (GUNAKAN INI!)
├── trainee_flashcard_backup.html   💾 Backup original
├── trainee_image_manager.html      📸 Standalone image manager (optional)
├── images/                          📂 Folder untuk referensi gambar
├── PANDUAN_MANAGE_GAMBAR.md        📖 Panduan lengkap (Indonesia)
├── QUICK_GUIDE.md                  ⚡ Quick reference guide
├── README_IMAGE_UPLOAD.md          📝 Technical documentation
└── README.md                        📄 File ini
```

---

## 🚀 Quick Start

### 1️⃣ Buka Aplikasi
```
Double click: trainee_flashcard.html
```

### 2️⃣ Pilih Mode

**Mode Flashcard** (Default)
- Belajar menghafal trainee
- Flip kartu untuk lihat jawaban
- Filter by jurusan, angkatan, status

**Mode Manage Images**
- Upload gambar trainee
- Edit/delete gambar
- Swap gambar antar trainee
- Export/import data

### 3️⃣ Upload Gambar Trainee

1. Klik **"📋 Manage Images"**
2. Klik **"📸 Upload"** pada card trainee
3. Drag & drop atau browse file gambar
4. Klik **"💾 Simpan"**
5. **Export data** untuk backup!

---

## ✨ Fitur Utama

### 🎴 Flashcard Mode

- **3 Mode Belajar:**
  - 📸 **Foto** → Tebak nama dari foto
  - 🔢 **Nomor** → Tebak nama dari nomor trainee
  - 👤 **Nama** → Lihat info dari nama

- **Filter & Sort:**
  - Filter by jurusan (CS, DS, dll)
  - Filter by angkatan (B27, B28, B29)
  - Filter by status (Active/Inactive)
  - Shuffle mode untuk random

- **Keyboard Shortcuts:**
  - `SPACE` → Flip kartu
  - `←` → Previous card
  - `→` → Next card

### 📋 Manage Images Mode

- **Upload Gambar:**
  - Drag & drop support
  - Browse file support
  - Auto resize & compress
  - Format: JPG, PNG, GIF (max 5MB)

- **Edit Gambar:**
  - Replace gambar existing
  - Delete gambar individual
  - **Swap gambar** via drag & drop! 🔥

- **Search & Filter:**
  - Search by nama atau nomor
  - Filter by jurusan
  - Filter by angkatan

- **Data Management:**
  - Export data ke JSON
  - Import data dari JSON
  - Auto-save ke localStorage

- **Statistics:**
  - Total trainee
  - Jumlah dengan gambar
  - Jumlah belum ada gambar

---

## 📖 Documentation

### Untuk User

- **[QUICK_GUIDE.md](QUICK_GUIDE.md)** - Quick reference, mulai di sini!
- **[PANDUAN_MANAGE_GAMBAR.md](PANDUAN_MANAGE_GAMBAR.md)** - Panduan lengkap & troubleshooting

### Untuk Developer

- **[README_IMAGE_UPLOAD.md](README_IMAGE_UPLOAD.md)** - Technical details & integration guide

---

## 🎯 Use Cases

### Scenario 1: First Time Setup
```
1. Buka trainee_flashcard.html
2. Klik "Manage Images"
3. Upload gambar semua trainee
4. Export data (backup!)
5. Kembali ke Flashcard Mode
6. Mulai belajar!
```

### Scenario 2: Update Gambar
```
1. Buka trainee_flashcard.html
2. Klik "Manage Images"
3. Search trainee yang mau diupdate
4. Upload gambar baru
5. Export data (backup!)
```

### Scenario 3: Swap Gambar yang Salah
```
1. Buka trainee_flashcard.html
2. Klik "Manage Images"
3. Drag gambar dari trainee A
4. Drop ke trainee B
5. Done! Gambar sudah bertukar
6. Export data (backup!)
```

### Scenario 4: Belajar Menghafal
```
1. Buka trainee_flashcard.html
2. Pilih mode: Foto/Nomor/Nama
3. Set filter sesuai kebutuhan
4. Klik kartu atau tekan SPACE untuk flip
5. Gunakan arrow keys untuk navigasi
```

---

## 💾 Data Storage

### LocalStorage
- Data disimpan di browser localStorage
- Key: `traineeData`
- Otomatis tersimpan setiap ada perubahan
- Kapasitas: ~5-10MB (tergantung browser)

### Backup Strategy
```
Daily:   Export di akhir hari
Weekly:  Export & simpan di cloud
Before:  Export sebelum clear cache
```

### File Format (JSON)
```json
[
  {
    "id": 1,
    "noTrainee": "T003",
    "name": "Darrell Nicholas Tandean",
    "major": "Computer Science",
    "binusian": "B28",
    "status": "Active",
    "imageData": "data:image/png;base64,..."
  }
]
```

---

## 🔧 Technical Stack

- **Frontend:** HTML5, CSS3, JavaScript (ES6+)
- **Framework:** React 18 (via CDN)
- **Styling:** CSS Variables, Dark Theme
- **Storage:** Browser localStorage
- **Image:** Base64 encoding
- **Build:** No build required, pure HTML

---

## 🎨 Features Breakdown

### Component Architecture

```
App (Main)
├── Flashcard Mode
│   ├── Header
│   ├── Controls (Mode, Filters)
│   ├── Stats
│   ├── Flashcard (Flip animation)
│   ├── Navigation
│   └── Keyboard Hints
│
└── Manage Images Mode
    ├── Header & Stats
    ├── Controls (Search, Filters, Export/Import)
    ├── Grid of Cards
    │   ├── ManageImageCard
    │   │   ├── Image Preview
    │   │   ├── Trainee Info
    │   │   └── Actions (Upload, Delete)
    │   └── Drag & Drop Handler
    │
    └── Image Upload Modal
        ├── ImageDropzone
        ├── Preview
        └── Actions (Save, Delete, Cancel)
```

### State Management

```javascript
// View state
const [viewMode, setViewMode] = useState('flashcard');

// Data state
const [traineeData, setTraineeData] = useState(TRAINEE_DATA);

// Flashcard state
const [mode, setMode] = useState('photo');
const [currentIndex, setCurrentIndex] = useState(0);
const [isFlipped, setIsFlipped] = useState(false);

// Filter state
const [filterMajor, setFilterMajor] = useState('all');
const [filterBinusian, setFilterBinusian] = useState('all');
const [filterStatus, setFilterStatus] = useState('all');
const [shuffled, setShuffled] = useState(false);

// Manage images state
const [selectedTraineeForUpload, setSelectedTraineeForUpload] = useState(null);
const [draggedImage, setDraggedImage] = useState(null);
```

---

## 🐛 Troubleshooting

### Problem: Gambar hilang setelah refresh
**Solution:**
- Jangan gunakan incognito/private mode
- Check localStorage: `console.log(localStorage.getItem('traineeData'))`

### Problem: LocalStorage penuh
**Solution:**
```
1. Export data dulu (penting!)
2. F12 → Console → localStorage.clear()
3. Import data kembali
```

### Problem: Drag & drop tidak bekerja
**Solution:**
- Pastikan browser modern (Chrome, Firefox, Edge)
- Pastikan card source ada gambar
- Coba reload page

### Problem: Upload gambar gagal
**Solution:**
- Check ukuran file < 5MB
- Check format: JPG, PNG, atau GIF
- Kompres gambar terlebih dahulu

---

## ⚡ Performance Tips

### Upload Gambar
- Kompres gambar sebelum upload (gunakan TinyPNG)
- Ukuran ideal: 500x500px
- Format: JPG untuk foto, PNG untuk logo

### Data Management
- Export data setiap 20-30 upload
- Clear localStorage jika performa menurun
- Import kembali setelah clear

### Browser
- Gunakan Chrome/Firefox/Edge modern
- Clear cache secara berkala
- Jangan buka terlalu banyak tab

---

## 🔐 Security & Privacy

- **Data disimpan lokal** di browser Anda
- **Tidak ada server** - semua proses client-side
- **Tidak ada tracking** - 100% private
- **Backup manual** - Anda kontrol penuh data

---

## 🆕 Changelog

### Version 2.0 - Manage Images Update
- ✅ Added Manage Images mode
- ✅ Drag & drop upload gambar
- ✅ Swap images via drag & drop
- ✅ Delete individual images
- ✅ Search & filter in manage mode
- ✅ Export/Import data
- ✅ Auto-save to localStorage
- ✅ Statistics dashboard
- ✅ Responsive design
- ✅ Dark theme UI

### Version 1.0 - Initial Release
- ✅ Flashcard functionality
- ✅ Photo/Number/Name modes
- ✅ Filters & shuffle
- ✅ Keyboard navigation
- ✅ Flip animation

---

## 📞 Support

### Documentation
- `QUICK_GUIDE.md` - Quick start guide
- `PANDUAN_MANAGE_GAMBAR.md` - Detailed manual (ID)
- `README_IMAGE_UPLOAD.md` - Technical docs (EN)

### Files
- `trainee_flashcard.html` - Main app (use this!)
- `trainee_flashcard_backup.html` - Original backup
- `trainee_image_manager.html` - Standalone manager

### Tips
1. **Always export data** sebelum major changes
2. **Backup rutin** ke cloud storage
3. **Kompres gambar** sebelum upload
4. **Test di Flashcard Mode** setelah upload

---

## 🎓 Best Practices

### For Users
1. Upload gambar bertahap (10-20 per sesi)
2. Export data setelah selesai upload
3. Verifikasi gambar di Flashcard Mode
4. Gunakan search untuk cari trainee cepat
5. Manfaatkan filter untuk fokus belajar

### For Admins
1. Siapkan semua foto terlebih dahulu
2. Kompres semua foto sebelum upload
3. Naming convention: `noTrainee_name.jpg`
4. Upload di batch kecil
5. Export dan distribute file JSON ke users

---

## 🚀 Future Enhancements (Possible)

- [ ] Multi-select upload (upload banyak sekaligus)
- [ ] Auto crop & resize gambar
- [ ] Quiz mode dengan scoring
- [ ] Dark/Light theme toggle
- [ ] Print flashcards
- [ ] Share via QR code
- [ ] Backend integration (MySQL/Firebase)
- [ ] Mobile app version
- [ ] Spaced repetition algorithm

---

## 📄 License

Free to use for educational purposes.

---

## 👨‍💻 Credits

Developed with ❤️ for trainee learning

**Tech Stack:**
- React 18
- HTML5/CSS3
- JavaScript ES6+
- LocalStorage API
- FileReader API
- Drag & Drop API

---

## 🎉 Start Using!

```bash
# Simple start
Open trainee_flashcard.html in browser

# That's it! No installation needed.
```

**Happy Learning! 🎓**

---

*Last updated: 2024*
*Version: 2.0*
