# 📸 Media Assets Setup - Undangan Digital

## ✅ Status Update

Semua media (foto & audio) sudah berhasil diganti dengan file lokal!

---

## 📁 Struktur File Media

```
frosted glassmorphism/
├── images/
│   ├── cover.webp          ✅ Foto cover utama
│   ├── countdown.webp      ✅ Foto section countdown
│   ├── pria.webp          ✅ Foto mempelai pria
│   ├── wanita.webp        ✅ Foto mempelai wanita
│   ├── 2.webp             ✅ Galeri foto
│   ├── 3.webp             ✅ Galeri foto
│   ├── 4.webp             ✅ Galeri foto
│   ├── 5.webp             ✅ Galeri foto
│   ├── 7.webp             ✅ Galeri foto
│   ├── 8.webp             ✅ Galeri foto
│   └── logo footer.webp   ✅ Logo footer (tidak masuk galeri)
│
└── audio/
    └── Bruno Mars - Marry You.mp3  ✅ Background music
```

---

## 🖼️ Mapping Foto ke Section

### 1. **Cover Screen**
- **File**: `images/cover.webp`
- **Lokasi**: Halaman pembuka (full screen)
- **Effect**: Ken Burns animation
- **Alt Text**: "Farel & Nadya Prewedding Cover"

### 2. **Countdown Section**
- **File**: `images/countdown.webp`
- **Lokasi**: Section "Menuju Hari Bahagia"
- **Shape**: Arch (rounded top, rounded bottom)
- **Animation**: Scale in + hover lift

### 3. **Mempelai Pria**
- **File**: `images/pria.webp`
- **Lokasi**: Section "Profil Mempelai" (kiri)
- **Alt Text**: "Farel Pratama"
- **Animation**: Floating + hover scale

### 4. **Mempelai Wanita**
- **File**: `images/wanita.webp`
- **Lokasi**: Section "Profil Mempelai" (kanan)
- **Alt Text**: "Nadya Putri"
- **Animation**: Floating (delayed) + hover scale

### 5. **Galeri Foto (10 Foto)**
Semua foto di folder images kecuali `logo footer.webp`:

| No | File | Caption |
|----|------|---------|
| 1 | cover.webp | Moment Indah Bersama |
| 2 | countdown.webp | Menanti Hari Bahagia |
| 3 | pria.webp | Mempelai Pria |
| 4 | wanita.webp | Mempelai Wanita |
| 5 | 2.webp | Kebersamaan Kami |
| 6 | 3.webp | Cinta yang Indah |
| 7 | 4.webp | Langkah Menuju Selamanya |
| 8 | 5.webp | Tawa dan Kenangan |
| 9 | 7.webp | Dua Hati Satu Cinta |
| 10 | 8.webp | Bersama Hingga Akhir |

---

## 🎵 Audio Background

### **File**: `audio/Bruno Mars - Marry You.mp3`

**Implementasi**:
```javascript
const bgMusic = new Audio('audio/Bruno Mars - Marry You.mp3');
bgMusic.loop = true;
bgMusic.volume = 0.5;
```

**Fitur**:
- ✅ Auto loop (berulang terus)
- ✅ Volume 50%
- ✅ HTML5 Audio API
- ✅ Play/Pause toggle button
- ✅ Equalizer animation saat playing
- ✅ Judul lagu tampil di musik control

**Kontrol Musik**:
- **Lokasi**: Floating button pojok kanan atas
- **Icon**: Play/Pause
- **Judul**: "Bruno Mars - Marry You"
- **Equalizer**: 4 bar animation

---

## 🎨 Format & Optimasi

### **Format Gambar**: WebP
- **Alasan**: Ukuran file lebih kecil, kualitas tetap bagus
- **Dukungan**: Modern browsers (Chrome, Firefox, Edge, Safari)
- **Fallback**: `onerror="this.style.display='none'"` jika gagal load

### **Format Audio**: MP3
- **Alasan**: Universal support, kompatibilitas tinggi
- **Dukungan**: Semua browser modern
- **Codec**: MPEG Audio Layer 3

---

## 📊 Perbandingan Sebelum & Sesudah

### **SEBELUM**:
- ❌ Foto dari Unsplash (online)
- ❌ Audio dari Web Audio API (synthetic)
- ❌ Butuh internet untuk load foto
- ❌ Musik piano sintetis

### **SESUDAH**:
- ✅ Foto dari file lokal (images/)
- ✅ Audio dari file lokal (audio/)
- ✅ Bisa offline setelah load pertama
- ✅ Lagu asli Bruno Mars

---

## 🚀 Cara Ganti Media

### **Ganti Foto**:
1. Simpan foto baru di folder `images/`
2. Gunakan format `.webp` untuk ukuran optimal
3. Nama file sesuai mapping di atas
4. Refresh browser

### **Ganti Audio**:
1. Simpan file audio di folder `audio/`
2. Format: MP3 (recommended)
3. Update path di JavaScript jika nama file berbeda:
   ```javascript
   const bgMusic = new Audio('audio/NAMA_FILE_BARU.mp3');
   ```
4. Update judul lagu di HTML (music control button)

### **Ganti Caption Galeri**:
Edit array `galleryData` di JavaScript:
```javascript
const galleryData = [
    {
        src: 'images/FOTO.webp',
        caption: 'Caption Baru'
    },
    // ...
];
```

---

## 🔧 Troubleshooting

### **Foto tidak muncul**:
1. Cek nama file exact match (case sensitive di Linux)
2. Cek path folder benar: `images/namafile.webp`
3. Cek file format WebP supported
4. Lihat Console (F12) untuk error

### **Audio tidak play**:
1. Cek nama file & path benar
2. Cek format audio (MP3 recommended)
3. Browser block autoplay → klik tombol play manual
4. Cek volume device tidak mute

### **Galeri tidak load**:
1. Cek semua file foto ada di folder `images/`
2. Cek nama file di `galleryData` array
3. Refresh hard (Ctrl+F5)

---

## 📱 Testing Checklist

- [ ] Cover screen foto muncul
- [ ] Countdown section foto muncul
- [ ] Foto mempelai pria & wanita muncul
- [ ] Galeri menampilkan 10 foto
- [ ] Lightbox galeri berfungsi (klik foto)
- [ ] Musik autoplay saat buka undangan
- [ ] Tombol play/pause musik berfungsi
- [ ] Equalizer animation muncul saat musik play
- [ ] Semua foto loading dengan baik
- [ ] Hover effects pada foto berfungsi

---

## 💡 Tips Optimasi

1. **Compress WebP**: Gunakan tools seperti Squoosh.app
2. **Target Size**: < 200KB per foto untuk loading cepat
3. **Aspect Ratio**: Sesuaikan dengan layout (4:5 untuk portrait)
4. **Audio Quality**: 128-192 kbps untuk balance size & quality
5. **Cache**: Browser akan cache file setelah load pertama

---

## ✨ Selesai!

Semua media sudah terintegrasi dengan sempurna!

**Refresh browser** untuk melihat semua foto dan mendengar lagu background! 🎉🎵📸
