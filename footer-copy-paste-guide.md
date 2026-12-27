# 📋 Panduan Copy-Paste Footer ke Undangan Lain

## 🎯 Tujuan
Copy footer yang sudah jadi ke undangan digital lain dengan mudah dan cepat.

---

## 📦 Yang Perlu Disiapkan

### 1. **Logo Footer**
Pastikan logo sudah di-upload ke GitHub repo:
```
https://cdn.jsdelivr.net/gh/Zalsainvitation/zalsainvitation-glassmorphism@main/images/logo%20footer.webp
```

### 2. **Kontak**
- **WhatsApp**: `6281234567890` (ganti dengan nomor Anda)
- **Instagram**: `zalsa_invitation` (ganti dengan username Anda)

---

## 📝 Langkah-langkah Copy-Paste

### **LANGKAH 1: Copy HTML Footer**

Buka file `footer-universal.html` (saya akan buat di bawah) dan copy bagian HTML footer.

### **LANGKAH 2: Paste ke HTML Undangan**

Paste **SEBELUM tag penutup `</body>`** atau **SEBELUM tag `<script>`**.

**Contoh:**
```html
        </div>
    </main>

    <!-- PASTE FOOTER DI SINI -->
    
    <script>
        // JavaScript code...
    </script>
</body>
</html>
```

### **LANGKAH 3: Copy CSS**

Copy CSS yang diperlukan ke dalam tag `<style>` di bagian `<head>`.

### **LANGKAH 4: Copy JavaScript**

Copy JavaScript untuk auto-update tahun ke dalam tag `<script>`.

### **LANGKAH 5: Sesuaikan**

- Ganti nomor WhatsApp
- Ganti username Instagram
- Sesuaikan warna dengan tema undangan
- Sesuaikan tahun acara

---

## 🔧 Customization Guide

### **1. Ganti Warna**
Cari dan replace class warna:
- `text-champagne-dark` → ganti dengan warna tema Anda
- `bg-sage/10` → sesuaikan background
- `text-espresso` → sesuaikan text color

### **2. Ganti Font**
Cari dan replace class font:
- `font-display` → ganti dengan font heading Anda
- `font-serif` → sesuaikan font style

### **3. Adjust Spacing**
- `pb-24` → padding bottom (sesuaikan dengan floating bar)
- `mt-0` → margin top footer
- `py-6` → padding vertical

---

## ⚙️ Versi-versi Footer

Saya sediakan 3 versi footer untuk kemudahan Anda:

### **Versi 1: Full Featured (Glassmorphism)**
- Glass effect penuh
- Animasi floating logo
- Decorative SVG
- Paling elegan

### **Versi 2: Simple Clean**
- Tanpa glass effect
- Tanpa dekorasi kompleks
- Ringan dan cepat
- Cocok untuk tema minimalist

### **Versi 3: Compact Mini**
- Ukuran super kecil
- Tanpa logo besar
- Hanya icon + link
- Hemat space

---

## 📁 File Template

Saya akan membuat 3 file template:
1. `footer-universal.html` - Footer lengkap
2. `footer-simple.html` - Footer simple
3. `footer-mini.html` - Footer compact

Setiap file sudah include:
- ✅ HTML structure
- ✅ Required CSS
- ✅ Required JavaScript
- ✅ Instruksi customization

---

## 🎨 Color Variables

Untuk memudahkan customization, gunakan CSS variables:

```css
:root {
    --footer-primary: #75624B;    /* champagne-dark */
    --footer-secondary: #7A8C78;  /* sage */
    --footer-text: #2C2A27;       /* espresso */
    --footer-muted: #5F5950;      /* muted */
}
```

Lalu di HTML, replace semua warna dengan:
```css
color: var(--footer-primary);
```

---

## 📲 Template Siap Pakai

Lihat file-file berikut yang sudah saya buat:

1. **footer-universal.html** - Template lengkap dengan instruksi
2. **footer-simple.html** - Versi simple
3. **footer-mini.html** - Versi compact

Tinggal copy-paste sesuai kebutuhan!

---

## ✅ Checklist Setelah Copy-Paste

- [ ] Footer muncul di bagian bawah
- [ ] Logo tampil dengan benar
- [ ] Tombol WhatsApp link ke nomor yang benar
- [ ] Tombol Instagram link ke username yang benar
- [ ] Tahun copyright sesuai tahun acara
- [ ] Warna sesuai dengan tema undangan
- [ ] Font readable dan konsisten
- [ ] Spacing tidak terlalu besar/kecil
- [ ] Mobile responsive
- [ ] Tidak tertutup floating bar (jika ada)

---

## 🐛 Troubleshooting Common Issues

### **Issue 1: Footer tertutup floating bar**
**Solusi**: Tambah padding bottom
```css
<footer class="... pb-24">  <!-- pb-24 = 6rem padding bottom -->
```

### **Issue 2: Logo tidak muncul**
**Solusi**: Cek URL CDN atau path logo
```html
<img src="https://cdn.jsdelivr.net/gh/Zalsainvitation/zalsainvitation-glassmorphism@main/images/logo%20footer.webp">
```

### **Issue 3: Warna tidak cocok**
**Solusi**: Ganti semua class warna dengan warna tema undangan Anda

### **Issue 4: Font tidak sesuai**
**Solusi**: Ganti `font-display` dengan class font yang dipakai di undangan

### **Issue 5: Glass effect tidak muncul**
**Solusi**: Pastikan CSS `.glass-panel-strong` sudah di-copy

---

## 💡 Tips

1. **Backup dulu** file HTML sebelum edit
2. **Test di mobile** setelah paste footer
3. **Clear cache** (Ctrl+F5) untuk lihat perubahan
4. **Gunakan DevTools** untuk adjust spacing & warna
5. **Copy exact** termasuk indentasi untuk readability

---

## 🎓 Video Tutorial (Coming Soon)

Saya akan buat video tutorial step-by-step:
1. Cara copy footer
2. Cara paste ke undangan lain
3. Cara customization warna & font
4. Troubleshooting common issues

---

Sekarang saya akan membuat 3 file template footer yang siap pakai! 🚀
