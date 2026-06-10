# 💬 IFOE-CHAT

> Aplikasi chat real-time berbasis room dengan tampilan modern dan fitur admin panel.

![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat&logo=express&logoColor=white)
![Socket.io](https://img.shields.io/badge/Socket.io-010101?style=flat&logo=socketdotio&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=flat&logo=firebase&logoColor=black)

---

## ✨ Fitur

- 🔐 **Autentikasi** — Register & login dengan password ter-hash (SHA-256)
- 🏠 **Room System** — Buat room baru atau masuk ke room dengan kode unik
- 💬 **Real-time Chat** — Pesan terkirim secara instan menggunakan Socket.io
- 📎 **Kirim File** — Support pengiriman gambar dan file dalam chat
- 📍 **Bagikan Lokasi** — Kirim lokasi langsung dari browser
- 🟢 **Status Online** — Lihat siapa saja yang sedang aktif di room
- ⌨️ **Typing Indicator** — Notifikasi saat pengguna sedang mengetik
- 🗑️ **Hapus Pesan** — Hapus pesan milik sendiri
- 🛡️ **Admin Panel** — Dashboard untuk kelola user, room, dan pesan

---

## 🛠️ Tech Stack

| Layer        | Teknologi             |
| ------------ | --------------------- |
| Backend      | Node.js, Express      |
| Real-time    | Socket.io             |
| Database     | Firebase Firestore    |
| Auth Storage | Firebase Admin SDK    |
| Frontend     | HTML, CSS, Vanilla JS |

---

## 🚀 Cara Menjalankan Lokal

### 1. Clone repo ini

```bash
git clone https://github.com/username/ifoe-chat.git
cd ifoe-chat
```

### 2. Install dependencies

```bash
npm install
```

### 3. Setup Firebase

- Buat project di [Firebase Console](https://console.firebase.google.com/)
- Aktifkan **Firestore Database**
- Buat **Service Account** → download file JSON credentials nya
- Buat file `.env` di root project:

```env
FIREBASE_PROJECT_ID=your_project_id
FIREBASE_PRIVATE_KEY_ID=your_private_key_id
FIREBASE_PRIVATE_KEY="-----BEGIN PRIVATE KEY-----\nYOUR_KEY\n-----END PRIVATE KEY-----\n"
FIREBASE_CLIENT_EMAIL=your_service_account@your_project.iam.gserviceaccount.com
FIREBASE_CLIENT_ID=your_client_id
FIREBASE_CLIENT_CERT_URL=https://www.googleapis.com/robot/v1/metadata/x509/your_service_account%40your_project.iam.gserviceaccount.com
```

### 4. Jalankan server

```bash
node server.js
```

### 5. Buka di browser

```
http://localhost:3000
```

---

## 📁 Struktur Project

```
ifoe-chat/
├── public/
│   ├── index.html       # Halaman login & register
│   ├── chat.js          # Logic frontend chat
│   ├── admin.html       # Admin panel
│   └── style.css        # Styling
├── server.js            # Backend utama
├── create-admin.js      # Script buat akun admin
├── .env.example         # Template environment variables
└── package.json
```

---

## 🛡️ Admin Panel

Akses admin panel di `/admin.html`. Untuk membuat akun admin, jalankan:

```bash
node create-admin.js
```

Fitur admin:

- Lihat statistik (total user, pesan, room aktif)
- Ban / unban / suspend user
- Kick user dari room
- Hapus room atau pesan tertentu
- Audit log semua aksi admin

---

## ⚠️ Catatan

- File `.env` dan `serviceAccountKey.json` **tidak ikut di-push** ke GitHub demi keamanan
- Gunakan `.env.example` sebagai template untuk setup di lokal
