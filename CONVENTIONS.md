# CONVENTIONS — Handwerk

## Dateinamen

- Kleinbuchstaben, Bindestriche, `.md`. Beispiel: `quickstart-creator-profil.md`.
- Pro Quadrant **genau ein** Top-Level-Ordner: `docs/tutorials/`, `docs/how-to/`, `docs/reference/`, `docs/explanation/`. Keine Ausnahmen, kein fünfter Quadrant.
- **Unterordner innerhalb eines Quadranten sind erlaubt**, wenn der Quadrant unübersichtlich wird (Faustzahl: ab ~7 Dateien). Beispiel: `docs/how-to/multi/lobby-erstellen.md`. Maximal eine Unterordner-Ebene — tiefer ist ein Strukturgeruch.
- Unterordner gruppieren nach **Thema, Modus oder Zielgruppe** (Single/Multi, Admin/User, CLI/Web), niemals nach Doku-Typ. Der Doku-Typ ist immer schon der Quadrant.

## Frontmatter (YAML)

Jede Seite beginnt mit:

```yaml
---
title: Klarer, kurzer Titel
type: tutorial | how-to | reference | explanation
audience: end-user | admin | developer | integrator
status: draft | review | stable
updated: 2026-05-11
---
```

## Überschriften

- `# H1` einmal pro Datei (= Titel).
- `## H2` für Abschnitte.
- Tiefer als `### H3` ist ein Geruch: meist sollte die Seite geteilt werden.

## Code-Blocks

- Immer mit Sprach-Tag: ` ```bash `, ` ```python `, ` ```yaml `.
- Echte, lauffähige Befehle. Keine Pseudoschnipsel.
- Eingabe und erwartete Ausgabe trennen, wenn die Ausgabe relevant ist.
- Lange Pfade auf relative Pfade verkürzen, wenn der Kontext es erlaubt.

## Pfade, Hostnamen, Beispieldaten

- Beispieldomain: `example.com`, nicht echte Domains.
- Beispiel-IPs: aus `192.0.2.0/24`, `198.51.100.0/24`, `203.0.113.0/24` (RFC 5737).
- Echte Pfade aus eigenem Setup (`/opt/myapp/...`) sind okay, wenn klar als Beispiel markiert.

## Bilder & Screenshots

- In `docs/_assets/` mit sprechendem Namen: `bidradar-rfq-detailansicht.png`.
- Alt-Text Pflicht. Nicht "Screenshot", sondern was zu sehen ist.
- PNG für UI, SVG für Diagramme.

## Verlinkung

- Relative Links innerhalb der Doku: `[Auth einrichten](../how-to/auth-einrichten.md)`.
- Externe Links nur, wenn sie Bestand haben (Standards, RFCs, offizielle Docs).

## Versionierung

- Wenn die Doku versioniert mit dem Code mitläuft: `docs/` im selben Repo.
- Wenn die Doku produktübergreifend ist: eigenes `*-docs`-Repo.

## Sprache

- Pro Projekt **eine** Sprache. Nicht mischen.
- Englisch nur, wenn die Zielgruppe es erwartet (z. B. Geth international).
