# Snowline – TO-BE prototyp (Ú6)

Školní demonstrace registrace dítěte do lyžařské školy. Používejte výhradně fiktivní údaje.

## Spuštění
Otevřete index.html z lokální kopie repozitáře nebo použijte GitHub Pages (Settings → Pages → Deploy from a branch → main / root). Bez instalace závislostí.

## Demonstrace
- Registrace: vyplňte demo údaje a vyberte volný termín A. Po odeslání otevřete odkaz v simulované e-mailové schránce a potvrďte rezervaci.
- Plný termín B: přihlaste se do administrace (admin / demo2026), posuňte čas o 4 h, otevřete nový termín nebo odmítněte žádost.
- Nepotvrzená rezervace: posuňte čas o 24 h a následně dalších 24 h; zkontrolujte urgenci, expiraci a obnovení kapacity.
- Zamítnutí: nastavte zdravotní způsobilost na ne nebo věk pod 3 roky.

## Testy
Node.js: `node test.js`. Osm automatizovaných scénářů rozhodovací logiky.

## Trasovatelnost
- UC-01: REQ-F-01 až 05, 08, 13 – registrace, validace, rozhodnutí a blokace.
- UC-02: REQ-F-06 až 08, 13 – eskalace a rozhodnutí pracovníka.
- UC-03: REQ-F-09 až 13 – token, urgence, expirace, rozvrh a pokyny.

## Omezení
LocalStorage nahrazuje databázi, bez transakcí mezi uživateli. Přihlášení a e-mail jsou simulace, nikoli bezpečné služby. Časovač běží při otevřené stránce a dohání události při návratu. Pokyny lze uložit do PDF pomocí tiskového dialogu; skutečná příloha e-mailu se negeneruje. Termíny a lektoři jsou fiktivní; kontrola konfliktů lektorů není implementována. Prototyp není určen pro reálné osobní údaje. Ve veřejném kódu nejsou jména autorů.
