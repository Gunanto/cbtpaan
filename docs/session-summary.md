# Ringkasan Sesi

## Pertanyaan Pengguna
1. Meminta instruksi `AGENTS.md` untuk `/home/gnt/dev/cbt-paan`.
2. Menanyakan: “bisa audit projek ini bagaimana menjalankannya?”
3. Menanyakan: “bisa tuliskan semua apa yang saya tanyakan dan apa yang Anda lakukan dalam sesi ini?”
4. Menjelaskan bahwa ringkasan tersebut diminta ditulis lengkap dalam file `docs/`.

## Tindakan Asisten
1. Mengecek isi direktori `/home/gnt/dev/cbt-paan` dan menemukan dua proyek:
   - `/home/gnt/dev/cbt-paan/jawaracbtbe-master`
   - `/home/gnt/dev/cbt-paan/jawaracbtfe-master12sept`
2. Mencari `AGENTS.md` di dalam repo dan tidak menemukannya.
3. Menelusuri backend Laravel:
   - Membaca `src/README.md` (README default Laravel).
   - Membaca `docker/docker-compose.yml`.
   - Mengecek struktur `src/` dan melihat ada `.env`.
   - Membaca `src/vite.config.js` (Vite port 5175).
4. Menelusuri frontend React+Vite:
   - Membaca `README.md` (template Vite).
   - Membaca `package.json` (skrip `dev`, `build`, `lint`, `preview`).
   - Membaca `vite.config.ts` (default config).
5. Memberikan langkah menjalankan:
   - Backend via Docker (Nginx `:8003`, MySQL `:3309`, Vite `:5175`).
   - Backend lokal tanpa Docker (composer + npm + `php artisan serve` + `npm run dev`).
   - Frontend terpisah (Vite dev server, default `:5173`).

## Catatan
- File ini dibuat atas permintaan pengguna untuk menyimpan ringkasan lengkap sesi.
