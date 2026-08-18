# Dokumentasi API Tarkara

Base URL: `https://<host>/api/v1`

Dokumentasi interaktif (Swagger, ReDoc, dan skema OpenAPI) **sengaja dinonaktifkan pada production**. Membiarkan `/docs` terbuka memberi penyerang peta lengkap seluruh endpoint beserta bentuk payload-nya secara cuma-cuma. Berkas ini menggantikan fungsi tersebut untuk keperluan dokumentasi dan penilaian.

## Autentikasi

Seluruh endpoint yang dilindungi mengharapkan header:

```http
Authorization: Bearer <access_token>
```

Token adalah JWT berumur pendek yang terikat pada `issuer` dan `audience` tertentu. Pada aplikasi web resmi, **token ini tidak pernah disimpan di peramban**. Lapisan *Backend-for-Frontend* pada frontend Next.js menyimpannya dalam cookie `HttpOnly` dan melampirkannya di sisi server. Peramban hanya berbicara dengan origin-nya sendiri.

## Batas Laju (Rate Limit)

Setiap endpoint dibatasi per alamat IP klien asli. Nilai `X-Forwarded-For` hanya dipercaya bila permintaan datang dari CIDR proxy yang terdaftar pada `TRUSTED_PROXY_IPS` — tanpa pemeriksaan ini, penyerang cukup memalsukan header tersebut untuk melewati seluruh pembatasan.

Melebihi batas menghasilkan `429 Too Many Requests` beserta pesan yang ramah bagi pengguna.

---

## Health

| Method | Endpoint | Auth | Limit |
| :---- | :---- | :---- | :---- |
| `GET` | `/health` | — | — |

Memeriksa status layanan. Berguna untuk menghangatkan instance sebelum demo agar tidak terkena *cold start*.

---

## Auth — `/api/v1/auth`

| Method | Endpoint | Auth | Limit | Keterangan |
| :---- | :---- | :---- | :---- | :---- |
| `POST` | `/register` | — | 3/menit | Mendaftarkan email dan mengirim OTP. |
| `POST` | `/verify-otp` | — | 5/menit | Memverifikasi OTP registrasi, mengembalikan token. |
| `POST` | `/resend-otp` | — | 2/menit | Mengirim ulang OTP. Ada pula *cooldown* 60 detik di basis data. |
| `POST` | `/login` | — | 5/menit | Masuk dengan email dan kata sandi. |
| `POST` | `/demo` | — | 10/jam | Membuat akun demo sementara yang terisolasi. |
| `GET` | `/me` | Wajib | — | Profil pengguna yang sedang masuk. |
| `POST` | `/forgot-password` | — | 3/menit | Memulai pemulihan kata sandi via OTP. |
| `POST` | `/verify-reset-otp` | — | 5/menit | Memverifikasi OTP pemulihan sebelum penggantian sandi. |
| `POST` | `/reset-password` | — | 5/menit | Menetapkan kata sandi baru. |

**Catatan keamanan.** Respons registrasi dinormalisasi sehingga tidak membocorkan apakah sebuah email sudah terdaftar — pembeda respons adalah *user enumeration*. OTP disimpan dalam bentuk *hash* ber-*pepper* sisi server, sehingga basis data yang bocor sekalipun tidak menyerahkan kode yang dapat dipakai.

---

## Sessions — `/api/v1/sessions`

| Method | Endpoint | Auth | Limit | Keterangan |
| :---- | :---- | :---- | :---- | :---- |
| `POST` | `/start` | Wajib | 20/jam | Memulai sesi baru. Mengembalikan `201`. |
| `GET` | `/` | Wajib | — | Daftar sesi milik pengguna. |
| `POST` | `/{id}/message` | Wajib | 20/menit | Mengirim giliran bicara. Respons berupa aliran **SSE**. |
| `POST` | `/{id}/evaluate` | Wajib | 5/menit | Meminta evaluasi dari Professor Agent. |
| `GET` | `/{id}/transcript` | Wajib | — | Transkrip lengkap sesi. |

**Catatan keamanan.** Kepemilikan sesi diperiksa ulang di server pada setiap endpoint — menebak `id` milik orang lain tidak memberikan akses. Persona divalidasi terhadap *allowlist* sisi server dan *constraint* PostgreSQL, sehingga nilai persona tidak dapat ditambah melalui Inspect Element maupun permintaan manual. Giliran bicara paralel pada satu sesi ditolak agar dua permintaan tidak berlomba merusak satu percakapan.

`POST /{id}/message` mengembalikan `text/event-stream`. Bila klien memutus koneksi, proses generasi dihentikan agar token LPU tidak terbuang.

---

## Voice — `/api/v1/voice`

| Method | Endpoint | Auth | Limit | Keterangan |
| :---- | :---- | :---- | :---- | :---- |
| `POST` | `/transcribe` | Wajib | 10/menit | Speech-to-Text melalui Groq Whisper. |
| `POST` | `/speak` | Wajib | 20/menit | Text-to-Speech melalui Microsoft Edge TTS. |

`/transcribe` menerima `multipart/form-data` berisi audio dari `MediaRecorder`. Tipe MIME dan ukuran divalidasi sebelum audio diteruskan ke transcriber; parameter codec pada MIME peramban (misalnya `audio/webm;codecs=opus`) diterima.

`/speak` mengembalikan `audio/mpeg` sebagai *raw stream*, bukan JSON ber-*base64*, sehingga klien tidak menanggung beban dekode tambahan.

---

## Bentuk Kesalahan

Kesalahan dikembalikan sebagai JSON dengan pesan yang aman ditampilkan kepada pengguna. Jejak tumpukan (*stack trace*), nama tabel, dan lintasan berkas internal tidak pernah diteruskan ke klien — informasi semacam itu mempercepat kerja penyerang tanpa membantu pengguna sah.

| Kode | Arti |
| :---- | :---- |
| `400` | Permintaan tidak valid (audio rusak, transkrip terlalu pendek). |
| `401` | Token hilang, kedaluwarsa, atau tidak sah. |
| `403` | Terautentikasi, tetapi sumber daya bukan milik pengguna tersebut. |
| `404` | Sesi tidak ditemukan. |
| `409` | Giliran bicara paralel pada sesi yang sama ditolak. |
| `429` | Batas laju terlampaui. |
| `503` | Layanan hulu tidak tersedia; jalur *fallback* aktif. |
