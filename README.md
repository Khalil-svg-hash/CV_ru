# Khalil Sharaf — CV and portfolio

Static, bilingual (English and Russian) CV and portfolio for [khalilsharaf.ru](https://khalilsharaf.ru/). The companion edition for [www.khalilsharaf.com](https://www.khalilsharaf.com/) is in [`CV`](https://github.com/Khalil-svg-hash/CV).

## Layout

- `index.html` — CV and contact information.
- `portfolio.html` — portfolio and project galleries.
- `404.html` — custom not-found page.
- `site.webmanifest` — web app metadata.
- `assets/icons/` — browser and app icons.
- `assets/logos/` — organization, contact and country graphics.
- `assets/portfolio/` — project screenshots and artwork.
- `assets/profile/` — profile portrait.

`CV-main/` contains redirects for the former page URLs. `CNAME` is kept at the root for the custom domain.

## Preview locally

From the repository root, run:

```sh
python3 -m http.server 8000
```

Open `http://localhost:8000/`. The site does not require an npm install or build step.
