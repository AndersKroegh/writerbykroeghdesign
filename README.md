# AdvoLog Project Manager

Static React app ready for Cloudflare Pages.

## Local development

```bash
npm install
npm run dev
```

## Production build

```bash
npm run build
npm run preview
```

The production files are written to `dist/`.

## Cloudflare Pages

Use these project settings:

- Build command: `npm run build`
- Build output directory: `dist`
- Root directory: leave blank
- Node.js version: `22.12.0` or newer

The app is fully static. Demo data lives in `ProjectManager/data.js`.

## Local persistence

The app stores working data in browser `localStorage` under `advolog.projectManager.state`.
It remembers cases, clients, activity, saved searches, selected user, theme settings, and the last open view.

To reset the local demo data in a browser console:

```js
localStorage.removeItem("advolog.projectManager.state");
location.reload();
```
