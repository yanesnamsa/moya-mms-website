# Website PT. Moya Multi Sarana

Website company profile statis untuk PT. Moya Multi Sarana, distributor alat kesehatan.

- **Live:** https://moyamultisarana.com
- **Hosting:** GitHub Pages (branch `main`, folder root)
- **Isi:** satu file `index.html` (HTML + CSS + JS, tanpa build step)

## Mengubah konten

Edit `index.html`, lalu commit dan push ke `main`. GitHub Pages akan memperbarui website dalam 1–2 menit.

Untuk melihat hasilnya di komputer sebelum push, cukup buka `index.html` di browser.

## Form kontak

Form "Kirim Pesan" membuka aplikasi email pengunjung (`mailto:`) dengan isi pesan yang sudah terisi, ditujukan ke `customer@moyamultisarana.com`.
Kalau nanti pesan perlu langsung masuk tanpa aplikasi email, form ini bisa diganti dengan layanan seperti Formspree atau Web3Forms.

## DNS (di Squarespace Domains)

Email kantor memakai Google Workspace. **Jangan ubah record MX dan TXT (SPF).**

Record untuk website:

| Type  | Host | Value                   |
|-------|------|-------------------------|
| A     | @    | 185.199.108.153         |
| A     | @    | 185.199.109.153         |
| A     | @    | 185.199.110.153         |
| A     | @    | 185.199.111.153         |
| CNAME | www  | `yanesnamsa.github.io`  |
