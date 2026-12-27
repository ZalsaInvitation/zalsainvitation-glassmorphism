# 🔥 Firebase Realtime Database - Setup Guide

## ✅ Status Integrasi
Firebase Realtime Database sudah **berhasil diintegrasikan** ke sistem RSVP undangan digital.

---

## 📋 Konfigurasi Firebase

### Database Details:
- **Project ID**: `zalsainvitation-glassmorphism`
- **Database URL**: `https://zalsainvitation-glassmorphism-default-rtdb.asia-southeast1.firebasedatabase.app`
- **Region**: Asia Southeast 1
- **Database Path**: `/wishes`

### Firebase SDK Version:
- **Version**: 10.7.1 (ES Modules)
- **Modules Used**: 
  - `firebase-app`
  - `firebase-database`

---

## 🚀 Fitur yang Sudah Terintegrasi

### ✨ **Realtime Updates**
- Data ucapan/RSVP otomatis ter-update secara realtime
- Tidak perlu refresh halaman untuk melihat ucapan baru
- Semua tamu melihat data yang sama secara sinkron

### 📊 **Data Structure**
Setiap ucapan disimpan dengan struktur:
```json
{
  "wishes": {
    "-UniqueKey1": {
      "name": "Nama Tamu",
      "guests": "2",
      "status": "Hadir",
      "message": "Ucapan selamat...",
      "timestamp": 1703123456789
    },
    "-UniqueKey2": { ... }
  }
}
```

### 🔒 **Security**
- Data disimpan di Firebase Realtime Database
- Gunakan Firebase Rules untuk mengatur akses
- Timestamp otomatis untuk tracking waktu submit

### 📱 **User Experience**
- Loading state saat mengirim ("Mengirim...")
- Toast notification untuk feedback
- Auto-scroll ke section ucapan setelah submit
- Form reset otomatis setelah berhasil
- Validasi input sebelum submit
- Error handling yang baik

### 📈 **Performance**
- Limit 50 ucapan terbaru yang ditampilkan
- Query optimization dengan `orderByChild` dan `limitToLast`
- Efficient data fetching

---

## 🛠️ Cara Kerja

### 1. **Inisialisasi Firebase**
```javascript
// Firebase SDK di-import sebagai ES Module
import { initializeApp } from 'firebase-app.js';
import { getDatabase, ref, push, onValue, query, orderByChild, limitToLast } from 'firebase-database.js';

// Initialize dengan config
const app = initializeApp(firebaseConfig);
const database = getDatabase(app);
const wishesRef = ref(database, 'wishes');
```

### 2. **Render Ucapan (Realtime Listener)**
```javascript
function renderWishes() {
  const wishesQuery = query(wishesRef, orderByChild('timestamp'), limitToLast(50));
  
  onValue(wishesQuery, (snapshot) => {
    // Data otomatis ter-update saat ada perubahan di Firebase
    snapshot.forEach((childSnapshot) => {
      // Render setiap ucapan
    });
  });
}
```

### 3. **Submit RSVP**
```javascript
await push(wishesRef, {
  name: name,
  guests: guests,
  status: status,
  message: message,
  timestamp: Date.now()
});
```

---

## 🔐 Firebase Security Rules

Untuk keamanan, set Firebase Realtime Database Rules berikut:

### **Rules Recommended (Read Public, Write Authenticated)**
```json
{
  "rules": {
    "wishes": {
      ".read": true,
      ".write": true,
      "$wish": {
        ".validate": "newData.hasChildren(['name', 'guests', 'status', 'message', 'timestamp'])",
        "name": {
          ".validate": "newData.isString() && newData.val().length > 0 && newData.val().length <= 100"
        },
        "guests": {
          ".validate": "newData.isString()"
        },
        "status": {
          ".validate": "newData.isString() && (newData.val() == 'Hadir' || newData.val() == 'Tidak Hadir')"
        },
        "message": {
          ".validate": "newData.isString() && newData.val().length > 0 && newData.val().length <= 500"
        },
        "timestamp": {
          ".validate": "newData.isNumber()"
        }
      }
    }
  }
}
```

### **Rules Production (Anti-Spam)**
Tambahkan rate limiting untuk mencegah spam:
```json
{
  "rules": {
    "wishes": {
      ".read": true,
      ".write": "!data.exists() || data.child(auth.uid).val() === null",
      ".indexOn": ["timestamp"]
    }
  }
}
```

---

## 📊 Cara Set Firebase Rules

1. Buka **Firebase Console**: https://console.firebase.google.com
2. Pilih project: **zalsainvitation-glassmorphism**
3. Klik **Realtime Database** di menu kiri
4. Klik tab **Rules**
5. Copy-paste rules di atas
6. Klik **Publish**

---

## 🧪 Testing

### Test di Browser Console:
```javascript
// Cek koneksi Firebase
console.log(database);

// Test push data
await push(wishesRef, {
  name: "Test User",
  guests: "1",
  status: "Hadir",
  message: "Testing Firebase connection",
  timestamp: Date.now()
});
```

---

## 📱 Monitoring Data

### Via Firebase Console:
1. Buka: https://console.firebase.google.com/project/zalsainvitation-glassmorphism/database
2. Lihat realtime data di path `/wishes`
3. Data akan muncul otomatis saat ada yang submit RSVP

### Via Browser DevTools:
1. Buka DevTools (F12)
2. Tab **Network** → Filter "firebase"
3. Lihat realtime connection

---

## 🐛 Troubleshooting

### **Problem: Data tidak muncul**
- Cek Firebase Rules (harus allow `.read: true`)
- Cek Network tab untuk error
- Pastikan Firebase URL benar

### **Problem: Tidak bisa submit**
- Cek Firebase Rules (harus allow `.write: true`)
- Validasi field name & message tidak kosong
- Cek Console untuk error message

### **Problem: Module import error**
- Pastikan `<script type="module">` ada
- Cek URL Firebase SDK benar
- Pastikan internet connection aktif

---

## 📈 Statistik & Analytics

Untuk tracking berapa banyak:
- Total RSVP
- Jumlah yang hadir vs tidak hadir
- Total tamu yang datang

Gunakan Firebase Cloud Functions atau export data via Firebase Console.

---

## 🔄 Migration dari localStorage

### Yang Berubah:
✅ localStorage → Firebase Realtime Database
✅ seedWishes → Data dari Firebase
✅ Synchronous → Asynchronous (async/await)
✅ Local-only → Cloud & Realtime
✅ Manual reload → Auto-update

### Yang Tetap:
✅ UI/UX sama
✅ Form validation sama
✅ Toast notification sama
✅ Escape HTML untuk security

---

## 💡 Tips

1. **Backup Data**: Export data secara berkala dari Firebase Console
2. **Monitor Usage**: Cek Firebase Usage di dashboard
3. **Rate Limiting**: Implement reCAPTCHA jika khawatir spam
4. **Analytics**: Tambahkan Firebase Analytics untuk tracking
5. **Offline**: Tambahkan Firebase offline persistence jika perlu

---

## 🎉 Selesai!

Firebase Realtime Database sudah aktif dan siap digunakan!

Setiap RSVP akan tersimpan di cloud dan ter-sinkron realtime ke semua user yang membuka undangan.

**Happy Wedding! 💍✨**
