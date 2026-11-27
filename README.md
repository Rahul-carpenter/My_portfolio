# Rahul Carpenter — portfolio

Live: https://heyrahull.netlify.app/

Static site built with [Astro](https://astro.build). No UI framework, no Tailwind: one stylesheet and almost no JavaScript (only the light/dark switch and closing the phone menu). The pipeline animation is pure CSS.

## Run it

```bash
npm install
npm run dev       # http://localhost:4321, reloads on save
npm run build     # writes the site to dist/
npm run preview   # serves dist/ to check the real build
```

## Where things are

| To change | Edit |
|---|---|
| Name, email, GitHub, LinkedIn, page description | `src/site.ts` |
| Home page text (impact numbers, experience, projects, skills) | the lists at the top of `src/pages/index.astro` |
| Case studies | `src/pages/work/*.md` (add a file = add a case study; `order` sets its position) |
| Colours, spacing, light theme | `src/styles/global.css` (variables at the top) |
| Photo | `src/assets/avatar.jpg` |
| Resume button | put the PDF at `public/resume.pdf`; the button appears on the next build |

## Deploy

Netlify builds every push to `main` using `netlify.toml` (`npm run build`, publish `dist`, Node 24).
