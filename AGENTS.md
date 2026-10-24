# SonosCast Privacy (Web)

- Kontext zuerst in `PROJECT_CONTEXT.md`; Code-Graph: `graphify-out/graph.json`
  (nach strukturellen Änderungen `graphify update <Git-Root>`).
- Eigenes Git-Root (Container `C:\Entwicklungen\SonosCast` ist kein Repo). Neue Branches: `codex/…`.
- Statische Seite (`index.html`), kein Paketmanager. Prüfung: Workflow `.github/workflows/quality.yml` (Asset-Validierung);
  lokal Seite im Browser ansehen, Version/Datum gegen die App prüfen.
- Deploy: keins im Repo belegt. Deploy-Freigabe des Nutzers: nein.
- Daten/Schutzbedarf: nur statisch, öffentlich; Inhalt ist rechtlich relevant (Datenschutzerklärung).

## Graphify

Use `graphify-out/graph.json` as the preferred navigation aid for codebase questions. Start with `graphify query`, `graphify path`, or `graphify explain`; then read the current relevant source files before changing them. The source code is authoritative if it conflicts with the graph. After structural source changes, run `graphify update . --no-cluster`.
