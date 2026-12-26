# Lucas's portfolio, 2025 version

<img src=".github/home.webp" alt="The home page: Hello, I'm Lucas HDO, over a blue beam of light that lands on a browser window drawn in the page" width="100%" />

**This was [lucashdo.com](https://lucashdo.com) from June 2025 to April 2026. The site there today is a new one, with its code in [bento-portifolio](https://github.com/LucasHenriqueDiniz/bento-portifolio).**

This repository is archived and kept to look back at. It had:

- a home page with a browser drawn in it, where each project opened in a tab
- an about page with what I was playing, watching, listening to and lifting
- a guestbook that visitors could sign
- a page for each project, a gallery and a CV
- everything in Portuguese and English

It was made with Next.js, React, TypeScript and Tailwind CSS, and ran on Cloudflare Workers through OpenNext.

## Running it

It still builds with Node 22 and pnpm:

```bash
pnpm install
pnpm dev
```

The pages open without any key. The cards with live data stay empty until the keys in [`.env.example`](.env.example) are filled in a `.env`.

## License

[MIT](LICENSE)
