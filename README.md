# Drink N Think

A single-page React site for weeknight pub talks in Bengaluru. It uses Vite, GSAP and Lenis for the scroll-led experience. The site is static: no database, environment variables or API credentials are required.

## Run locally

Use Node.js 22.12+ (Node 24 is also supported).

```sh
npm ci
npm run dev -- --host 127.0.0.1 --port 5177
```

Open [http://127.0.0.1:5177/](http://127.0.0.1:5177/).

```sh
npm run lint
npm run build
npm run preview
```

Deploy the generated `dist/` folder to a static host if you want a public site. Pushing this repository to GitHub does not deploy it.

Stock footage and photos illustrate the concept; they do not document Drink N Think events. Credits are listed at [Visual credits](public/media/clip-stack/CREDITS.txt) and in the individual media folders. The newsletter and Instagram buttons link out to the configured accounts.
