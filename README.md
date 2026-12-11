# ipdunita

Website statis yang di-deploy otomatis ke Cloudflare Pages lewat GitHub Actions.

- Isi situs ada di folder `public/`.
- Push ke branch `main` memperbarui situs produksi (`https://ipdunita.pages.dev`).
- Push ke branch lain membuat preview deployment.

## Secrets yang dibutuhkan (GitHub → Settings → Secrets and variables → Actions)

| Nama | Isi |
| --- | --- |
| `CLOUDFLARE_API_TOKEN` | API token Cloudflare dengan izin **Account → Cloudflare Pages → Edit** |
| `CLOUDFLARE_ACCOUNT_ID` | Account ID Cloudflare (terlihat di sidebar dashboard Cloudflare) |
