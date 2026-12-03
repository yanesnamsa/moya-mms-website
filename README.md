# Website PT. Moya Multi Sarana

Website company profile statis untuk PT. Moya Multi Sarana, distributor alat kesehatan.

- **Live:** https://moyamultisarana.com
- **Hosting:** GitHub Pages (branch `main`, folder root)
- **Isi:** satu halaman `index.html` (HTML + CSS + JS, tanpa build step)
- **Panduan desain:** `DESIGN.md` (warna, font, komponen, ikon). Disimpan lokal saja, tidak ikut ke repo.

## Struktur file

| Path | Isi |
|---|---|
| `index.html` | Seluruh halaman website |
| `logo/` | Logo resmi (SVG, plus PNG untuk preview link) |
| `favicon.*`, `apple-touch-icon.png`, `icon-192/512.png`, `site.webmanifest` | Ikon tab browser dan HP (harus di root) |
| `og-image.png` | Gambar pratinjau 1200×630 saat link website dibagikan (WhatsApp, LinkedIn, dll.) |
| `robots.txt`, `sitemap.xml` | Petunjuk untuk mesin pencari (Google dll.) |
| `CNAME` | Domain `moyamultisarana.com` untuk GitHub Pages |

## Mengubah konten

Edit `index.html`, lalu commit dan push ke `main`. GitHub Pages akan memperbarui website dalam 1–2 menit.

Untuk melihat hasilnya di komputer sebelum push, jalankan server lokal dari folder ini (supaya logo dan favicon ikut tampil), lalu buka http://localhost:8080:

```
python -m http.server 8080
```

## Kontak

Bagian Kontak hanya menampilkan alamat, telepon, dan email kantor. Tidak ada form, jadi website tidak menerima atau menyimpan data pengunjung.

## DNS

**Jangan ubah record MX dan TXT (SPF)** karena dipakai email kantor.

Record untuk website:

| Type  | Host | Value                   |
|-------|------|-------------------------|
| A     | @    | 185.199.108.153         |
| A     | @    | 185.199.109.153         |
| A     | @    | 185.199.110.153         |
| A     | @    | 185.199.111.153         |
| CNAME | www  | `yanesnamsa.github.io`  |
