## FundLookup

Search grants, funds and schemes in one place, with detail views for each fund and grant.

- Live app: https://sairohitp.github.io/fundlookup/
- Project page: https://sairohitp.github.io/fundlookup/project/
- All projects: https://sairohitp.github.io/portfolio/

### Features

- Browse funds and grants side by side
- Detail view per fund and grant
- Compact, dense layout

### Tech stack

React, TypeScript, Vite and Tailwind CSS.

Features that call the Gemini API need a key. Create one in Google AI Studio and add `GEMINI_API_KEY=your-key` to a `.env.local` file before running locally. The hosted build runs without a key, so AI features there show an error or stay empty.

### Run locally

| Task | Command |
|---|---|
| Install | `npm install` |
| Run the dev server | `npm run dev` |
| Build | `npm run build` |
| Build the project page | `make site` |
| Preview the project page | `make serve`, then visit http://localhost:8000 |
| Run the tests | `make test` |
| Run in Docker | `make docker`, then visit http://localhost:8080 |

### Project structure

| Path | Contents |
|---|---|
| `README.md` | This file |
| `components` | UI components |
| `data` | Folder |
| `funds.ts` | File |
| `hooks` | Folder |
| `index.html` | App entry page |
| `metadata.json` | File |
| `package-lock.json` | File |
| `package.json` | npm scripts and dependencies |
| `postcss.config.js` | File |
| `services` | Folder |
| `src` | Application source |
| `tailwind.config.js` | File |
| `tsconfig.json` | File |
| `tsconfig.node.json` | File |
| `types.ts` | File |
| `vite.config.ts` | File |
