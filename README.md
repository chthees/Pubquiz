# Pubquiz

Ein Pubquiz fürs Handy: 4 Runden, 54 Fragen (Wissen, Wortspiele, Karten, Schätzfragen, Musik).
Alles steckt in einer einzigen Datei, `index.html`, ohne Build-Schritt und ohne externe Abhängigkeiten.

## Spielen

Jeder öffnet den Link auf dem eigenen Handy: **https://chthees.github.io/Pubquiz/**

Der Fortschritt wird lokal im Browser gespeichert (`localStorage`). Nach jeder Runde vergleicht ihr die Punkte.

## Lokal testen

`index.html` einfach im Browser öffnen.

## Veröffentlichen (GitHub Pages)

Repository → **Settings → Pages** → Source: *Deploy from a branch*, Branch: `main`, Ordner: `/ (root)`.
Nach jedem Push auf `main` ist die neue Version nach ca. einer Minute online.
