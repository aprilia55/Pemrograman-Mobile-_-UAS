# Let’s Cook — Aplikasi Resep Masakan Android

 **Laporan Tugas UAS — Pemrograman Mobile**  
 **Developer:** Alfarizki Aprilia Putri  
 **Mata Kuliah:** Pemrograman Mobile  
 **Dosen Pengampu:** Donny Maulana, S.Kom.,M.M.S.I
 
 **Semester:** [3 & 2026]  

---

## 📖 1. Deskripsi Aplikasi

**Let’s Cook** adalah aplikasi Android untuk menampilkan daftar resep masakan dengan detail lengkap (nama, tanggal, gambar, bahan, cara memasak) dan dilengkapi notifikasi pengingat (reminder) sederhana yang muncul secara berkala (setiap 10 menit untuk keperluan demo/tugas UAS).  

Aplikasi menggunakan:  
- **RecyclerView** untuk daftar resep  
- **Intent** untuk buka detail resep  
- **AlarmManager + BroadcastReceiver** untuk schedule notifikasi  
- **NotificationChannel** untuk Android 8+  
- Runtime permission *POST_NOTIFICATIONS* untuk Android 13+  

---

## 🧱 2. Fitur Utama

✨ Fitur aplikasi:  
✔ Daftar resep masakan dengan gambar & tanggal  
✔ Fitur **search** untuk mencari resep berdasarkan nama  
✔ Detail resep lengkap: nama, tanggal, bahan, langkah memasak  
✔ Notifikasi reminder: “Sudah masak apa hari ini?” setiap 10 menit  
✔ Mendukung Android 13+ dengan permission notifikasi  

---

## 📁 3. Struktur Project

```
LetsCook/
├─ app/
│  ├─ src/
│  │  ├─ main/
│  │  │  ├─ java/com/example/letscook/
│  │  │  │  ├─ MainActivity.java
│  │  │  │  ├─ RecipeListActivity.java
│  │  │  │  ├─ RecipeDetailActivity.java
│  │  │  │  ├─ RecipeAdapter.java
│  │  │  │  ├─ Recipe.java
│  │  │  │  ├─ ReminderReceiver.java
│  │  │  ├─ res/
│  │  │  │  ├─ drawable/       → gambar & icon
│  │  │  │  ├─ layout/         → activity XML
│  │  │  │  ├─ mipmap/         → launcher icon
│  │  │  │  ├─ values/         → colors, strings, styles
├─ AndroidManifest.xml
```

---

## 4. Alur Kerja Aplikasi

1. **MainActivity** → Halaman awal dengan logo & tombol *Masuk*  
2. **RecipeListActivity** → Daftar resep tampil, bisa dicari pakai search  
3. Klik card → **RecipeDetailActivity** muncul dengan data lengkap  
4. **Reminder/Notifikasi** muncul setiap 10 menit menggunakan AlarmManager  

---

## 5. Susunan Dokumentasi Aplikasi 

### 🏠 Story Board
![Main Screen](https://github.com/aprilia55/Pemrograman-Mobile-_-UAS/blob/14a648e1edc092862af7ef4d7424f8fb38b6f927/eb99aac9-a948-4bb6-bfd8-28380462ef9f.jpg)

### 📋   Wireframe
![Recipe List](https://github.com/aprilia55/Pemrograman-Mobile-_-UAS/blob/14a648e1edc092862af7ef4d7424f8fb38b6f927/Group%207.png)
### 📄 MockUp 
![Recipe Detail](screenshots/recipe_detail.png)

### Bahasa dan lokasi 
![foto](https://github.com/aprilia55/Pemrograman-Mobile-_-UAS/blob/14a648e1edc092862af7ef4d7424f8fb38b6f927/Group%208%20(1).png)
![foto](https://github.com/aprilia55/Pemrograman-Mobile-_-UAS/blob/14a648e1edc092862af7ef4d7424f8fb38b6f927/Group%207.png)

### 🔔 Notifikasi Reminder  
![Notification](https://github.com/aprilia55/Pemrograman-Mobile-_-UAS/blob/ce8dad4a8e00e19157bfdbbd5fb884c86dcf34f4/WhatsApp%20Image%202026-01-20%20at%2014.04.23.jpeg)

---

## ▶️ 6. Demo Aplikasi

🎥 * [g drive] (https://drive.google.com/file/d/1y4_uhx0OEr9CoooZyJACXWJY_iRr3s2D/view?usp=drivesdk)
---

## 🛠 7. Cara Build & Run

1. Clone repo:

```bash
git clone https://github.com/[username]/LetsCook.git
```
Buka project di Android Studio

Jalankan di emulator atau perangkat Android

Saat aplikasi meminta permission notifikasi, izinkan

Klik Masuk → lihat list resep → klik card → lihat detail

## 8. Catatan

**✔ Notifikasi 10 menit sekali hanya untuk demo/tugas**

**✔ Untuk versi rilis, ubah reminder jadi sekali sehari**

**✔ Notifikasi menggunakan icon ic_launcher supaya build tidak error**

## ✨ 9. Tentang Penulis

**Nama: Aprilia Putri**

**NIM: [312410455]**

**Program Studi: [Teknik Informatika]**

**Mata Kuliah: Pemrograman Mobile** 

## 📎 Lisensi

**📄 Let’s Cook © 2026 — Hak cipta milik developer.**

Gunakan untuk keperluan tugas & pembelajaran.


---








