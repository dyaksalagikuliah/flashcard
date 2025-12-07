# Trainee Image Upload - Panduan Penggunaan

## Fitur yang Telah Ditambahkan

### 1. Drag & Drop Upload Gambar
- Upload gambar dengan drag and drop
- Atau klik area upload untuk memilih file
- Support format: JPG, PNG, GIF
- Ukuran maksimal: 5MB

### 2. File yang Dibuat

#### `trainee_image_manager.html`
File standalone untuk mengelola foto trainee dengan fitur:
- Upload gambar via drag & drop
- Preview gambar real-time
- Edit/hapus gambar trainee
- Pencarian trainee
- Export/Import data (JSON)
- Penyimpanan otomatis ke localStorage

#### `images/` (folder)
Folder untuk referensi. Karena ini adalah aplikasi browser, gambar disimpan sebagai Base64 di localStorage.

## Cara Menggunakan

### Opsi 1: Menggunakan Image Manager (Standalone)

1. Buka file `trainee_image_manager.html` di browser
2. Anda akan melihat grid semua trainee
3. Klik tombol "Upload Foto" pada card trainee
4. Drag & drop gambar atau klik untuk memilih file
5. Klik "Simpan" untuk menyimpan gambar
6. Gambar akan tersimpan otomatis di localStorage

### Opsi 2: Integrasi ke trainee_flashcard.html

Untuk mengintegrasikan fitur upload ke file flashcard yang sudah ada, tambahkan komponen berikut:

```javascript
// 1. Tambahkan komponen ImageDropzone (copy dari trainee_image_manager.html)

// 2. Tambahkan state untuk upload modal
const [uploadModalOpen, setUploadModalOpen] = useState(false);
const [selectedTrainee, setSelectedTrainee] = useState(null);

// 3. Tambahkan tombol upload di card trainee Anda
<button onClick={() => {
    setSelectedTrainee(trainee);
    setUploadModalOpen(true);
}}>
    Upload Foto
</button>

// 4. Tambahkan modal upload
{uploadModalOpen && (
    <ImageUploadModal
        trainee={selectedTrainee}
        onClose={() => setUploadModalOpen(false)}
        onSave={handleSaveImage}
    />
)}
```

## Penyimpanan Data

### Metode 1: LocalStorage (Browser)
Gambar disimpan sebagai Base64 string di localStorage browser.

**Kelebihan:**
- Tidak perlu server
- Langsung bisa digunakan
- Portabel (bisa export/import)

**Kekurangan:**
- Terbatas ukuran (~10MB total untuk semua data)
- Hanya tersimpan di browser yang sama
- Hilang jika clear data browser

### Metode 2: Penyimpanan File Lokal (Butuh Server)

Jika Anda ingin menyimpan file gambar ke folder lokal yang sebenarnya, Anda perlu server. Saya bisa buatkan server sederhana dengan:

#### Python (Flask)
```python
# upload_server.py
from flask import Flask, request, jsonify
from flask_cors import CORS
import base64
import os

app = Flask(__name__)
CORS(app)

@app.route('/upload', methods=['POST'])
def upload_image():
    data = request.json
    image_data = data['image'].split(',')[1]  # Remove data:image/...;base64,
    filename = data['filename']

    with open(f'images/{filename}', 'wb') as f:
        f.write(base64.b64decode(image_data))

    return jsonify({'success': True, 'path': f'images/{filename}'})

if __name__ == '__main__':
    app.run(port=5000)
```

Jalankan dengan: `python upload_server.py`

#### Node.js (Express)
```javascript
// upload_server.js
const express = require('express');
const cors = require('cors');
const fs = require('fs');
const app = express();

app.use(cors());
app.use(express.json({ limit: '50mb' }));

app.post('/upload', (req, res) => {
    const { image, filename } = req.body;
    const base64Data = image.replace(/^data:image\/\w+;base64,/, '');

    fs.writeFileSync(`images/${filename}`, base64Data, 'base64');

    res.json({ success: true, path: `images/${filename}` });
});

app.listen(5000, () => console.log('Server running on port 5000'));
```

Jalankan dengan: `node upload_server.js`

## Export & Import Data

### Export Data
1. Klik tombol "Export Data (JSON)"
2. File JSON akan terdownload berisi semua data trainee + gambar (Base64)
3. Simpan file ini sebagai backup

### Import Data
1. Klik tombol "Import Data (JSON)"
2. Pilih file JSON yang sudah di-export sebelumnya
3. Data akan ter-restore termasuk semua gambar

## Tips Penggunaan

1. **Ukuran Gambar**: Kompres gambar terlebih dahulu untuk menghemat space
2. **Backup Rutin**: Export data JSON secara berkala sebagai backup
3. **Clear Cache**: Jika localStorage penuh, export data dulu sebelum clear
4. **Gambar Optimal**: Gunakan gambar 500x500px untuk hasil terbaik

## Troubleshooting

### Gambar tidak tersimpan
- Pastikan ukuran gambar < 5MB
- Cek apakah localStorage browser penuh
- Coba clear cache dan import ulang data

### LocalStorage penuh
- Export data JSON terlebih dahulu
- Clear localStorage: `localStorage.clear()`
- Import kembali data yang sudah di-export
- Atau kompres gambar lebih kecil

### Gambar hilang setelah refresh
- Pastikan Anda menekan tombol "Simpan"
- Jangan gunakan mode incognito/private
- Pastikan browser mengizinkan localStorage

## Struktur Data JSON

```json
[
  {
    "id": 1,
    "noTrainee": "T003",
    "name": "Darrell Nicholas Tandean",
    "major": "Computer Science",
    "binusian": "B28",
    "status": "Active",
    "imageData": "data:image/png;base64,iVBORw0KGgoAAAANS..."
  }
]
```

## Support

Jika Anda butuh:
- Integrasi penuh ke trainee_flashcard.html
- Server untuk penyimpanan file lokal
- Fitur tambahan lainnya

Silakan hubungi developer!
