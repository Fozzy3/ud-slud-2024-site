<p align="center"><img src="docs/assets/banner.svg" width="100%" alt="SLUD 2024: Website for GLUD's 21st free-software event"></p>

The website of SLUD 2024, the 21st edition of the free-software event that GLUD (the GNU/Linux academic group of Universidad Distrital Francisco José de Caldas) holds in Bogotá. That year the theme was data science with open-source tools. The site was published at [slud-xxi.glud.org](https://slud-xxi.glud.org/) in July and August 2024.

> **Status:** finished in 2024. Kept as an archive; not maintained. The custom domain no longer resolves.

## What it does

- Home page with the event pitch, what it offers, a call for sponsors and registration links.
- Featured events section with talks, speakers, dates and rooms.
- About page on GLUD: description, mission and part of the team.
- Store page with GLUD T-shirts and an order link.
- Contact page and a call for speakers.
- Built on the [Astroplate](https://github.com/zeon-studio/astroplate) Astro theme, with light and dark mode.

## Stack

Astro 4 · Tailwind CSS · React · MDX · GitHub Actions and GitHub Pages

## Run it

Untested since 2024. The scripts call `yarn`.

```bash
yarn install
yarn dev
```

The `develop_carlos` branch deploys to GitHub Pages through `.github/workflows/astro.yml`. A `Dockerfile` with an nginx config is also included.

## Structure

```
src/content/      page text in Markdown (home, about, contact, events)
src/pages/        routes: index, about, contact, store, 404
src/layouts/      Astroplate layouts, partials and shortcodes
src/config/       site settings, menu, social links, theme
public/images/    logos, event and T-shirt images
scripts/          JSON generator and dark-mode removal helpers from the theme
config/nginx/     nginx config used by the Dockerfile
```

## Credits

Current site by Carlos Mora, on the Astroplate theme by Zeon Studio. The commit history also keeps an earlier version of the site by Sergio David Paez Suarez, Ichel Morales, Ludwind Deward Rico Rodríguez, Daredevil769, Daniel769 and alejandro.
