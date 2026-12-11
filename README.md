# Aktualizace – Kalkulačka E-liquidů

Veřejný repozitář, ze kterého si programy EXE a PORTABLE stahují aktualizace a ze kterého
návod nabízí program ke stažení. Musí zůstat **veřejný** (programy stahují bez přihlášení).

V kořeni jsou jen dva soubory: `README.md` a `latest.json`. Programy a ZIP balíčky patří do **Releases**.

- `latest.json` – nejnovější verze: číslo, datum, popis změn v 6 jazycích, odkazy na aktualizační balíčky
  (`packages`) a na kompletní soubory ke stažení (`downloads`). Vytváří ho sestavení (`release/latest.json`), ručně se neupravuje.
- **Releases** – každé vydání (značka `v2.7.1`, `v2.8`, …) obsahuje čtyři soubory ze složky `release`:

| Soubor | K čemu |
|---|---|
| `KalkulackaELiquidu_<verze>_WINDOWS.zip` | aktualizace instalované verze (EXE) |
| `KalkulackaELiquidu_<verze>_PORTABLE.zip` | aktualizace verze PORTABLE |
| `KalkulackaELiquidu_<verze>_Setup.exe` | kompletní instalace pro nové uživatele (tlačítko v návodu) |
| `KalkulackaELiquidu_<verze>_PORTABLE_kompletni.zip` | kompletní PORTABLE pro nové uživatele (tlačítko v návodu) |

## Postup vydání nové verze

1. V projektu desktop upravte `version.json` a `release_notes.json`.
2. Spusťte `build_setup.bat` a potom `build_portable.bat`. Ve složce `release` vzniknou 4 soubory výše a `latest.json`.
3. GitHub → tento repozitář → **Releases → Draft a new release**:
   - **Choose a tag** → napište `v<verze>` (např. `v2.7.1`) → **Create new tag**,
   - název `Verze <verze>`,
   - do pole „Attach binaries“ přetáhněte všechny 4 soubory,
   - **Publish release**.
4. Teprve potom nahrajte `release/latest.json` do kořene repozitáře (nahradí starý).
   Pořadí je důležité: když `latest.json` ukazuje na vydání, které ještě neexistuje, stažení selže.

Programy kontrolují velikost a kontrolní součet SHA-256 z `latest.json` – soubory ve vydání proto po
zveřejnění neměňte. Návod (kapitola Co je nového a sekce Stáhnout pro Windows) čte údaje ze stejného `latest.json`.

Nemazat: starší vydání v Releases můžete ponechat (nevadí), soubor `latest.json` vždy jen nahraďte.
