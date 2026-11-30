# Spilleseddel

Privat side til Haris og Andreas med ugens spil. Ren HTML, intet build-trin.

- `index.html` – siden
- `data.js` – ugens kampe, odds og kuponer (den eneste fil, der skal skiftes hver uge)
- `netlify.toml` / `vercel.json` – indstillinger til hosting

## Op på GitHub og Netlify

1. Opret et tomt privat repo på github.com/new med navnet `spilleseddel`.
2. Upload alle filerne i denne mappe (ikke selve mappen).
3. På app.netlify.com: Add new site → Import an existing project → GitHub → vælg `spilleseddel` → Deploy.

## Opdater ugens spil

Erstat `data.js` i repoet. Netlify opdaterer siden selv.

## Skjult personskift

Tryk 5 gange hurtigt på "Spilleseddel" øverst til venstre.
