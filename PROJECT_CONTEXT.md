# SonosCast Privacy (Web) – Projektkontext

## Zweck
Statische Datenschutzseite der Android-App SonosCast (`..\Android`, `com.jwehe.sonoscast`), Fassung vom
22.08.2026 für Version 2.2. Verantwortlicher: ITCJW / Julian Wehe. Live-URL und Hosting: offen (im Repo nicht belegt).

## Architektur
- Eine Datei `index.html` (inline CSS, hell/dunkel, Sprache de), kein Build, keine Abhängigkeiten.
- `sonoscast-accessibility-disclosure-v7.mp4`: Video zur Offenlegung der Accessibility-Funktion (Play-Prüfung).
- CI: `.github/workflows/quality.yml` (prüft veröffentlichte Assets), `security-baseline.yml` (Secret-Scanning).

## Dauerhafte Entscheidungen
- Rein statisch, kein Tracking, keine Datenverarbeitung auf der Seite.
- Inhalt muss mit `..\Android\store\privacy-policy-de.md` und dem App-Stand (Version, versionCode) übereinstimmen.

## Externe Schnittstellen
Keine.

## Betrieb
- Deploy-Weg, Hosting, Backup: offen. Prüfung nur über den CI-Workflow `quality.yml`.

## Einschränkungen und Fallen
- Bei jedem App-Release Version/Datum und Datenschutzinhalt gegen den Build prüfen.
- Das Video ist groß; keine weiteren Binärdateien ohne Bedarf committen.

## Verworfene Ansätze
- Offen (nicht dokumentiert).
