# Tech Visualizer (“TechSpy”)

Paste any website URL and instantly see what it is built with — detected tech-stack fingerprints with logos, the page’s title and meta description, and whether its SSL connection is valid.

Live demo: [tech-visualizer.vercel.app](https://tech-visualizer.vercel.app)

## What it does

1. Enter a URL in the search bar
2. The server fetches the page (`app/actions.ts`, `app/api/analyze`), extracts metadata with Cheerio, checks the SSL certificate, and matches the page against known technology fingerprints (icons served via Simple Icons)
3. Results render as a stack-analysis grid — technology name + category — or an honest empty state when a site uses custom/server-rendered code that hides its signatures

## Tech stack

Next.js 16 · React 19 · TypeScript · Tailwind CSS 4 · Cheerio (page scraping) · Lucide icons · Sonner toasts — React Compiler enabled (`babel-plugin-react-compiler`).

## Run it

```bash
npm install
npm run dev        # http://localhost:3000
npm run build
npm run lint
```

## Project structure

```
src/app/page.tsx          TechSpy UI — search + results
src/app/actions.ts        Instant-scan server action
src/app/api/analyze/      Analysis API route
src/app/layout.tsx        Root layout / metadata
```

---

Built by [Oluwatobi Daniels](https://github.com/towbeedaniels) · Lagos, Nigeria
