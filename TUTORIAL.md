# A31 Board Pro — Tutorial Setup untuk Pemula

Panduan ini mengajak Anda dari **file kosong** sampai aplikasi **A31 Board Pro** hidup di internet, ter-install seperti aplikasi di HP/laptop, dan **datanya tersimpan & tersinkron** lewat akun Google Anda (Firebase).

Tidak perlu bisa ngoding. Ikuti langkah demi langkah. Total waktu ± 20–30 menit. **Semua gratis.**

Ada **satu** tempat di file `index.html` yang perlu Anda edit sendiri (menempel kode Firebase). Itu ada di **Bagian 3**, dan sudah dijelaskan baris berapa persisnya.

---

## Daftar file yang Anda punya

Simpan semua file ini dalam **satu folder** di komputer (misalnya folder bernama `A31-Board`):

| File | Fungsi |
|---|---|
| `index.html` | **Aplikasinya** (semua ada di sini) |
| `manifest.json` | Info agar bisa di-install seperti app |
| `sw.js` | Membuat app jalan offline |
| `firebase.json` | Pengaturan hosting Firebase |
| `database.rules.json` | Aturan keamanan data |
| `favicon.png`, `apple-touch-icon.png`, `icon-192.png`, `icon-512.png`, `icon-512-maskable.png` | Ikon aplikasi |
| `TUTORIAL.md` | File ini |

> Aplikasi sekarang **kosong** (tanpa data contoh). Compass sudah punya 8 area (Spiritual, Family, Career, dst.) tapi belum ada target/tugas — Anda isi sendiri nanti.

---

## Peta besar (biar tidak bingung)

Kita akan melakukan 5 hal berurutan:

1. **Firebase** — buat "gudang data" online + login Google (Bagian 1 & 2)
2. **Edit `index.html`** — tempel kode koneksi Firebase (Bagian 3) ← *satu-satunya bagian ngedit*
3. **GitHub** — taruh file di internet (Bagian 4)
4. **Nyalakan di internet** (GitHub Pages) + izinkan login (Bagian 5)
5. **Install ke HP/laptop** (Bagian 6)

---

# BAGIAN 1 — Buat "gudang data" Firebase

Firebase itu layanan gratis dari Google untuk menyimpan data aplikasi.

### 1.1 Buat project
1. Buka **https://console.firebase.google.com**
2. Login pakai akun Google Anda.
3. Klik **Add project** (Tambah project).
4. Beri nama, misalnya `a31-board` → **Continue**.
5. Layar Google Analytics muncul → **matikan** togglenya (tidak perlu) → **Create project**.
6. Tunggu sebentar → **Continue**.

### 1.2 Nyalakan Login Google
1. Menu kiri: **Build → Authentication** → klik **Get started**.
2. Tab **Sign-in method** → **Add new provider** → pilih **Google**.
3. Geser tombol **Enable** ke ON.
4. Di "Project support email", pilih email Anda.
5. **Save**.

### 1.3 Nyalakan database (Realtime Database)
1. Menu kiri: **Build → Realtime Database** → **Create Database**.
2. Pilih lokasi server terdekat (misalnya **Singapore**) → **Next**.
3. Pilih **Start in locked mode** (aman — nanti kita atur aturannya) → **Enable**.
4. Setelah muncul, **lihat baris URL di atas** — bentuknya seperti:
   `https://a31-board-default-rtdb.asia-southeast1.firebasedatabase.app`
   👉 **Catat/salin URL ini**, nanti dipakai di Bagian 3.

---

# BAGIAN 2 — Ambil "kunci koneksi" (Firebase config)

Ini kode kecil yang menghubungkan aplikasi Anda ke gudang data tadi.

1. Klik ikon **⚙️ (gerigi)** di kiri atas → **Project settings**.
2. Scroll ke bawah ke bagian **Your apps**.
3. Klik ikon web berbentuk **`</>`**.
4. App nickname: ketik `a31-board` → **Register app**.
   (Jangan centang "Firebase Hosting" di sini — nanti saja.)
5. Muncul kode yang berisi `const firebaseConfig = { ... }`.
6. **Salin seluruh isi di dalam kurung kurawal `{ ... }`** — Anda akan menempelnya di Bagian 3.

