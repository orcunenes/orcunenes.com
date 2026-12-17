# orcunenes.com

My portfolio site: a single-page React app in English, Turkish and German, with light and dark themes.

## Built with

React 19, React Router 7, Tailwind CSS 4, Vite 7

## Run it

You need Node.js 20.19 or later.

```bash
npm install
npm run dev
```

| Command | What it does |
|---|---|
| `npm run dev` | Starts the development server |
| `npm run build` | Builds the site into `dist/` |
| `npm run preview` | Serves the built site locally |
| `npm run lint` | Runs ESLint |

## Where things are

- `src/i18n/translations.js`: home page text in all three languages
- `src/data/projects.js`: the project list
- `src/pages/`: pages
- `src/components/`: navbar, footer, language and theme toggles
