# WEB – Kalkulačka E-liquidů 2.9.4

Webová verze programu (počítač, iPhone, Android – i jako ikona na ploše telefonu).
Běží na **Renderu** jako statická stránka: https://kalkulacka-e-liquidu-web.onrender.com/
Render ji nasadí sám po každém nahrání souborů do tohoto repozitáře (větev `main`).

**Novinky 2.9.4:** nové rozložení kalkulačky Samostatné VG + PG (karty jen s výběrem a společné
fialové pole Objem báze + Cílový poměr), více aromat v jedné receptuře (až 5, každé s vlastním
procentem, nejdelší zrání), množství ve skladu i doba zrání v nabídce boosteru a aromat, ikonky
aromat v recepturách, limit v Nákupním seznamu (celé ml, max 10 000), ověření věku 18+ při
registraci i v lokálním režimu a nové právní upozornění v O programu. Starší verze: přepracovaný
Nákupní seznam, VG/PG jako samostatný typ, řešení konfliktu synchronizace přímo v aplikaci.

Repozitář je **soukromý**. Neobsahuje žádná hesla ani tajné klíče – ty jsou jen v nastavení API na Renderu.

## Co v repozitáři je

| Soubor | Účel |
|---|---|
| `index.html` | stránka aplikace (číslo verze v `?v=…` u souborů zajistí načtení nové verze) |
| `app.js`, `style.css` | rozhraní – **stejné jako v programu pro Windows** (kopíruje je nástroj `tools/sync_shared.py` z projektu desktop) |
| `web.css` | úpravy jen pro web a mobil (rozložení na telefonu) |
| `mobile-bridge.js` | výpočty a data v prohlížeči (stejné výsledky jako program pro Windows) |
| `sw.js` | offline mezipaměť; při nové verzi se mění název `CACHE` |
| `manifest.webmanifest` | ikona a název pro „Přidat na plochu“ |
| `img/` | obrázky (všechny se používají; `login-reference-clean.png` je webová varianta bez tlačítka lokálního režimu) |

## Nová verze

1. V projektu desktop spusťte `python tools/sync_shared.py <cesta k tomuto repozitáři>` – zkopíruje `app.js`, `style.css` a obrázky.
2. Zvyšte verzi v `index.html` (`?v=…`), v `mobile-bridge.js` (`VERSION`) a v `sw.js` (`CACHE`).
3. Nahrajte změněné soubory. Soubory, které verze označí ke smazání, smažte.
4. Po nasazení otevřete stránku a obnovte ji (Ctrl+F5); v O programu musí být nová verze.

## Nemazat

`index.html`, `app.js`, `style.css`, `web.css`, `mobile-bridge.js`, `sw.js`, `manifest.webmanifest`, `img/`.
Ověřovací odkazy z e-mailů vedou na tuto stránku (`/?lang=cs&src=…#verify=…`) – stránka je musí umět zpracovat.
Parametr `src` (od 2.7.2) říká, odkud uživatel ověření spustil: `exe`, `portable` a `app` (web na ploše telefonu)
dostanou jen krátké potvrzení „vraťte se do aplikace“, `web` potvrzení v přihlašovacím okně.

Od 2.7.2 ukáže otevřená stránka po nasazení nové verze nahoře pruh „Je dostupná nová verze – Načíst“
(stránka se na novou verzi ptá při návratu do aplikace a každých 30 minut).

Kontakt: kalkulacka.eliquidu@seznam.cz
