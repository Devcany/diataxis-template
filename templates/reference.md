---
title: TITEL — Substantiv ("Konfigurationsoptionen", "API-Endpunkte")
type: reference
audience: developer | admin
status: draft
updated: YYYY-MM-DD
---

<!--
REFERENCE = NACHSCHLAGEN.
Der Leser weiß, was er sucht, und will es schnell finden.
Ziel: Vollständigkeit, Konsistenz, Präzision.

Regeln:
- KEIN Lernpfad, KEINE Erzählung. Tabellen, Listen, formale Struktur.
- Jede Option/jeder Endpunkt nach gleichem Schema.
- Alphabetisch oder nach klarer fachlicher Ordnung (z. B. Lifecycle).
- KI-Anteil hier am höchsten. Aber: jeder Default-Wert muss verifiziert sein.
-->

# TITEL

<Ein Satz: was wird hier dokumentiert?>

## Übersicht

| Name | Typ | Default | Pflicht |
|---|---|---|---|
| `option_a` | string | `"info"` | nein |
| `option_b` | int | — | ja |

## `option_a`

- **Typ:** string
- **Default:** `"info"`
- **Erlaubte Werte:** `debug`, `info`, `warn`, `error`
- **Wirkung:** <ein Satz, präzise>
- **Beispiel:**
  ```yaml
  option_a: debug
  ```

## `option_b`

- **Typ:** int
- **Default:** — (Pflicht)
- **Wertebereich:** 1–65535
- **Wirkung:** <ein Satz>
- **Beispiel:**
  ```yaml
  option_b: 8080
  ```

## Siehe auch

- [How-To: Konfiguration anpassen](../how-to/...md)
