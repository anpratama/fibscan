# FIBSCAN — Fibonacci 0.786 + FRVP Crypto Scanner

Scanner crypto realtime menggunakan strategi **Fibonacci 0.786 (Golden Zone)** dan **Fixed Range Volume Profile (FRVP)**.

## Fitur
- ✅ **Auto-fetch semua pair USDT** dari Binance (500+ koin) — tidak hardcoded
- ✅ Filter **minimum volume** ($500K / $1M / $5M / $10M / $50M / $100M+)
- ✅ Filter **max pairs** (50 / 100 / 200 / Semua) — diurutkan volume tertinggi
- ✅ **Progress bar realtime** saat scanning (X / total selesai)
- ✅ Harga realtime via **Binance WebSocket** (`!miniTicker@arr`)
- ✅ Candle historis via **Binance REST API** (`/api/v3/klines`)
- ✅ Perhitungan **Fibonacci Retracement** otomatis dari swing high/low
- ✅ Perhitungan **FRVP** — POC, VAH, VAL otomatis
- ✅ **Scoring system** 0–100 berdasarkan confluence Fib + FRVP
- ✅ Auto-refresh harga setiap 60 detik

## Cara Deploy ke Vercel

### Opsi A — Drag & Drop (Termudah, <1 menit)
1. Buka **vercel.com** → login/daftar gratis
2. Klik **"Add New Project"** → **"Deploy without Git"**
3. **Drag & drop folder `fibscan`** ke halaman itu
4. Tunggu ~30 detik → dapat URL seperti `fibscan.vercel.app` ✅

### Opsi B — Via GitHub
```bash
# 1. Buat repo baru di github.com bernama "fibscan"
# 2. Upload: index.html + vercel.json
# 3. vercel.com → Add New Project → Import repo
# 4. Framework: Other (Static) → Deploy
# Bonus: auto re-deploy setiap push ke GitHub
```

### Opsi C — Via Vercel CLI
```bash
npm install -g vercel   # install sekali
cd fibscan/
vercel login
vercel --prod           # deploy!
```

## Cara Jalankan Lokal
```bash
# Buka langsung
open index.html

# Atau pakai server
npx serve .        # http://localhost:3000
python3 -m http.server 8080
```

## Tips Penggunaan
- **Min Vol $1M+, Max 100 pair** = cepat (~2 menit), cukup komprehensif
- **Min Vol $500K+, Max 200 pair** = lebih lengkap (~4 menit)  
- **Min Vol $10M+** = hanya top coins, sangat cepat (~30 detik)
- Gunakan **Timeframe 4H** untuk swing trading, **1D** untuk posisi lebih panjang

## ⚠️ Disclaimer
Bukan saran keuangan. Lakukan DYOR sebelum trading.

Scanner crypto realtime menggunakan strategi **Fibonacci 0.786 (Golden Zone)** dan **Fixed Range Volume Profile (FRVP)**.

## Fitur
- ✅ Harga realtime via **Binance WebSocket** (`!miniTicker@arr`)
- ✅ Candle historis via **Binance REST API** (`/api/v3/klines`)
- ✅ Perhitungan **Fibonacci Retracement** (0 – 1.618) dari swing high/low
- ✅ Perhitungan **FRVP** — POC, VAH, VAL otomatis
- ✅ **Scoring system** 0–100 berdasarkan confluence Fib + FRVP
- ✅ Auto-refresh harga setiap 60 detik
- ✅ Filter sinyal: Strong Buy / Buy / Watch / Neutral

## Cara Deploy ke Vercel

### Opsi A — Via GitHub (Recommended)

1. **Buat repo di GitHub**
   ```
   - Buka github.com → New repository
   - Nama: fibscan
   - Upload file: index.html + vercel.json
   ```

2. **Hubungkan ke Vercel**
   ```
   - Buka vercel.com → Add New Project
   - Import repo GitHub tadi
   - Framework: Other (Static)
   - Klik Deploy
   ```

3. **Selesai!** Vercel otomatis generate URL seperti:
   `https://fibscan.vercel.app`

---

### Opsi B — Via Vercel CLI (Terminal)

```bash
# 1. Install Vercel CLI
npm install -g vercel

# 2. Masuk ke folder project
cd fibscan/

# 3. Login Vercel
vercel login

# 4. Deploy
vercel

# Ikuti prompt:
# - Set up and deploy? Y
# - Which scope? (pilih akun kamu)
# - Link to existing project? N
# - Project name: fibscan
# - In which directory? ./
# - Override settings? N

# 5. Production deploy
vercel --prod
```

---

### Opsi C — Drag & Drop (Termudah)

1. Buka **vercel.com/new**
2. Klik **"Deploy without Git"**
3. **Drag & drop** folder `fibscan/` ke area upload
4. Tunggu ~30 detik → URL siap!

---

## Cara Jalankan Lokal

```bash
# Buka langsung di browser
open index.html

# Atau pakai server lokal
npx serve .
# → http://localhost:3000

# Atau Python
python3 -m http.server 8080
# → http://localhost:8080
```

## Struktur File

```
fibscan/
├── index.html    ← Scanner utama (semua kode dalam 1 file)
├── vercel.json   ← Konfigurasi Vercel deployment
└── README.md     ← Dokumentasi ini
```

## Catatan

- **Tidak butuh API Key** — Binance public API gratis tanpa auth
- **CORS**: Binance API mengizinkan akses langsung dari browser
- **Rate Limit**: Binance membatasi 1200 request/menit — aman untuk 20 koin
- **WebSocket**: Auto-reconnect jika koneksi terputus

## ⚠️ Disclaimer

Scanner ini untuk **tujuan edukasi dan analisis** saja.
Bukan merupakan saran keuangan atau investasi.
Selalu lakukan riset sendiri (DYOR) sebelum trading.
