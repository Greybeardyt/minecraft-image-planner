# Minecraft Image Planner

Turn a picture into a Minecraft block preview, a materials list, and a colour-by-number build guide. It uses more than 100 block textures (wool, concrete, terracotta, planks, stone, and others).

Play it on [itch.io](https://greybord.itch.io/minecraft-image-planner).

## What's in this repo

This is the **published web build**, recovered from the itch.io HTML5 upload: `index.html`, minified Vite/React assets, and block textures.

The original React/JSX source and source maps were not published, so they are not in this repository. You can run the build; you cannot rebuild or meaningfully edit the app from these files alone.

## Run locally

Because the build uses ES modules, serve the folder over HTTP instead of opening `index.html` as a file:

```bash
python -m http.server 8080
```

Then open http://localhost:8080/

Google Fonts (IBM Plex Mono and Outfit) still load from Google's CDN when you are online.

Not affiliated with Mojang or Microsoft.

Made by greybord.