Contoh bentuknya (punya Anda angkanya beda):
```
const firebaseConfig = {
  apiKey: "AIzaSyD..............",
  authDomain: "a31-board.firebaseapp.com",
  databaseURL: "https://a31-board-default-rtdb.asia-southeast1.firebasedatabase.app",
  projectId: "a31-board",
  storageBucket: "a31-board.appspot.com",
  messagingSenderId: "6275........",
  appId: "1:6275........:web:......."
};
```

> ⚠️ Kalau di kode yang Anda salin **tidak ada baris `databaseURL`**, tambahkan sendiri pakai URL yang Anda catat di langkah **1.3 poin 4**.

---

# BAGIAN 3 — Edit `index.html` (menempel config) — INI YANG DIEDIT

Buka file **`index.html`** dengan editor teks. Yang paling mudah untuk pemula:
**[Visual Studio Code](https://code.visualstudio.com)** (gratis) — buka file, dan di kiri bawah ada nomor baris. Atau pakai Notepad biasa juga bisa.

### Yang harus diganti: **baris 786 sampai 794**

Cari bagian ini (dekat atas file, di bawah tulisan `>>> TEMPEL FIREBASE CONFIG ANDA DI SINI <<<`):

**SEBELUM (baris 786–794) — bentuk aslinya begini:**
```javascript
const firebaseConfig = {
  apiKey: "GANTI_DENGAN_API_KEY_ANDA",
  authDomain: "GANTI.firebaseapp.com",
  databaseURL: "https://GANTI-default-rtdb.firebasedatabase.app",
  projectId: "GANTI",
  storageBucket: "GANTI.appspot.com",
  messagingSenderId: "GANTI",
  appId: "GANTI"
};
```

**SESUDAH — ganti dengan punya Anda (dari Bagian 2):**
```javascript
const firebaseConfig = {
  apiKey: "AIzaSyD..............",
  authDomain: "a31-board.firebaseapp.com",
  databaseURL: "https://a31-board-default-rtdb.asia-southeast1.firebasedatabase.app",
  projectId: "a31-board",
  storageBucket: "a31-board.appspot.com",
  messagingSenderId: "6275........",
  appId: "1:6275........:web:......."
};
```

**Aturan penting saat mengganti:**
- Ganti **hanya** teks di dalam tanda kutip `"..."`. Jangan hapus tanda kutip, koma, atau titik-koma.
- Baris paling atas `const firebaseConfig = {` dan baris paling bawah `};` **jangan diubah**.
- Pastikan tetap ada **7 baris** di dalamnya (apiKey, authDomain, databaseURL, projectId, storageBucket, messagingSenderId, appId).
- Pastikan **`databaseURL` terisi** (ini yang bikin sinkron jalan).

Cara cepat memastikan Anda benar: kata **"GANTI"** tidak boleh tersisa satu pun. Kalau masih ada "GANTI", aplikasi jalan mode lokal saja (tanpa sinkron).

**Simpan file** (Ctrl+S / Cmd+S). Selesai — ini satu-satunya bagian yang perlu Anda edit.

> Tenang, `apiKey` Firebase memang **boleh terlihat publik** — itu normal dan aman. Keamanan data dijaga oleh "aturan database" (file `database.rules.json`), bukan dengan menyembunyikan apiKey.

---

# BAGIAN 4 — Upload ke GitHub

GitHub adalah tempat menyimpan file di internet secara gratis.

### 4.1 Buat akun & repository
1. Buka **https://github.com** → **Sign up** (kalau belum punya akun).
2. Setelah login, klik tombol **+** di kanan atas → **New repository**.
3. Repository name: `A31-Board` (bebas).
4. Pilih **Public**.
5. **Jangan** centang "Add a README".
6. Klik **Create repository**.

### 4.2 Upload file (cara termudah: lewat browser)
1. Di halaman repository yang baru dibuat, klik link **uploading an existing file**
   (atau tombol **Add file → Upload files**).
2. **Seret semua file** dari folder `A31-Board` Anda ke area upload:
   `index.html`, `manifest.json`, `sw.js`, `firebase.json`, `database.rules.json`,
   dan semua file ikon `.png`.
3. Di kolom bawah, ketik pesan singkat (misalnya `upload awal`).
4. Klik **Commit changes**.

> Kalau nanti Anda mengubah `index.html` lagi, tinggal **Add file → Upload files** lagi dan timpa file lama — versi baru otomatis menggantikan.

---

# BAGIAN 5 — Nyalakan di internet (GitHub Pages) + izinkan login

### 5.1 Aktifkan GitHub Pages
1. Di repository, klik tab **Settings**.
2. Menu kiri: **Pages**.
3. Bagian **Source**: pilih **Deploy from a branch**.
4. **Branch**: pilih **main**, folder **/ (root)** → **Save**.
5. Tunggu 1–2 menit, lalu refresh halaman. Akan muncul alamat seperti:
   **`https://NAMA-ANDA.github.io/A31-Board/`**
   👉 **Salin alamat ini** — inilah link aplikasi Anda.

### 5.2 Izinkan login Google di alamat itu
Firebase perlu tahu bahwa alamat GitHub Pages Anda boleh dipakai untuk login.

1. Kembali ke **Firebase Console → Build → Authentication → Settings**
   (tab **Settings**, bukan Sign-in method).
2. Cari bagian **Authorized domains** → **Add domain**.
3. Ketik **hanya nama domainnya** (tanpa https dan tanpa /A31-Board):
   `NAMA-ANDA.github.io`
4. **Add**.

### 5.3 Pasang aturan keamanan database (WAJIB — ini penyebab error PERMISSION_DENIED)
Aplikasi ini punya **login Google** (disarankan) dan **mode solo** (opsional).
Aturannya harus mengizinkan keduanya. Kalau langkah ini dilewati, akan muncul
error **PERMISSION_DENIED** dan data tidak tersimpan ke server (hanya lokal).

1. Buka **Firebase Console → Build → Realtime Database → tab Rules**.
2. Hapus isi yang ada, ganti dengan ini **persis**:
   ```json
   {
     "rules": {
       "users": {
         "solo": {
           ".read": true,
           ".write": true
         },
         "$uid": {
           ".read": "auth != null && ('u_' + auth.uid) == $uid",
           ".write": "auth != null && ('u_' + auth.uid) == $uid"
         }
       }
     }
   }
   ```
   (Isinya sama dengan file `database.rules.json` yang terbaru.)
3. Klik **Publish**.

**Arti aturan ini:**
- Kalau Anda **login Google**, data Anda tersimpan di `users/u_<id-akun-Anda>` dan **hanya Anda** yang bisa membaca/menulisnya — aman & tidak bisa ditimpa akun lain.
- **Mode solo** (`users/solo`) terbuka bagi siapa saja yang tahu URL database — hanya untuk 1 perangkat, jangan dipakai bila Anda ingin data terkunci.

> **Untuk mencegah data saling menimpa antar HP & web: gunakan Login Google di semua perangkat** (akun yang sama). Aplikasi kini juga punya pengaman timestamp: perangkat tidak akan menimpa data server sebelum menerima data terbaru lebih dulu.

### 5.4 Coba!
1. Buka alamat `https://NAMA-ANDA.github.io/A31-Board/` di browser. Muncul **layar login**.
2. Klik **Login dengan Google** → pilih akun Anda. (Untuk sinkron antar perangkat, ini yang disarankan.)
3. Kalau berhasil, masuk ke aplikasi dan status di **Setting → Status sinkron** hijau **Tersinkron**.
4. Tambah satu tugas. Buka alamat yang sama **di HP**, **login akun Google yang sama** — tugas Anda muncul di sana juga, dan perubahan di kedua sisi tidak saling menimpa. 🎉

> **Penting soal sinkron:** pakai **akun Google yang sama** di web dan HP. Kalau di satu perangkat Anda memilih "mode solo" dan di perangkat lain login Google, keduanya memakai penyimpanan berbeda dan tidak akan sinkron.

---

# BAGIAN 6 — Install seperti aplikasi

### Di HP Android (Chrome)
- Buka alamat aplikasi → muncul tawaran **"Add to Home screen" / "Install app"** (atau menu ⋮ → Install app). Ikon A31 muncul di layar utama.

### Di iPhone/iPad (WAJIB pakai Safari)
- Buka alamat di **Safari** → tombol **Share** (kotak dengan panah ke atas) → **Add to Home Screen** → **Add**.

### Di Laptop (Chrome/Edge)
- Buka alamat → di ujung kanan address bar ada ikon **install (⊕/monitor)** → klik **Install**. Atau ada tombol **⬇ Install App** di dalam aplikasi.

---

# Kalau ada masalah (Troubleshooting)

**Masih tertulis "Local only", tidak mau "Synced".**
- Berarti config Firebase belum terbaca. Cek Bagian 3: pastikan **tidak ada** kata "GANTI" tersisa, dan `databaseURL` terisi benar. Simpan, upload ulang ke GitHub, tunggu 1–2 menit, refresh.

**Klik Login Google, muncul error "unauthorized domain".**
- Domain belum didaftarkan. Ulangi **Bagian 5.2** — tambahkan `NAMA-ANDA.github.io` di Authorized domains.

**Muncul error "PERMISSION_DENIED" saat menambah tugas.** (paling sering!)
- Security Rules belum di-publish atau masih memakai aturan lama yang butuh login. Buka **Bagian 5.3**, tempel aturan yang **ada blok `"solo"`-nya**, lalu **Publish**. Setelah itu buka aplikasi → **Setting → Status sinkron** → ketuk untuk jalankan **Diagnostik Sinkronisasi**; semua baris harus **DIIZINKAN (✅)**.

**Cek koneksi kapan saja lewat Diagnostik.**
- Di aplikasi: **Setting → Status sinkron** (ada label warna: hijau *Tersinkron*, oranye *Menghubungkan/Offline/Lokal*, merah *Gagal*). Ketuk untuk menguji izin simpan tiap jenis data. Kalau ada yang **DITOLAK**, itu tanda Rules belum benar.

**Login berhasil tapi data tidak tersimpan/tidak sinkron.**
- Aturan database belum dipasang. Ulangi **Bagian 5.3** dan klik **Publish**.

**Ikon aplikasi masih ada logo Chrome kecil menempel.**
- Itu terjadi kalau versi lama masih ter-install. **Hapus** ikon lama dari perangkat, lalu install ulang lewat **Setting → Install Aplikasi**. Ikon baru sudah full (tanpa badge Chrome).

**Tidak muncul pilihan Install.**
- Di Android/Chrome: tunggu beberapa detik setelah halaman dibuka, lalu coba **Setting → Install Aplikasi**, atau menu browser ⋮ → **Install app**. Setelah ter-install, ikonnya muncul di **laci aplikasi (app drawer)**, bukan hanya home screen.
- Di iPhone: hanya bisa lewat **Safari** → tombol Share → **Add to Home Screen**.

**Halaman kosong/putih setelah upload.**
- Biasanya salah edit di Bagian 3 (kutip/koma kehapus). Buka file lagi, pastikan blok `firebaseConfig` persis 7 baris dan diapit `{ ... };`. Atau di browser tekan F12 → tab **Console** untuk lihat pesan error.

**Sudah benar tapi tampilan lama muncul terus.**
- Cache. Di HP/laptop: tutup app, buka lagi. Atau buka di mode Incognito untuk memastikan.

**Ingin ganti akun / logout.**
- Klik **avatar** di pojok kiri atas aplikasi → **Keluar / Logout**.

---

# Ringkasan super singkat (untuk yang sudah paham)

1. Firebase: buat project → Authentication (Google) ON → Realtime Database ON, catat `databaseURL`.
2. Project settings → Web app → salin `firebaseConfig`.
3. `index.html` **baris 786–794**: ganti isi `firebaseConfig` dengan milik Anda (hilangkan semua "GANTI").
4. GitHub: buat repo public → upload semua file.
5. Settings → Pages → branch `main` /root → dapat URL.
6. Firebase → Auth → Settings → Authorized domains → tambah `namaanda.github.io`.
7. Realtime Database → Rules → tempel isi `database.rules.json` → Publish.
8. Buka URL, Login Google → status **Synced** → Install ke perangkat.

Selamat memakai **A31 Board Pro** 🚀
