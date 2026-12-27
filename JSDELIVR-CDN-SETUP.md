# 🚀 jsDelivr CDN Setup Guide

## ✅ Status
Semua foto dan audio sudah menggunakan **jsDelivr CDN** dari GitHub repository!

---

## 🌐 CDN Configuration

### **GitHub Repository**
- **Username**: `Zalsainvitation`
- **Repo**: `zalsainvitation-glassmorphism`
- **Branch**: `main`

### **jsDelivr CDN Base URL**
```
https://cdn.jsdelivr.net/gh/Zalsainvitation/zalsainvitation-glassmorphism@main/
```

---

## 📸 Foto yang Menggunakan CDN

### 1. **Cover (Tanpa Lazy Loading)**
```
https://cdn.jsdelivr.net/gh/Zalsainvitation/zalsainvitation-glassmorphism@main/images/cover.webp
```
- **Loading**: Immediate (eager)
- **Alasan**: Foto pertama yang dilihat user
- **Lokasi**: Cover screen full page

### 2. **Countdown (Lazy Loading ✅)**
```
https://cdn.jsdelivr.net/gh/Zalsainvitation/zalsainvitation-glassmorphism@main/images/countdown.webp
```
- **Loading**: `loading="lazy"`
- **Lokasi**: Section countdown

### 3. **Mempelai Pria (Lazy Loading ✅)**
```
https://cdn.jsdelivr.net/gh/Zalsainvitation/zalsainvitation-glassmorphism@main/images/pria.webp
```
- **Loading**: `loading="lazy"`
- **Lokasi**: Section profil mempelai (kiri)

### 4. **Mempelai Wanita (Lazy Loading ✅)**
```
https://cdn.jsdelivr.net/gh/Zalsainvitation/zalsainvitation-glassmorphism@main/images/wanita.webp
```
- **Loading**: `loading="lazy"`
- **Lokasi**: Section profil mempelai (kanan)

### 5. **Galeri Foto (10 Foto - Semua Lazy Loading ✅)**
```
https://cdn.jsdelivr.net/gh/Zalsainvitation/zalsainvitation-glassmorphism@main/images/2.webp
https://cdn.jsdelivr.net/gh/Zalsainvitation/zalsainvitation-glassmorphism@main/images/3.webp
https://cdn.jsdelivr.net/gh/Zalsainvitation/zalsainvitation-glassmorphism@main/images/4.webp
https://cdn.jsdelivr.net/gh/Zalsainvitation/zalsainvitation-glassmorphism@main/images/5.webp
https://cdn.jsdelivr.net/gh/Zalsainvitation/zalsainvitation-glassmorphism@main/images/7.webp
https://cdn.jsdelivr.net/gh/Zalsainvitation/zalsainvitation-glassmorphism@main/images/8.webp
```
- **Loading**: `loading="lazy"` pada semua foto galeri
- **Lokasi**: Section galeri foto

---

## 🎵 Audio yang Menggunakan CDN

### **Background Music**
```
https://cdn.jsdelivr.net/gh/Zalsainvitation/zalsainvitation-glassmorphism@main/audio/Bruno%20Mars%20-%20Marry%20You.mp3
```

**Note**: Spasi di nama file di-encode menjadi `%20` di URL.

---

## ⚡ Lazy Loading Configuration

### **Apa itu Lazy Loading?**
Lazy loading adalah teknik untuk menunda loading gambar hingga gambar tersebut hampir masuk ke viewport (area yang terlihat user).

### **Keuntungan:**
- ✅ **Faster Initial Load** - Halaman load lebih cepat
- ✅ **Save Bandwidth** - Hemat bandwidth untuk foto yang tidak dilihat
- ✅ **Better Performance** - Performance score lebih tinggi
- ✅ **SEO Friendly** - Google menyukai website cepat

### **Implementasi:**
```html
<!-- Tanpa Lazy Loading (Cover) -->
<img src="https://cdn.jsdelivr.net/gh/.../cover.webp" alt="Cover">

<!-- Dengan Lazy Loading (Lainnya) -->
<img src="https://cdn.jsdelivr.net/gh/.../foto.webp" alt="Foto" loading="lazy">
```

### **Browser Support:**
- ✅ Chrome 77+
- ✅ Firefox 75+
- ✅ Safari 15.4+
- ✅ Edge 79+
- ⚠️ Fallback otomatis untuk browser lama (load biasa)

---

## 🔄 Cara Update Media di CDN

### **Step 1: Push ke GitHub**
```bash
# Tambah file baru atau update file
git add images/foto-baru.webp
git add audio/lagu-baru.mp3

# Commit
git commit -m "Update media files"

# Push ke GitHub
git push origin main
```

### **Step 2: Purge Cache jsDelivr (Opsional)**
Jika ingin update langsung terlihat, purge cache:
```
https://purge.jsdelivr.net/gh/Zalsainvitation/zalsainvitation-glassmorphism@main/images/foto.webp
```

Atau tunggu 7 hari untuk auto-purge.

### **Step 3: Update HTML**
Jika nama file berubah, update di HTML:
```html
<img src="https://cdn.jsdelivr.net/gh/Zalsainvitation/zalsainvitation-glassmorphism@main/images/foto-baru.webp">
```

---

## 🎯 URL Pattern jsDelivr

### **Format Umum:**
```
https://cdn.jsdelivr.net/gh/{user}/{repo}@{version}/{file}
```

### **Contoh:**
```
https://cdn.jsdelivr.net/gh/Zalsainvitation/zalsainvitation-glassmorphism@main/images/cover.webp
                          └─────┬─────┘ └────────────┬──────────────┘  └─┬─┘ └────┬───┘
                             User           Repository                 Branch  File Path
```

