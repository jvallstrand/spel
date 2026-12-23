# Spelhallen

Webbspel som publiceras på https://jvallstrand.github.io/spel/ (GitHub Pages, `main`, root).

- `index.html` är spelväljaren. Varje spel ligger i en egen mapp (`kick/`, `pistkungen/`, `hastliv/`) med en egen `index.html`.
- `sw.js` är en gemensam service worker (`CACHE = 'spel-vN'`). Höj N vid varje publicering.
- Varje spel har `APP_VERSION` i foten och en Uppdatera appen-knapp med `CACHE_PREFIX='spel-'`. Höj versionen vid varje ändring.
- Spelen registrerar `../sw.js` och har en "Alla spel"-länk till `../`.
- `localStorage`-nycklar har prefix per spel (`kick:`, `pist:`, `hast:`, `vild:`, `kl:`, `tt:`, `tsmyg:`, `volt:`). Byt aldrig nycklar.
- Nytt spel: ny mapp, nytt kort i `index.html`, höj versionen på spelväljaren och `CACHE`.
- `kicklearn/` är en klon av Kick med glosor. Inbyggda glosomgångar ligger i `BUILTIN_LISTS` i `kicklearn/index.html` – lägg nya överst.
- `turbotomten/` övar gångertabeller: profiler och standardtabeller ligger i `PROFILES`, dragare i `SKINS`.
- `tomtesmyg/` är ett tycoonspel i tomtens verkstad (kopia av Tomtens fabrik på multiplikationstabellen.se): köp, väcka nissar och laga maskiner kräver två gångertal. Köpordning i `BUY_ORDER`, positioner i `DEF`.
- `snovolt/` är ett åkspel i 2D (Alto-stil): gubben åker själv, håll in = hopp och bakåtvolt. Banan är funktionen `ty(x)`, hopp i `kicker()`, stup i `cliff()` (avstängda), i varje stort hopp måste man volta (`P.must`), stenar i `rock()` (avstängda); `window.__volt` är testkrokar.
