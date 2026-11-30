# DEPLOY — Dubai Chocolate Dadu Redina

Situs statis mandiri (turunan mockup arah 01). Tanpa build.

| Hal | Nilai |
|---|---|
| Repo | https://github.com/alifvir/dubaichocolatedadu-redina (publik, `main`) |
| Pages | proyek `dubaichocolatedadu-redina`, Connect to Git |
| URL | https://dubaichocolatedadu-redina.pages.dev |
| Setelan | preset None, build command kosong, output `/`, branch `main` |

Rilis ulang: edit berkas di folder ini, lalu `git add -A && git commit && git push origin main`.
Pages membangun ulang ± 30 detik. Jangan pakai `wrangler pages deploy` (mengunci proyek jadi
Direct Upload). Detail membuat proyek dari nol: `../DEPLOY.md` bagian 4 (ganti nama proyek/repo).

Isi: `index.html`, `404.html`, `robots.txt`, `sitemap.xml`, `_headers`, favicon (`favicon.ico`,
`favicon.png`, `apple-touch-icon.png`), `assets/` (foto produk, `logo-redina.jpg`, peta statis, `og-redina.jpg`).
Logo sumber: `../logo redina.jpeg` (1600px, dioptimasi ke 512px). Token tidak disimpan di berkas ini.

Catatan konten (revisi 30 Nov 2026): kata "chewy" dan kemasan plastik tidak dipakai; tekstur ditulis
"lembut di luar, renyah di dalam"; harga per pack. COD: ambil di toko tanpa minimal; COD antar area dekat
gratis tanpa minimal; COD antar luar area berbayar (ojek online), minimal 10 pack (BELUM dikonfirmasi klien).
Anti-cache: `_headers` HTML must-revalidate; setiap ubah aset, naikkan `?v=` di index.html/404.html.
Folder induk bernama `dubai-chewy-cookie` (di luar repo; tidak tampil di situs).
