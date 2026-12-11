# Onze potjes

Huishoudapp voor Bart en Fleur. Alle gegevens blijven op het eigen apparaat (localStorage). Er gaat niets naar een server.

## Online zetten (GitHub Pages)
1. Maak een repository, bijvoorbeeld `onze-potjes`, en upload alle bestanden uit deze map.
2. Settings → Pages → Source: "Deploy from a branch", branch `main`, map `/ (root)` → Save.
3. Na een minuut staat de app op `https://<gebruikersnaam>.github.io/onze-potjes/`.

## Op de telefoon zetten
- iPhone: open de link in Safari → Deel → "Zet op beginscherm".
- Android: open de link in Chrome → menu (⋮) → "Toevoegen aan startscherm" / "App installeren".

## Nieuwe versie uploaden
- Vervang de bestanden in dezelfde repository (zelfde adres = gegevens blijven bewaard).
- Verhoog in `sw.js` het nummer in `CACHE` (nu `onze-potjes-v3`, de volgende keer `v4`).
- Maak voor de zekerheid eerst een export in de app (Instellingen → Exporteren).
