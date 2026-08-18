# Tarkara Backend

Tarkara adalah *backend* API berbasis *async-first* yang dibangun dengan **FastAPI** untuk mengorkestrasi sistem Agen AI Ganda (Siswa & Profesor). Sistem ini dirancang dengan standar *Software Reliability Engineering* (SRE) untuk memastikan latensi rendah, konkurensi tinggi, dan ketahanan data tingkat *Enterprise* (*Zero Data Loss*).

Repository ini merupakan pasangan dari [Tarkara Frontend](https://github.com/ItsBayyyy/cogni-fe), aplikasi Next.js yang menangani antarmuka pengguna, alur suara, dan lapisan *Backend-for-Frontend*.

## Relevansi dengan Tema PIXEL

> **Subtema yang dipilih: Platform Pembelajaran Digital yang Aman dan Inovatif.**

Sesi belajar adalah data pribadi. Saat pengguna menjelaskan ulang sebuah konsep dengan suaranya sendiri, yang terekam bukan hanya audio — melainkan juga **apa yang belum ia pahami** dan bagaimana ia terdengar ketika keliru. Tarkara memperlakukan rekaman dan transkrip tersebut sebagai data sensitif, bukan sebagai *log* biasa.

Karena itu keamanan pada proyek ini bukan lapisan tambahan di akhir, melainkan batasan arsitektural sejak awal:

| Keputusan arsitektur | Informasi yang dilindungi |
| :---- | :---- |
| Token sesi tidak pernah masuk ke JavaScript peramban (pola *Backend-for-Frontend*, cookie `HttpOnly`) | Identitas dan sesi pengguna |
| Persona divalidasi oleh *allowlist* di server dan *constraint* PostgreSQL | Integritas instruksi AI dari manipulasi klien |
| *Fallback* lokal dienkripsi Fernet dan *fail-closed* bila kunci tidak ada | Transkrip saat basis data utama gagal |
| OTP di-*hash* dengan *pepper* sisi server, dibatasi laju per IP asli | Kredensial dan proses pemulihan akun |
| Dokumentasi API dinonaktifkan di *production* | Permukaan serangan dan bentuk *payload* |

Seluruh kontrol di atas didokumentasikan secara terbuka kepada pengguna pada halaman `/security` di aplikasi frontend, termasuk **batas dari yang kami klaim** — sebagai bentuk literasi digital, bukan pemasaran.

## Dokumentasi Pendukung

* [Dokumentasi API](docs/API.md) — seluruh endpoint, batas laju, bentuk kesalahan, dan catatan keamanan per grup rute.
* [Alur Pengguna & Arsitektur](https://github.com/ItsBayyyy/cogni-fe/blob/main/docs/USER-FLOW.md) — diagram alur di sisi frontend.

## Fitur Utama

### Sistem Multi-Agen (Dual AI)
* **Student Agent:** Menggunakan model `llama-3.1-8b-instant` via **Groq** untuk respons super cepat. Menggunakan antarmuka *Server-Sent Events* (SSE) untuk mengalirkan (*stream*) teks secara *real-time* ke klien.
* **Professor Agent:** Menggunakan model `llama-3.3-70b-versatile`. Memanfaatkan format `json_object` dan `temperature=0.0` murni untuk memberikan evaluasi logis dari sesi obrolan tanpa risiko halusinasi format.

### Ketahanan Tingkat Enterprise (SRE Best Practices)
* **Zero Data Loss Architecture:** Semua transaksi *database* menggunakan sistem antrean.
* **Smart Retry & Exponential Backoff:** Mekanisme pemulihan otomatis saat *database* (Supabase) mengalami *timeout* atau gangguan jaringan.
* **Encrypted SQLite Fallback:** Jika database utama gagal, payload fallback dienkripsi dengan Fernet sebelum ditulis ke SQLite. Fallback dinonaktifkan secara fail-closed bila kunci enkripsi tidak dikonfigurasi.
* **Logical UNION Aggregation:** Saat *database* utama *down*, layanan agregator tetap mampu menyajikan riwayat obrolan secara utuh kepada pengguna dengan menggabungkan data lokal dan *cloud*.
* **Graceful Disconnects:** Proses generasi AI (penggunaan token LPU) akan dihentikan secara otomatis jika klien/pengguna terputus dari koneksi.

### Pemrosesan Suara Asinkronus
* **Speech-to-Text (STT):** Integrasi **Groq Whisper** untuk transkripsi audio nyaris instan.
* **Text-to-Speech (TTS):** Integrasi **Microsoft Edge TTS** menghasilkan *output* `audio/mpeg` *raw stream*, mengeliminasi *overhead* pemrosesan JSON di sisi klien.

## Tech Stack

* **Framework:** FastAPI, Uvicorn, Pydantic
* **AI & LLM:** Groq API (Llama 3.1 & 3.3, Whisper)
* **Voice:** Microsoft Edge TTS
* **Database:** Supabase (PostgreSQL), SQLite (via `aiosqlite`)
* **Testing:** Pytest, Pytest-Asyncio

## Prasyarat & Instalasi

1. **Clone repository ini:**
   ```bash
   git clone https://github.com/ItsBayyyy/cogni-be.git
   cd cogni-be
   ```

2. **Buat Virtual Environment & Install Dependencies:**
   ```bash
   python -m venv venv
   source venv/bin/activate  # Di Windows: venv\Scripts\activate
   pip install -r requirements.txt
   ```

3. **Konfigurasi Environment Variables:**
   Salin file `.env.example` menjadi `.env` dan isi kunci API Anda.
   ```bash
   cp .env.example .env
   ```
   Wajib isi `GROQ_API_KEY`, `DATABASE_URL`, `JWT_SECRET`, dan `OTP_PEPPER`.
   Gunakan secret manager pada production; jangan menyalin nilai dari contoh atau Git history.
   Isi `FALLBACK_ENCRYPTION_KEY` jika encrypted SQLite fallback digunakan.

## Menjalankan Server

Gunakan Uvicorn untuk menjalankan aplikasi dalam mode *development*:

```bash
uvicorn main:app --reload
```

Aplikasi akan berjalan di `http://localhost:8000`.
Swagger, ReDoc, dan OpenAPI schema dinonaktifkan. Aktifkan hanya pada environment development yang terisolasi bila benar-benar diperlukan.

## Akses Demo untuk Penilaian

Tidak ada kredensial statis yang dibagikan di repository ini — kredensial bersama yang tertulis di README publik justru merupakan kerentanan.

Sebagai gantinya, buka aplikasi frontend, masuk ke halaman *login*, lalu pilih **“Continue as demo judge”**. Tombol tersebut membuat **akun sementara yang terisolasi** dengan datanya sendiri, sehingga setiap penilai mendapat lingkungan bersih tanpa saling melihat data.

Mekanisme ini dikendalikan variabel `DEMO_LOGIN_ENABLED=true` pada environment **backend**, dan dapat dimatikan sewaktu-waktu tanpa mengubah kode.

Alternatifnya, registrasi normal juga tersedia: daftar dengan email aktif, lalu masukkan kode OTP yang dikirim melalui email.

## Menjalankan Pengujian (Chaos Engineering)

Proyek ini dilengkapi dengan skenario *Chaos Testing* untuk memvalidasi ketahanan sistem (SRE Fallback) saat *database* Supabase mati total.

Pastikan file `pytest.ini` sudah tersedia di *root directory*, lalu jalankan:

```bash
pytest tests/ -v -s
```

Jika berhasil, Anda akan melihat log asinkronus yang menunjukkan proses percobaan ulang (*retry*) dan penyelamatan data asinkronus (*fallback*) ke SQLite.

## Struktur Direktori Utama

```text
├── app/
│   ├── agents/          # Logika spesifik AI (Student & Professor)
│   ├── api/v1/          # Endpoints & Routers (Session, Voice, Health)
│   ├── core/            # Konfigurasi Pydantic & Sistem
│   ├── integrations/    # Klien eksternal (Groq, Edge TTS, Supabase)
│   ├── schemas/         # Validasi Input/Output Pydantic
│   └── services/        # Logika Bisnis & Transaksi Database (SRE Layer)
├── tests/               # Unit testing & Chaos testing
├── main.py              # Entry point FastAPI & Lifespan events
├── pytest.ini           # Konfigurasi Pytest
└── requirements.txt     # Daftar dependensi library
```
