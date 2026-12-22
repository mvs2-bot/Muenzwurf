# CLAUDE.md – Münzwurf

Kompakte Arbeitsgrundlage für Claude. Details für Nutzer stehen in `README.md`.
Sprache: immer Deutsch, kurz, Ergebnis zuerst. Keine Secrets/Keys ins Repo.

## Was ist das?
Statische PWA „Münzwurf – Entscheidungshilfe“ (Münze werfen + 9 Werkzeuge), gehostet auf
GitHub Pages (Branch `main`, Ordner `/`). Kein Build, kein Framework, keine Abhängigkeiten,
kein Backend: alle Daten im Local Storage des Geräts.

## Dateistruktur
| Datei | Zweck |
|---|---|
| `index.html` | ganze App: HTML, CSS (`<style>`), JS (ein `<script>` am Ende), SVG-Sprite (`#i-*`) |
| `/shared/ios-nav.js` | zentral aus `mvs2-bot.github.io/shared/` geladen (keine Kopie mehr, im SW-Cache); nur dort ändern |
| `sw.js` | Service Worker (Cache `muenzwurf-vNN`, Liste `ASSETS`) |
| `manifest.json` | PWA-Manifest inkl. `shortcuts` je Werkzeug |
| `grenzen.json` | vereinfachte Landesgrenzen (Natural Earth) für 197 Länder – nicht von Hand ändern |
| `icon*.svg/png`, `apple-touch-icon.png` | App-Icons (PNGs aus `icon.svg` / `icon-maskable.svg`) |
| `docs/` | Screenshots (nicht ausgeliefert) |

## Aufbau `index.html`
- Früh-Skript im `<head>`: setzt Theme aus `overall-theme` (gemeinsam mit allen mvs2-Apps, kein Aufblitzen); übernimmt einmalig das alte `mw.theme` und löscht es.
- Views: `<main class="view" id="view-<name>">` für `coin` (Start), `wuerfel`, `rad`, `zahlt`,
  `teams`, `zahl`, `folge`, `turnier`, `laender`, `ort`. Routing über Hash (`#rad` …) in `route()`; Register `TOOLS`.
- Dialoge: `#throwDlg` (Wurf-Animation), `#resDlg` (Münz-Ergebnis), `#toolDlg` (Werkzeug-Ergebnis
  über `showToolResult({...})`). `#updateToast` = „Neue Version – tippen zum Laden“.
- Hilfen: `$()`, `LS.get/set` (JSON im Local Storage), `randomInt()` (crypto, ohne Modulo-Bias),
  `ico(name)` für SVG-Symbole, `col(i)` → `var(--c{i})`.
- Zufall **immer** über `randomInt()` / `crypto.getRandomValues`, nie `Math.random`.
- URL-Parameter: `a`, `b`, `o` (2–6 Optionen, Komma), `n` (1–999 Würfe).

### Local-Storage-Schlüssel (Präfix `mw.`)
`mw.settings`, `mw.history` (max. 50), `mw.dice`, `mw.wheel`, `mw.pay`, `mw.teams`,
`mw.laender`, `mw.ort`, `mw.zahl`, `mw.folge`, `mw.paid` (Wer zahlt?), `mw.wheel.w` (Gewichte), `mw.turnier`, `mw.lists` (gespeicherte Listen, `listButton()`). Neue Schlüssel ebenfalls mit `mw.`; bestehende Formate abwärtskompatibel
lesen (siehe `normEntry()`).

## Design-Tokens (CSS-Variablen in `:root`, Dunkel in `:root[data-theme="dark"]`)
- Apple-Designsprache (Vorbild „Zuhause“): Systemschrift `--font`, 12–22 px, Basis 14 px.
- Flächen: `--bg` #f2f2f7 / #000, `--card` #fff / #1c1c1e, `--well`, `--hover`, `--line`, `--sep`.
- Text: `--ink`, `--text`, `--mute`.
- Akzent Türkis: `--p1` #007a87 / #40c8e0, dazu `--p1-soft`, `--p1-line`, `--on-p1`.
- Optionen A–F: `--c0` … `--c5` (Apple-Systemfarben, kontrastsicher), Text darauf `--on-c`.
- Münze: `--coin1..3`, `--coin-ink`. Radien `--radius` 18px, `--radius-s` 12px; `--shadow`, `--shadow-pop`.
- Symbole: Linien-SVGs aus dem Sprite (`<use href="#i-…">`), **keine Emojis** in der UI.
- Neue Farben nur als Token, immer hell **und** dunkel definieren. Ohne eigene Wahl folgt das Theme dem Gerät.
- Bewusst eine Spalte auf allen Geräten (600 px, ab 1600 px 680 px, Schrift 15 px); Hover nur `(hover: hover) and (pointer: fine)`, Touch-Block `(pointer: coarse)` (≥ 44 px) vor `prefers-reduced-motion`.

