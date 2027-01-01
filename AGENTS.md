# AGENTS.md — selfcoder

Kurze Orientierung für KI-Assistenten. **Diese Datei zuerst lesen, nicht die große README.**
Zum Finden: `rg -n "BEGRIFF"`. Große Dateien nur zeilenweise lesen (`sed -n`).

## Was ist das?
Die Webseite selfcoder.de, die die Self-Projekte vorstellt. Statische Seite, liegt auf GitHub Pages.

## Aufbau
- Next.js (App Router), React, Tailwind, Framer Motion. Seiten in `app/`, Bausteine in `components/`.
- Texte in `lib/i18n/`: eine Datei je Sprache (12 Sprachen), Typen in `types.ts`.
- `public/CNAME` ist die Domain und muss bleiben.

## Ablauf bei jeder Änderung
1. Stand holen (`git fetch`, `git status -sb`). „behind“ heißt: erst nachholen, dann ändern.
2. Kleinste nötige Änderung, danach die Tests unten.
3. Neue Versionsnummer, überall gleich: `package.json`, Badge in `README.md`. Oben in `CHANGELOG.md` eine Zeile 🇬🇧 und eine 🇩🇪.
4. Hochladen nur, wenn der Besitzer es ausdrücklich sagt. Der Push auf `main` baut und veröffentlicht die Seite sofort (`deploy.yml`).

## Testen
- `npm ci`, `npm run lint`, `npm run build` (erzeugt `out/`). Ansehen mit `npm run dev` auf Port 3220.
- Nicht auf einem Netzlaufwerk bauen, sondern in einer lokalen Kopie.
- Danach am Handy-Format und am großen Bildschirm ansehen.

## Regeln und Fallen
- Nur statisch: keine API-Routen und keine Server-Funktionen.
- Neuer Text heißt: in allen 12 Sprachen. Fehlt ein Schlüssel, bricht der Bau ab.
- Farben und Logo aus dem Brand-Kit: dunkel, Teal, kein Blau als Leitfarbe.
- Keine Dienste von fremden Servern einbinden, Schriften liegen lokal. Impressum und Datenschutz aktuell halten.
- Private Projekte hier nie nennen. Im Zweifel nachfragen.
