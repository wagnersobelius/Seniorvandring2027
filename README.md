# Seniorvandring 2027

En responsiv webbsida som visar kalenderhändelser från ett Google Kalkylark. Sidan hämtar första fliken som CSV när den öppnas och uppdaterar automatiskt varje minut. Varje daterad rad visas som ett eget kort med en nedladdningsbar kalenderfil. Besökare kan söka bland träffarna och se hur många kalenderhändelser som visas.

## Google Kalkylark

Sidan är konfigurerad för detta kalkylark:

`https://docs.google.com/spreadsheets/d/1_Avk9SnPo9cyQIpj13VoQ5OA0rE7WbG0c8LAEPrLpbY/edit`

Kalkylarket måste delas så att **Alla med länken** kan visa det. Endast innehållet i den valda fliken är offentligt läsbart. Om du vill byta kalkylark eller flik ändrar du `SHEET_ID` respektive `SHEET_GID` i `index.html`.

Webbsidan använder första raden som kolumnrubriker och behöver minst en `Datum`-kolumn. Den visar alla daterade rader i den valda fliken, sorterade efter datum. Om du vill byta kalkylark eller flik ändrar du `SHEET_ID` respektive `SHEET_GID` i `index.html`. Innehållet läses direkt från Google och sparas inte i repot.

## Publicera webbplatsen

GitHub Actions-workflödet i `.github/workflows/pages.yml` publicerar webbplatsen på GitHub Pages vid ändringar till `main`. Aktivera GitHub Pages om det behövs under **Settings → Pages**, med **GitHub Actions** som källa. Webbplatsens adress visas där när den har publicerats.

> En statisk webbplats kan inte läsa ett privat kalkylark med Google-inloggning. Publicera inte känslig information i ett kalkylark som görs tillgängligt via länk.
