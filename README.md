# Notification API & Web Admin (Flask + MySQL)

Backend REST API dan dashboard Web Admin berbasis **Python Flask**, **MySQL**, dan **Firebase Cloud Messaging (FCM)** untuk mengelola data pengguna, token perangkat, serta pengiriman dan riwayat *push notification*.

| Nama | NIM | Kelas | Institusi |
| :--- | :--- | :--- | :--- |
| Aditya Ramadhan Khiang | 1124160084 | TI24-P SE 2 | Institut Bina Sarana Global |

---

## Struktur Proyek

```text
notification_api/
├── app.py                        # Entry point server Flask
├── config.py                     # Konfigurasi environment (.env)
├── db.py                         # Koneksi & query MySQL
├── auth.py                       # Autentikasi X-API-Key & Firebase Token
├── fcm.py                        # Pengiriman notifikasi via FCM HTTP v1
├── routes/                       # Endpoint REST API & halaman Web Admin
├── templates/ & static/          # Antarmuka dashboard Web Admin
├── schema.sql & seed.sql         # Struktur database & data awal pengguna
├── API_Postman_Collection.json   # Koleksi pengujian endpoint Postman
├── bukti-berhasil.png            # Screenshot bukti pengujian berhasil
└── README.md                     # Dokumentasi proyek
```

---

## Cara Instalasi & Menjalankan

1. **Setup Database MySQL (XAMPP)**
   - Nyalakan **Apache** dan **MySQL** di XAMPP Control Panel.
   - Buka `http://localhost/phpmyadmin`, lalu **Import** file `schema.sql` dan `seed.sql` untuk membuat database `kampus_notif`.

2. **Konfigurasi `.env` & Firebase**
   - Salin `.env.example` menjadi `.env`, lalu isi `ADMIN_API_KEY` dengan kunci admin pilihanmu.
   - Simpan file *Service Account Key* dari Firebase Console ke dalam folder ini dengan nama `service-account.json`.

3. **Instal Library & Jalankan Server**
   ```bash
   py -m venv venv
   venv\Scripts\activate
   pip install -r requirements.txt
   python app.py
   ```

---

## Cara Penggunaan

### 1. Web Admin (`http://localhost:5000`)
1. Buka `http://localhost:5000` di browser.
2. Masukkan nilai **`ADMIN_API_KEY`** (sesuai isi `.env`) pada kolom **API Key admin** di pojok kanan atas, lalu klik **Simpan**.
3. Gunakan menu navigasi yang tersedia:
   - **Kirim Notifikasi:** Pilih target (`Satu user`, `Semua user`, atau `Topic`), isi judul dan pesan, lalu klik **Kirim Notifikasi**.
   - **Data User:** Cari, filter, edit, atau hapus data pengguna.
   - **Device:** Pantau daftar perangkat dan FCM token terdaftar.
   - **Riwayat:** Cek log pengiriman notifikasi dan status baca penerima.

### 2. Pengujian API di Postman
1. Buka **Postman** $\rightarrow$ klik **Import** $\rightarrow$ pilih file `API_Postman_Collection.json`.
2. Buka tab **Variables** pada collection tersebut, isi `base_url` (`http://localhost:5000`) dan `api_key` (sesuai `.env`), lalu klik **Save**.
3. Pilih endpoint yang ingin diuji dan klik **Send**.

---

## Daftar Endpoint Utama

| Akses | Header | Endpoint | Fungsi |
| :--- | :--- | :--- | :--- |
| **Umum** | – | `GET /api/health` | Cek status server |
| **Admin** | `X-API-Key` | `GET /api/stats` | Ringkasan statistik dashboard |
| **Admin** | `X-API-Key` | `GET /api/users`, `GET/PUT/DELETE /api/users/<id>` | Kelola data pengguna |
| **Admin** | `X-API-Key` | `GET /api/prodi` | Daftar program studi |
| **Admin** | `X-API-Key` | `GET /api/devices`, `DELETE /api/devices/<id>` | Kelola token perangkat |
| **Admin** | `X-API-Key` | `GET/POST /api/notifications`, `GET /api/notifications/<id>` | Kirim & lihat riwayat notifikasi |
| **Mobile** | `Bearer <Token>` | `POST /api/me/login`, `GET/PUT /api/me` | Login & profil pengguna mobile |
| **Mobile** | `Bearer <Token>` | `POST/DELETE /api/me/devices` | Daftar & hapus token device |
| **Mobile** | `Bearer <Token>` | `GET /api/me/notifications`, `PATCH .../read` | Kotak masuk & tandai dibaca |

> **Catatan:** File `.env` dan `service-account.json` bersifat rahasia dan sudah dikecualikan melalui `.gitignore`.

---

## Bukti Pengujian

![Bukti Pengujian Berhasil](bukti-berhasil.png)