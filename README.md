# ShareLoc - Live Location Sharing App

Web app untuk berbagi lokasi real-time dengan link publik. Menggunakan Firebase Realtime Database untuk sinkronisasi data antar device.

## 🚀 Fitur

- **Bagikan Lokasi Real-Time**: GPS tracking dengan update otomatis
- **Link Publik**: Siapapun dengan link dapat memantau posisi Anda
- **Live Updates**: Sinkronisasi real-time via Firebase
- **Statistik**: Update count, kecepatan, durasi sesi
- **Riwayat**: Tracking 5 posisi terakhir
- **Responsive**: Desktop & mobile ready
- **Dark Mode**: Auto-detect dari sistem

## 📋 Prerequisites

1. Akun Firebase (gratis)
2. Akun Cloudflare (gratis)
3. Git

## 🔧 Setup Firebase

### 1. Buat Project Firebase

1. Buka [Firebase Console](https://console.firebase.google.com/)
2. Klik **Add Project**
3. Beri nama project (misal: `shareloc-app`)
4. Nonaktifkan Google Analytics (opsional)
5. Klik **Create Project**

### 2. Setup Realtime Database

1. Di sidebar, pilih **Build** → **Realtime Database**
2. Klik **Create Database**
3. Pilih lokasi server (pilih **asia-southeast1** untuk Indonesia)
4. Pilih mode **Test mode** (untuk development):
   ```json
   {
     "rules": {
       ".read": true,
       ".write": true
     }
   }
   ```
5. Klik **Enable**

⚠️ **PENTING**: Untuk production, ganti rules dengan:
```json
{
  "rules": {
    "locations": {
      "$sessionId": {
        ".read": true,
        ".write": true,
        ".validate": "newData.hasChildren(['lat', 'lng', 'timestamp'])"
      }
    }
  }
}
```

### 3. Dapatkan Config Firebase

1. Di **Project Overview**, klik ⚙️ (Settings) → **Project settings**
2. Scroll ke bawah ke bagian **Your apps**
3. Klik icon **</>** (Web app)
4. Beri nama app (misal: `shareloc-web`)
5. Klik **Register app**
6. Copy konfigurasi yang muncul:

```javascript
const firebaseConfig = {
  apiKey: "AIzaSy...",
  authDomain: "shareloc-app.firebaseapp.com",
  databaseURL: "https://shareloc-app-default-rtdb.asia-southeast1.firebasedatabase.app",
  projectId: "shareloc-app",
  storageBucket: "shareloc-app.appspot.com",
  messagingSenderId: "123456789",
  appId: "1:123456789:web:abcdef"
};
```

### 4. Update index.html

Buka file `index.html` dan ganti bagian ini (baris ~390-398):

```javascript
const firebaseConfig = {
  apiKey: "YOUR_API_KEY",  // Ganti dengan apiKey Anda
  authDomain: "YOUR_PROJECT_ID.firebaseapp.com",  // Ganti
  databaseURL: "https://YOUR_PROJECT_ID-default-rtdb.firebaseio.com",  // Ganti
  projectId: "YOUR_PROJECT_ID",  // Ganti
  storageBucket: "YOUR_PROJECT_ID.appspot.com",  // Ganti
  messagingSenderId: "YOUR_MESSAGING_SENDER_ID",  // Ganti
  appId: "YOUR_APP_ID"  // Ganti
};
```

## 🌐 Deploy ke Cloudflare Pages

### 1. Buat Repository GitHub

```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/USERNAME/shareloc.git
git push -u origin main
```

### 2. Deploy via Cloudflare Pages

1. Login ke [Cloudflare Dashboard](https://dash.cloudflare.com/)
2. Pilih **Workers & Pages**
3. Klik **Create Application** → **Pages** → **Connect to Git**
4. Pilih repository GitHub Anda
5. Konfigurasi build:
   - **Project name**: `shareloc` (atau nama lain)
   - **Production branch**: `main`
   - **Build command**: (kosongkan)
   - **Build output directory**: `/`
6. Klik **Save and Deploy**

### 3. Custom Domain (Opsional)

1. Di Cloudflare Pages project Anda, buka tab **Custom domains**
2. Klik **Set up a custom domain**
3. Masukkan domain/subdomain Anda (misal: `track.yourdomain.com`)
4. Cloudflare akan otomatis setup DNS records

## 🧪 Testing Lokal

1. Install live server:
```bash
npm install -g live-server
```

2. Jalankan:
```bash
live-server
```

3. Buka `http://127.0.0.1:8080`

> **Note**: Geolocation API hanya bekerja di HTTPS atau localhost. Jangan test via `file://`

## 📱 Cara Pakai

### Bagikan Lokasi

1. Buka tab **Bagikan Lokasi**
2. Klik **Mulai Berbagi Lokasi**
3. Izinkan akses lokasi di browser
4. Salin link yang muncul
5. Kirim via WhatsApp/Telegram/dll

### Pantau Lokasi

1. Buka tab **Pantau Lokasi**
2. Tempel link yang diterima
3. Klik **Pantau**
4. Posisi akan update otomatis real-time

## 🔒 Keamanan & Privacy

### Untuk Produksi

1. **Firebase Rules**: Ganti test mode dengan rules yang ketat
2. **Rate Limiting**: Tambahkan limit di Firebase
3. **Expiry**: Implementasi TTL untuk auto-hapus data lama
4. **Authentication** (opsional): Tambahkan Firebase Auth

### Security Rules Production (Recommended)

```json
{
  "rules": {
    "locations": {
      "$sessionId": {
        ".read": true,
        ".write": true,
        ".validate": "newData.hasChildren(['lat', 'lng', 'accuracy', 'timestamp']) && 
                     newData.child('lat').isNumber() && 
                     newData.child('lng').isNumber() &&
                     newData.child('lat').val() >= -90 && 
                     newData.child('lat').val() <= 90 &&
                     newData.child('lng').val() >= -180 && 
                     newData.child('lng').val() <= 180"
      }
    }
  }
}
```

### Auto-delete Old Data

Tambahkan di Firebase Console → Realtime Database → Rules:

```json
{
  "rules": {
    "locations": {
      "$sessionId": {
        ".read": true,
        ".write": true,
        ".indexOn": ["timestamp"],
        ".validate": "newData.hasChildren(['lat', 'lng', 'timestamp'])"
      }
    }
  }
}
```

Lalu setup Cloud Function untuk cleanup (opsional):

```javascript
// functions/index.js
const functions = require('firebase-functions');
const admin = require('firebase-admin');
admin.initializeApp();

exports.cleanupOldLocations = functions.pubsub
  .schedule('every 24 hours')
  .onRun(async (context) => {
    const db = admin.database();
    const ref = db.ref('locations');
    const now = Date.now();
    const cutoff = now - (24 * 60 * 60 * 1000); // 24 jam

    const snapshot = await ref.once('value');
    const updates = {};
    
    snapshot.forEach(child => {
      if (child.val().timestamp < cutoff) {
        updates[child.key] = null;
      }
    });

    return ref.update(updates);
  });
```

## 🐛 Troubleshooting

### "Firebase belum siap"
- Pastikan konfigurasi Firebase sudah benar
- Cek console browser untuk error details

### "Izin lokasi ditolak"
- Aktifkan location permission di browser settings
- Chrome: Settings → Privacy → Site Settings → Location

### "Lokasi tidak tersedia"
- Aktifkan GPS di device
- Pastikan tidak dalam mode Airplane
- Test di outdoor untuk sinyal GPS lebih baik

### Map tidak muncul
- Periksa koneksi internet
- Cek browser console untuk CORS errors
- Google Maps embed mungkin diblokir firewall

## 📊 Firebase Usage Limits (Free Tier)

- **Realtime Database**: 1GB storage, 10GB/month download
- **Simultaneous connections**: 100 concurrent
- **Operations**: Unlimited reads/writes

Untuk traffic tinggi, upgrade ke Blaze Plan (pay-as-you-go).

## 🎨 Customization

### Ganti Warna

Edit CSS variables di `<style>`:

```css
:root {
  --color-info-bg: #e6f1fb;  /* Biru untuk tombol primary */
  --color-success-bg: #eaf3de;  /* Hijau untuk status live */
  --color-danger-bg: #fcebeb;  /* Merah untuk tombol stop */
}
```

### Ganti Interval Update

Di `startSharing()` function, ubah `maximumAge`:

```javascript
{
  enableHighAccuracy: true,
  maximumAge: 5000,  // Update tiap 5 detik (default)
  timeout: 15000
}
```

## 📝 License

MIT License - bebas dipakai untuk project pribadi atau komersial.

## 🤝 Contributing

Pull requests welcome! Untuk perubahan besar, buka issue dulu untuk diskusi.

## ⚡ Deployment Checklist

- [ ] Firebase project created
- [ ] Realtime Database enabled
- [ ] Security rules configured
- [ ] Config updated in index.html
- [ ] GitHub repo created
- [ ] Deployed to Cloudflare Pages
- [ ] Test di mobile device
- [ ] Test sharing link ke device lain

## 📞 Support

Jika ada masalah, buka issue di GitHub atau contact via email.

---

**Made with ❤️ for seamless location sharing**
