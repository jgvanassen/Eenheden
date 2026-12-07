# Eenhedentrainer – natuurkunde 4 mavo

Oefenapp voor het omzetten van eenheden (lengte, massa, tijd, oppervlakte, inhoud, snelheid, energie, vermogen, druk, dichtheid).
Volledig Nederlandstalig, één statisch bestand (`index.html`), geen build, geen API's, geen kosten.

## Publiceren via Git + Cloudflare Pages
1. `git init && git add . && git commit -m "Eerste versie"` en push naar GitHub/GitLab.
2. Cloudflare dashboard → **Workers & Pages → Create → Pages → Connect to Git**, kies de repo.
3. Framework preset: **None** · Build command: *leeg* · Build output directory: `/`
4. Deploy. Elke `git push` publiceert daarna automatisch.

Lokaal testen: open `index.html` in een browser, of `python3 -m http.server`.

## Eenheden of onderwerpen aanpassen
Bovenin het script staat het object `CATS`: per eenheid de omrekenfactor naar een basiseenheid.
