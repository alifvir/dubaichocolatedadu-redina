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
