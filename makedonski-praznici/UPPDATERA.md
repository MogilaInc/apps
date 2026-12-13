# Så pushar du en uppdatering

Appen hämtar `holidays.json` från samma mapp som `index.html`. Appen söker efter en ny version när den öppnas, en gång i timmen när den är aktiv, och när man trycker på **Sök efter uppdatering**.

## Steg

1. Öppna `holidays.json`.
2. Gör ändringen (se exemplen nedan).
3. **Höj `rev` med 1** och sätt `updated` till dagens datum. Höjer du inte `rev` ser ingen uppdateringen.
4. Skriv gärna en kort förklaring i `notes` och eventuellt punkter i `changes` (max 8). Annars visar appen själv vilka datum som ändrats.
5. Ladda upp den nya `holidays.json`. `index.html` behöver inte ändras.

Användarna får en gul ruta med ändringarna och trycker **Uppdatera nu**.

## Exempel

**Flytta ett datum ett visst år** (t.ex. när bajram tillkännages):

    "overrides": { "kurban|2027": "2027-05-17" }

**Stryka en högtid ett visst år:**

    "overrides": { "zadus3|2027": null }

**Lägga till en ny årlig högtid** (fast datum, nya stilen):

    { "id": "naum", "mk": "Св. Наум Охридски", "sv": "Beskrivning.", "cat": "ort", "d": "07-03" }

**Lägga till en engångsdag:**

    { "id": "extra-2027", "mk": "Неработен ден", "sv": "Extra ledig dag.", "cat": "stat", "on": "2027-03-15", "off": "all" }

## Infotexter

Varje högtid kan ha ett `info`-fält som visas när man trycker på dagen:

    "info": {
      "bg": "Varför man firar – bakgrund i 1–3 meningar.",
      "how": ["Sed 1", "Sed 2", "Sed 3"],
      "food": "Traditionell mat (valfritt).",
      "say": "Hälsning på makedonska (valfritt)."
    }

Rätta en text genom att ändra den, höja `rev` och ladda upp. Fastedagar räknas fram automatiskt och skrivs inte här.

## Fält

- `id`: unikt, bokstäver/siffror/bindestreck. Ändra aldrig id på en befintlig högtid: telefonerna känner igen händelsen på id + år.
- `cat`: `stat`, `ort`, `folk`, `mus` eller `sam`.
- `off` (valfritt): `all`, `ort`, `mus`, `kat`, `jud`, `rom`, `vla`, `alb`, `tur`, `srb`, `bos`.
- Datum, exakt ett av: `d` (MM-DD varje år), `on` (YYYY-MM-DD en gång), `e` (dagar från ortodox påsk), `w` (dagar från västlig påsk), `sat` (lördagen före MM-DD), `isl` (`fitr`/`adha`), `heb` (`yk`).

Felaktiga rader hoppas över och appen fortsätter att fungera.

## Telefonerna

Händelser som redan importerats ändras inte av sig själva. Efter en uppdatering ber appen användaren att exportera igen. Filen har samma ID:n och ett högre versionsnummer, så kalendern ska ersätta den gamla händelsen i stället för att lägga till en kopia.

## Ny appversion

Ändrar du i `index.html` och vill att alla laddar om: höj `APP_VERSION` i `index.html` och `app` i `holidays.json` till samma nya siffra.
