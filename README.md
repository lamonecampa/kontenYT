# Impossible Studio — Engineering the Impossible

A browser-based visual-only production workspace for the channel.

## Workflow
- Idea Lab: collect and classify episode ideas.
- Prompt Studio: generate scene-by-scene image prompts, image-to-video motion prompts, and audio / sound-design prompts.
- Production Board and Content Calendar: manage delivery.
- Studio Settings: maintain channel identity.

## No narration by design
Prompt templates exclude voice-over, dialogue, spoken words, subtitles and lyrics. Audio prompts focus on ambience, foley and optional instrumental music.

## Run locally
Open index.html or run `python -m http.server 8080`, then visit http://localhost:8080.

## Data and limitations
Data is stored in browser localStorage. Export backups regularly. Prompt Studio creates prompt text only; it does not itself generate image, video or audio media or call AI providers. Keep API keys out of frontend code.

## Deploy
Static hosting via GitHub Pages, Netlify or Cloudflare Pages.
