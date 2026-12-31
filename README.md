# FLATSTYLE SHREDCITY

Een 3D-kabelsnowboardgame op de Markt in Delft, speelbaar in de browser op computer en telefoon.

**Speel de game:** https://derekholsboer-arch.github.io/SHREDCITY.github.io/

## Bestanden

| Bestand of map | Wat het is |
| --- | --- |
| `index.html` | De game zelf. Moet in de hoofdmap staan, anders vindt GitHub Pages de site niet. |
| `icon.png`, `markt-aerial.jpg`, `markt-plan.png` | Afbeeldingen |
| `photos/` | Foto's |
| `music/` | De muziek (zie `music/README.txt` om het nummer te wisselen) |
| `licenses/` | Licenties van de gebruikte lettertypen en software |

## Website online zetten

1. Ga in deze repository naar **Settings** → **Pages**.
2. Kies bij **Source**: **Deploy from a branch**.
3. Kies bij **Branch**: **main** en **/ (root)**, en klik op **Save**.
4. Wacht een paar minuten en open de link hierboven.

## Iets aanpassen

1. Klik op **Add file** → **Upload files**.
2. Sleep het nieuwe bestand erin. Een bestand met dezelfde naam in dezelfde map wordt vervangen.
3. Klik op **Commit changes**. De website werkt zichzelf daarna bij, meestal binnen een paar minuten.

Zie je nog de oude versie? Ververs de pagina met Ctrl+F5 (Mac: Cmd+Shift+R).

## Op je eigen computer testen

Dubbelklikken op `index.html` werkt niet goed. Start in deze map een kleine webserver:

```bash
python3 -m http.server
```

Open daarna http://localhost:8000.