### **Versioning:**
- `@main` - Latest dari branch main (auto-update)
- `@v1.0.0` - Specific version tag
- `@commit-hash` - Specific commit

**Recommended**: Gunakan `@main` untuk auto-update.

---

## 📊 Performance Comparison

### **SEBELUM (Local Files)**:
- ✅ Fast untuk user lokal
- ❌ Butuh upload ulang jika ganti hosting
- ❌ No CDN caching
- ❌ Single origin loading

### **SESUDAH (jsDelivr CDN)**:
- ✅ **Global CDN** - Fast di seluruh dunia
- ✅ **Auto Caching** - Browser & CDN cache
- ✅ **High Availability** - 99.9% uptime
- ✅ **Lazy Loading** - Faster initial load
- ✅ **Bandwidth Saving** - Hemat bandwidth
- ✅ **Easy Update** - Push ke GitHub langsung update
- ✅ **Free Forever** - jsDelivr gratis untuk open source

---

## 🧪 Testing Checklist

Setelah deploy, test hal berikut:

### **Visual Testing**
- [ ] Cover foto langsung muncul (no lazy)
- [ ] Countdown foto muncul saat scroll
- [ ] Foto mempelai muncul saat scroll
- [ ] Galeri foto load saat scroll
- [ ] Lightbox galeri berfungsi
- [ ] Logo footer muncul

### **Performance Testing**
- [ ] PageSpeed Insights score > 90
- [ ] First Contentful Paint < 2s
- [ ] Largest Contentful Paint < 2.5s
- [ ] Network tab: foto lazy load terlihat
- [ ] No broken images (404)

### **Audio Testing**
- [ ] Musik autoplay saat buka undangan
- [ ] Play/pause button berfungsi
- [ ] Loop audio berfungsi
- [ ] Volume 50% terdengar jelas

### **Network Testing**
- [ ] Foto load dari jsDelivr CDN
- [ ] Response time < 500ms
- [ ] Cache-Control header ada
- [ ] CORS tidak error

---

## 🔧 Troubleshooting

### **Problem: Foto tidak muncul (404)**
**Solusi**:
1. Cek nama file exact match di GitHub repo
2. Cek path folder benar: `images/namafile.webp`
3. Cek repo public (bukan private)
4. Encode special characters di URL (`%20` untuk spasi)

### **Problem: Audio tidak play**
**Solusi**:
1. Cek URL audio dengan paste di browser
2. Cek file format MP3
3. Encode spasi jadi `%20` di URL
4. Cek CORS policy

### **Problem: Lazy loading tidak kerja**
**Solusi**:
1. Cek attribute `loading="lazy"` ada
2. Test di browser modern (Chrome 77+)
3. Scroll perlahan untuk trigger lazy load
4. Cek Network tab untuk lihat request

### **Problem: CDN cache tidak update**
**Solusi**:
1. Purge cache: `https://purge.jsdelivr.net/gh/...`
2. Tunggu 7 hari auto-purge
3. Gunakan version tag: `@v1.0.1` untuk force update
4. Clear browser cache (Ctrl+Shift+Delete)

### **Problem: Slow loading dari CDN**
**Solusi**:
1. Cek file size (target < 200KB per foto)
2. Compress gambar dengan Squoosh.app
3. Gunakan WebP format (lebih kecil)
4. Cek internet connection user

---

## 💡 Best Practices

### **1. File Naming**
- ✅ Lowercase: `cover.webp` bukan `Cover.webp`
- ✅ No spaces: `foto-1.webp` bukan `foto 1.webp`
- ✅ Descriptive: `mempelai-pria.webp` bukan `img1.webp`

### **2. File Size**
- 🎯 Target: < 200KB per foto
- 🎯 Audio: 128-192 kbps MP3
- 🛠️ Tools: Squoosh.app, TinyPNG

### **3. Format**
- 📸 Photos: WebP (best compression)
- 🎵 Audio: MP3 (universal support)
- 🚫 Avoid: PNG for photos (too big)

### **4. Lazy Loading**
- ✅ Lazy: Semua foto kecuali cover
- ❌ No lazy: Cover, logo, above-the-fold images

### **5. Git Repository**
- 📁 Struktur folder terorganisir
- 🗂️ Separate: images/, audio/, css/, js/
- 📝 README.md untuk dokumentasi
- 🚫 .gitignore untuk file besar (> 100MB)

---

## 🌍 jsDelivr CDN Locations

jsDelivr menggunakan **multi-CDN** dengan POP di:
- 🇺🇸 United States
- 🇪🇺 Europe
- 🇨🇳 China
- 🇯🇵 Japan
- 🇸🇬 Singapore
- 🇮🇳 India
- 🇧🇷 Brazil
- 🇦🇺 Australia

**Result**: Loading cepat dari mana pun user mengakses!

---

## 📈 Monitoring & Analytics

### **jsDelivr Stats**
Lihat statistik penggunaan CDN:
```
https://www.jsdelivr.com/package/gh/Zalsainvitation/zalsainvitation-glassmorphism
```

### **Google Analytics**
Track performance:
- Page load time
- Photo load time
- User engagement
- Bounce rate

---

## ✨ Kesimpulan

Dengan jsDelivr CDN:
- ⚡ **Faster loading** - Global CDN network
- 💰 **Cost saving** - Free bandwidth
- 🔄 **Easy update** - Push to GitHub
- 📊 **Better SEO** - Performance score tinggi
- 🌍 **Global reach** - Fast di seluruh dunia
- ♻️ **Lazy loading** - Hemat bandwidth

**Setup complete!** 🎉

Undangan digital sekarang super cepat dan hemat bandwidth! 🚀
