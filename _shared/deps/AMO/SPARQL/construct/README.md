# AMO CONSTRUCT-Queries (PUBLICATION)

SPARQL CONSTRUCT-Queries zur Anreicherung von AMO-ABoxen. In diesem Publikationspaket ist dieses Verzeichnis die autoritative Quelle.

## Dateien

| Nr | Datei | Inferenz |
|----|-------|----------|
| 01 | `01_isSpatialScopeOf.rq` | hasSpatialScope (invers) → isSpatialScopeOf |

## 01_isSpatialScopeOf.rq

Materialisiert die inverse Property `amo:isSpatialScopeOf` aus vorhandenen `amo:hasSpatialScope`-Tripeln. Ermöglicht anchor-zentrierte SPARQL-Abfragen (z. B. „Welche Entitäten sind an diesem Anchor gebunden?“) ohne OWL-Reasoning.

- **Idempotent**: Nur fehlende Tripel werden ergänzt (`FILTER NOT EXISTS`).
- **Verwendung**: Auf Graph mit hasSpatialScope-Tripeln ausführen; Ergebnis in Ziel-Graph mergen oder per INSERT in Store schreiben.