## Service Worker
- Navigation: network-first (3 s Timeout, dann Cache); übrige Dateien: stale-while-revalidate.
- Neue/umbenannte/entfernte Dateien → `ASSETS` anpassen **und** `CACHE` hochzählen.
- Änderungen an gecachten Dateien (inkl. `index.html`, `manifest.json`,
  Icons, `grenzen.json`) → Cache-Version hochzählen (Projektregel).

## Supabase / Dashboard
In diesem Repo derzeit **keine** Supabase-Anbindung und kein Dashboard (reine Client-App).
Kommt eine DB dazu: Migrationen unter `supabase/migrations/` ablegen, nur den
öffentlichen anon/publishable Key im Client, RLS aktiv, diese Datei ergänzen.

## Prüfen vor dem Push (keine Test-Suite vorhanden)
- **Git: immer direkt auf `main`** (vorher `git pull --rebase`), keine Feature-Branches, keine Pull Requests, nie Force-Push. Hängt Code von einer noch nicht eingespielten Migration ab: erst nach Stefans „eingespielt“ pushen.
- JS-Syntax: Skript aus `index.html` extrahieren und `node --check`; `sw.js` ebenso.
- JSON gültig (`manifest.json`); alle referenzierten Dateien/IDs/Sprite-Symbole existieren.
- Im Browser (Playwright) hell + dunkel, Handy-Breite, jedes `#werkzeug` einmal öffnen, Konsole fehlerfrei.
- README.md bei neuen Funktionen/Dateien aktualisieren.

## Arbeitsregeln (von Stefan)
**Router (vor jeder Aufgabe):**
1. Zusammenhängende Änderungen (App + Migration + Dashboard) in **einem** Worker-Thread.
2. Fall A – Mikro-Korrektur zum letzten Thread (< 30 Min, gleicher Bereich): bestehenden Thread nutzen.
3. Fall B (Standard) – neue Aufgabe: genau **ein** frischer Worker-Thread.
4. Fall C – nur bei ausdrücklich mehreren unabhängigen Aufgaben: je Aufgabe ein Thread.

**Worker-Ablauf:**
- Lesen: nur `CLAUDE.md`, relevante Skills (`.claude/skills/`) und gezielt betroffene Dateien.
- Bei „Idee“ / „Vorschlag“ / „prüfe“: erst Vorschlag + Mockup unter `/mnt/project-files/vorschlaege/`,
  Umsetzung erst nach „go“ / „los“.
- Reihenfolge: DB-Migration (mit Test) → Frontend → Dashboard; pro Repo ein abgestimmter Commit auf `main`.
- Selbstprüfung vor dem Push (siehe oben), kein separater Test-Thread.
- Architektur, Dateistruktur oder Schema ändern sich → `CLAUDE.md` im selben Commit anpassen (≤ 200 Zeilen).

**SQL-Migrationen (Stefan spielt selbst im Supabase SQL Editor ein):**
- Datei `/mnt/project-files/migrationen/<YYYYMMDDHHMMSS>_<name>.sql` an die Abschlussnachricht,
  inhaltsgleich mit der Migration im Repo.
- Kopf: kurzer deutscher Kommentar, nummeriert, was die Migration tut.
- Inhalt in `begin; … commit;`, idempotent (`if not exists`, `create or replace`, `drop … if exists`).
- Nach `commit;` immer:
  ```sql
  -- Migration als eingespielt markieren (sonst Drift)
  insert into supabase_migrations.schema_migrations (version, name)
  values ('<YYYYMMDDHHMMSS>', '<name>') on conflict (version) do nothing;
  ```
- Nachricht: „Datei komplett in den SQL Editor kopieren“ + ob vor oder nach dem Push des App-Codes.
- Nach dem Einspielen live (nur lesend) prüfen und kurz melden.

**Abschluss-Rückmeldung:** nur Repos, geänderte Dateien, Commit-Links auf `main`, SQL-Datei(en),
und ob noch etwas zu tun ist (z. B. Migration einspielen).

## Anzeigearten (Handy · Tablet · Desktop)
- Verbindlich für jede Änderung: `mvs2-bot.github.io/docs/ANZEIGEARTEN.md`. Handy < 768 px · Tablet = iPad Pro hoch und quer (Touch) · Desktop = MacBook (wenig Höhe) und QHD-Monitor (viel Breite, Inhalt begrenzen).
- Layout nach Breite (`768` / `1024` / `1600 px`), Bedienung nach Eingabe: `(pointer: coarse)` → Tippflächen ≥ 44 px, nichts nur per Hover; Hover-Effekte nur bei `(hover: hover) and (pointer: fine)`.
- Vor dem Push alle drei prüfen (Playwright): 390×844 · 834×1194 und 1194×834 mit Touch (iPad Pro 11″) · 1470×830 und 2560×1440.
