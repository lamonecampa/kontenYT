# Impossible Studio — Engineering the Impossible

A responsive, browser-based content planning studio for the **Engineering the Impossible** YouTube channel.

## Features
- Idea Lab with seeded editorial ideas, pillar filters, status tracking, and custom ideas.
- Script Studio with structured documentary sections and local autosave.
- Visual Storyboard with per-scene narration and AI visual prompt fields.
- Production Kanban board from Idea through Published.
- Monthly content calendar.
- Channel identity and editorial standards.
- JSON backup/export.

## Run locally
No build step or dependencies are required. Open `index.html` in a browser, or serve the folder with a static server:

```bash
python -m http.server 8080
```

Then visit http://localhost:8080.

## Data and limitations
Workspace data is stored in the browser's localStorage. Export regular JSON backups. This initial version does not call an LLM or generate images/videos; it is a planning and production workspace. AI-provider integrations should be added through a secure backend so API keys are never exposed in browser code.

## Deploy
The project is static and can be hosted with GitHub Pages, Netlify, or Cloudflare Pages.
