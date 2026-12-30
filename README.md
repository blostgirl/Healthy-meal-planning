# Masa Noastră

Planificator de meniuri care rulează în întregime în browser: meniuri pentru 1–60 de zile,
valori nutriționale pe porție, cost estimat, listă de cumpărături pe raioane, „gătesc din ce
am în casă", rețete proprii și import de rețete din cărți (EPUB, MOBI, TXT, HTML).

**Demo:** https://USER.github.io/masa-noastra/ *(înlocuiește cu adresa ta după pasul 3)*

- Fără server, fără cont, fără bază de date — un singur fișier `index.html` cu rețetele incluse.
- Funcționează offline după prima deschidere (service worker) și se poate instala pe telefon
  ca aplicație („Instalează" / „Adaugă pe ecranul principal").
- Datele tale (rețete proprii, meniu, bife, cămară) rămân în browserul tău. Nimic nu se trimite
  nicăieri — nici măcar cărțile din care imporți rețete: fișierul e citit local.

## Publicare pe GitHub Pages

1. Creează un repository nou (poate fi și privat la început, dar Pages cere plan plătit pentru
   repo privat — pentru demo public lasă-l public).
2. Urcă toate fișierele din acest folder în rădăcina repo-ului.
3. Settings → Pages → *Build and deployment* → Source: **Deploy from a branch**,
   Branch: `main`, folder `/ (root)` → Save.
4. După un minut, adresa e `https://USER.github.io/NUME-REPO/`. Pune-o și în secțiunea
   *About* a repo-ului, ca să fie la vedere.

Fișierul `.nojekyll` e acolo ca GitHub să servească fișierele ca atare, fără procesare.
`netlify.toml` e ignorat de GitHub — rămâne doar ca același folder să poată fi tras și pe
Netlify, dacă vrei.

## Fișiere

| Fișier | Ce e |
|---|---|
| `index.html` | aplicația întreagă, cu baza de rețete înăuntru |
| `sw.js` | funcționarea offline |
| `manifest.webmanifest`, `icon*.png`, `icon.svg` | instalarea ca aplicație și iconițele |
| `recipes.csv` | toate rețetele ca tabel, pentru Excel sau Google Sheets |
| `CITEȘTE-MĂ.txt` | instrucțiuni în română pentru folosire și publicare |

## De știut înainte de a face demo-ul public

Un repo public înseamnă că oricine poate vedea și descărca aplicația și baza de rețete.
Rețetele tale personale și meniul nu se văd — acelea stau doar în browserul tău — dar
conținutul din `index.html` și `recipes.csv` devine public.
