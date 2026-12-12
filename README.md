# Remedial Praktikum Pengembangan Aplikasi Web (PAW) 2026
## Aplikasi Full-Stack Manajemen Menu & Stok Kafe

### 1. Persiapan Database PostgreSQL
Buka `psql` atau `pgAdmin 4`, lalu buat database kosong bernama `kafe_db`:
```sql
CREATE DATABASE kafe_db;
```
*(Sesuaikan `DB_PASSWORD` di dalam `remedial-api-kafe/.env` dengan password PostgreSQL lokal Anda).*

---

### 2. Menjalankan Backend (`remedial-api-kafe`)
Buka Terminal 1:
```bash
cd remedial-api-kafe
npm install
npm run dev
```
Server API akan berjalan di `http://localhost:4000` dan otomatis membuat tabel `user` serta `menu`.

#### Buat Akun Admin Pertama (Terminal baru):
**PowerShell / CMD / Git Bash:**
```bash
curl -X POST http://localhost:4000/api/auth/register -H "Content-Type: application/json" -d "{\"email\":\"admin@kafe.com\",\"password\":\"rahasia123\"}"
```

---

### 3. Menjalankan Frontend (`remedial-web-kafe`)
Buka Terminal 2:
```bash
cd remedial-web-kafe
npm install
npx svelte-kit sync
npm run dev
```
Aplikasi web berjalan di `http://localhost:5173`.

---

### 4. Build SPA Produksi
```bash
cd remedial-web-kafe
npm run check
npm run build
npm run preview
```
