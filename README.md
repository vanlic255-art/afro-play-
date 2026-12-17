# AfroPlay

AfroPlay ni PWA ya kutafuta na kugundua muziki na filamu za Afrika.

## Kuendesha kwenye kompyuta yako

```sh
python3 -m http.server 4173
```

Fungua `http://localhost:4173` kwenye kivinjari.

## Kuchapisha tovuti

GitHub Pages huchapisha tovuti hii bure kutoka tawi la `main` kupitia GitHub Actions. Workflow yake iko kwenye `.github/workflows/pages.yml`.

## Kuchapisha kwenye majukwaa mengine

Netlify, Vercel na Cloudflare Pages zina workflow hizi:

- `.github/workflows/deploy-netlify.yml`
- `.github/workflows/deploy-vercel.yml`
- `.github/workflows/deploy-cloudflare.yml`

Ongeza repository secrets zilizotajwa katika kila workflow kupitia `Settings > Secrets and variables > Actions`.
