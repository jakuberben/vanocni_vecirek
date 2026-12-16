# Pozvánky na události – HTML šablona

Projekt obsahuje jednostránkovou HTML šablonu pro pozvánky na různé akce (firemní večírky, setkání apod.). Aktuální akce: vánoční večírek.

## Pravidla

- Komunikace a veškerý text v pozvánkách je česky.
- Pokud je pozvánka pro firmu Škoda, **musí splňovat `assets.md`** (primární barva Emerald Green `#0E3A2F`, font Comic Sans).
- Pokud pozvánka pro Škodu není, `assets.md` neplatí a barvy, písma i ostatní vzhled se volí libovolně podle charakteru akce.
- **Název výstupního souboru se vždy odvozuje od akce**, bez diakritiky, malými písmeny, slova oddělená pomlčkou: `<nazev-akce>.html`
  - např. `vanocni-vecirek.html`, `firemni-piknik.html`
- Každá akce = jeden samostatný soubor `.html` ve složce projektu (bez externích závislostí, fontů či knihoven, musí fungovat offline).
- Šablona je referenční soubor `vanocni-vecirek.html`; nový soubor vzniká jeho kopií, původní se nepřepisuje.

## Struktura šablony

- Všechna data akce jsou v jediném bloku `const EVENT = {...}` ve skriptu: `emoji`, `eyebrow`, `title`, `tagline`, `date` (RRRR-MM-DD), `time` (HH:MM), `duration` (hodiny), `place`, `address`, `dressCode`, `note`, `rsvp`.
- Barevné téma je v CSS proměnných v `:root` (`--bg1`, `--bg2`, `--card`, `--accent`, `--accent2`).
- Stránku generuje JavaScript z objektu `EVENT`: datum, odpočet, odkaz na mapu a export `.ics` se přepočítají samy.

## Postup při nové akci

1. Zkopírovat šablonu pod novým názvem podle akce.
2. Upravit pouze blok `EVENT` (a podle potřeby barvy a emoji v `:root`/`EVENT.emoji`).
3. Nic dalšího v kódu neměnit, pokud o to uživatel nepožádá.
4. Ověřit, že chybějící údaje (např. `address`, `rsvp`) jsou prázdné/`null`, ne vymyšlené.

## Pojmenování commitů

- Název commitu je česky, s diakritikou, ve tvaru `<Činnost> <čeho> [upřesnění]`: velké písmeno na začátku, bez tečky na konci, ideálně do 60 znaků.
- Činnost je podstatné jméno:
  - `Přidání` – nová pozvánka, sekce nebo údaj (`Přidání pozvánky na firemní piknik`)
  - `Změna` – úprava existujícího údaje nebo vzhledu (`Změna místa konání na U Dvou Kohoutů`)
  - `Oprava` – chyba nebo překlep (`Oprava odpočtu na pozvánce na vánoční večírek`)
  - `Odebrání` – smazání souboru, sekce nebo údaje (`Odebrání dress codu z novoroční pozvánky`)
  - `Přejmenování` – změna názvu souboru (`Přejmenování novorocni-vecirek.html na index.html`)
  - `Vrácení` – návrat k předchozímu stavu (`Vrácení místa konání na Kralínská Holka`)
- Z názvu musí být jasné, co se změnilo a čeho se to týká. Nepoužívat obecné názvy jako `Úpravy`, `Update` nebo `Oprava chyb`.
- Jeden commit = jedna logická změna. Úprava pozvánky a odpovídající úprava `CLAUDE.md` patří do stejného commitu.
- Pokud důvod změny není z názvu zřejmý, vysvětlit ho v těle commitu (oddělené prázdným řádkem).

## Aktuální akce

- Vánoční večírek, 21. 12. 2026, začátek 19:00
- Místo: Kralínská Holka
- Dress code: business casual
- Soubor: `vanocni-vecirek.html`

## Otevřené body

- Doplnit přesnou adresu / název podniku (`address`), aby mapa ukazovala správné místo.
- Případně doplnit RSVP (`rsvp`) s e-mailem pro potvrzení účasti.
