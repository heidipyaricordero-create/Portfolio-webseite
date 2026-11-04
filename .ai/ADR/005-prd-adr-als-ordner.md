# ADR-005: PRD und ADR als Ordner mit Einzeldateien

**Status:** Accepted  
**Date:** 2026-07-30

**Context:** PRD und ADR waren einzelne Dateien, die keine chronologische Historie abbildeten. Jede Anfrage sollte eigene Dokumente erhalten.

**Decision:** PRD und ADR werden zu Ordnern. Jede Anforderung/Entscheidung erhält eine eigene nummerierte .md-Datei (z.B. PRD/002-feature-title.md, ADR/005-decision-title.md).

**Consequences:** Vollständige Implementierungshistorie, bessere Nachvollziehbarkeit, einfacheres Referenzieren einzelner Entscheidungen.
