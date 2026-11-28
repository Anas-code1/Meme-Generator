# Meme Generator — React Front-End Demo

> Choose a meme template and add custom top and bottom captions.

## Technology

- **UI:** React 18, JavaScript, CSS
- **Tooling:** Vite
- **Template source:** Imgflip public meme-template API

## Features

- Fetches meme templates from Imgflip when the app loads.
- Selects a random template image on request.
- Keeps top and bottom caption fields in React state and renders them over the image.

## Run locally

```bash
npm install
npm run dev
```

Use `npm run build` for a production bundle. The template list requires network access to Imgflip.

## Scope

This is a browser UI prototype; no account system, saved gallery, or measured usage/performance metrics are included.