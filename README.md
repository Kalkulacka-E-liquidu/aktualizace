# Aktualizace – Kalkulačka E-liquidů

Veřejný repozitář, ze kterého si programy EXE a PORTABLE stahují aktualizace.

- `latest.json` (v kořeni) – informace o nejnovější verzi: číslo verze, popis změn v 6 jazycích
  a odkazy na balíčky. Vytváří ho sestavení (`release/latest.json`), ručně se neupravuje.
- **Releases** – každé vydání (značka `v2.7`, `v2.8`, …) obsahuje dva soubory:
  `KalkulackaELiquidu_<verze>_WINDOWS.zip` a `KalkulackaELiquidu_<verze>_PORTABLE.zip`.

Postup vydání:
1. Sestavte obě edice (`build_setup.bat`, `build_portable.bat`).
2. Releases → Draft a new release → značka `v<verze>` → nahrajte oba ZIP balíčky → Publish.
3. Nahrajte `release/latest.json` do kořene tohoto repozitáře (nahradí starý).

Programy kontrolují kontrolní součet SHA-256 a velikost z `latest.json` – soubory proto
po zveřejnění neměňte. Návod (kapitola Co je nového) čte popis změn ze stejného `latest.json`.
