# Keputusan Pengelolaan Dependensi: Konflik `libx@1.x` vs `libx@2.x`

## 1. Identifikasi Konflik
- **Service A** bergantung pada `libx@1.x` (API lama, tidak kompatibel langsung dengan perubahan mayor v2).
- **Service B** bergantung pada `libx@2.x` (memuat *breaking change* pada signature fungsi/modul).
- Jika keduanya dipaksa berjalan bersama dalam satu dependency tree/runtime tanpa isolasi, akan terjadi konflik versi atau error runtime akibat *breaking change*.

## 2. Strategi yang Dipilih: Isolasi Container (Multi-Container / Terpisah per Service)
Setiap service dikemas dalam container terpisah dengan `Dockerfile` dan `package.json` + `package-lock.json` masing-masing:
- `service-a` -> `node_modules` berisi `libx@1.x` sesuai lockfile Service A.
- `service-b` -> `node_modules` berisi `libx@2.x` sesuai lockfile Service B.
- Keduanya berkomunikasi lewat jaringan/HTTP/RPC antar-container, bukan berbagi satu dependency tree.

## 3. Trade-off & Alasan
- **Keuntungan:** Isolasi penuh, bebas konflik versi `libx`, *build* per service independen dan reproducible via `npm ci`.
- **Kekurangan/Trade-off:** Penggunaan memori/disk sedikit lebih besar dibanding satu proses tunggal karena tiap container membawa runtime/dependensinya sendiri, serta memerlukan orkestrasi/routing antar-service.
- **Alternatif lain:** *Monorepo workspaces* atau *resolutions/overrides* hanya cocok jika satu versi tunggal bisa dipakai bersama atau package mendukung aliasing; untuk *breaking change* antar dua service terpisah, isolasi container lebih aman.
