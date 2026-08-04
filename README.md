# UNASAT Afstudeerformulieren

Nieuwe schone GitHub Pages versie.

## Bestanden
- `index.html` = de webapp
- `.nojekyll` = voorkomt dat GitHub Pages bestanden probeert te verwerken via Jekyll
- `test.html` = testpagina om te checken of GitHub Pages werkt
- `assets/unasat-logo.png` = logo voor de webapp
- `templates/AB_afstudeerbegeleider/` = officiële PDF-templates

## Belangrijk
De PDF-output wordt niet opnieuw nagemaakt vanuit HTML. De app laadt de originele UNASAT PDF-templates uit de `templates` map en plaatst alleen ingevulde waarden, kruisjes, scores en handtekeningen erbovenop.

## GitHub Pages
Gebruik bij voorkeur een nieuwe repository met een simpele naam, bijvoorbeeld:

`unasat-formulieren`

Zet bij Settings > Pages:

- Source: Deploy from a branch
- Branch: main
- Folder: / (root)

Open daarna:

`https://jouwgebruikersnaam.github.io/unasat-formulieren/`
