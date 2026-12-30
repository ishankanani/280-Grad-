# 280 Grad Brotmanufaktur, Website-Entwurf

Scroll website draft by Nexify Street for the bakery at Charlottenstraße 10, Heilbronn.
Not an official website of the bakery.

Plain HTML, CSS and JavaScript. No build step. Three.js, fonts and pictures are in `assets/`, so no visitor data goes to other servers.

## Run it

    npx serve .

Opening `index.html` by double click does not work, because browsers block the script modules and 3D textures.

## Deploy on Vercel

Import the repo, set **Framework Preset** to **Other**, leave Root Directory as `./` and Build Command empty.

## Change content

All in `index.html`, at the top of the main script:

| Constant | What it holds |
| --- | --- |
| `ENTWURF` | `true` keeps the e-mail order button off |
| `BETRIEB` | E-mail, phone, address |
| `GESCHLOSSEN`, `SONDER`, `FEIERTAGE` | Closed days, short days, public holidays. They drive the pickup days and the "Jetzt geöffnet" line |
| `BROTE` | The six products in the carousel and on the order slip |

## Confirm with the bakery before going live

- Baking at 280 degrees (taken from the name)
- Product names and descriptions, and whether they serve coffee
- Whether they take pre-orders
- Sourdough and flour details (from a 2022 newspaper article)
- Card payment, parking, bread at Reformhaus Maier (from public listings)
- Use of the two Google review quotes
- Allergens, prices, Impressum, Datenschutz
- Replace the AI pictures with their own photos

Then set `ENTWURF` to `false`, remove the `.entwurf` label, the draft line in the footer, the `noindex` tag, the `X-Robots-Tag` in `vercel.json` and `robots.txt`.
