# CMA – Chronological Model ABox

Die CMA (Chronological Model ABox) enthält integrierte Beispiel-Instanzen,
die alle cMod-Ontologien (OCP, OCCP, OULD, AMO) gemeinsam nutzen.

## Zweck

Während die einzelnen Ontologien (OCP, OCCP, OULD, AMO) jeweils eigene,
auf ihre Konzepte fokussierte ABox-Beispiele enthalten, demonstriert die CMA
das Zusammenspiel aller Ontologien in realistischen Szenarien.

## CMA1 – EcoSmart Office Building

Fiktives Szenario eines Bürogebäudes von der Planung bis zur Dekonstruktion.

| Element | Beschreibung |
|---------|--------------|
| **S01–S15** | 15 aufeinander aufbauende Stufen, S07, S10 und S14 nutzen Remove-Dateien und Deltas gemäß `CMA1/series/README.md` |
| **Ontologien** | OCP (Prozesse, Phasen) + OCCP (Bauphasen) + OULD (Updates, Versionen) |
| **Themen** | Planung, Review-Zyklen, Baustart, Abnahme, Nutzung, Wartung, Schäden, Reparatur, Dekonstruktion |

Der Ordner ist `CMA1/series/`.

## CMA2 – Area Model Integration

Erweiterung mit AMO für räumliche Verortung.

| Element | Beschreibung |
|---------|--------------|
| **S01–S04** | 4 Beispiele |
| **Ontologien** | OCP + OCCP + OULD + AMO |
| **Themen** | Areas, Anchors, Spatial Scope, Gebäude-Zuordnung zu Arealen |

Der Ordner ist `CMA2/series/`.

## Voraussetzungen

Für das Verständnis der CMA-Beispiele empfiehlt sich zunächst die Lektüre
der einzelnen Ontologie-Dokumentationen auf GitHub und die Modul-IRIs unter w3id.org.

1. **OCP** [GitHub](https://github.com/DigitalizeMe/OCP), IRI [https://w3id.org/cmod/ocp](https://w3id.org/cmod/ocp), chronologische Prozesse
2. **OCCP** [GitHub](https://github.com/DigitalizeMe/OCCP), IRI [https://w3id.org/cmod/occp](https://w3id.org/cmod/occp), bauspezifische Phasen
3. **OULD** [GitHub](https://github.com/DigitalizeMe/OULD), IRI [https://w3id.org/cmod/ould](https://w3id.org/cmod/ould), Updates und Versionierung
4. **AMO** [GitHub](https://github.com/DigitalizeMe/AMO), IRI [https://w3id.org/cmod/amo](https://w3id.org/cmod/amo), räumliche Verortung

## Validierung

Die CMA-Beispiele prüft das Runner-Paket im Suite-Repository. Nach dem Transfer nach `DigitalizeMe/cMod` liegt es unter `_runner/` neben `_shared/`. Vom **Repository-Wurzelverzeichnis** von `DigitalizeMe/cMod` aus.

```text
python _runner/validate.py
```

[Haupt-README des Suite-Repos](../README.md) und [`_runner/README.md`](../_runner/README.md) beschreiben die Abhängigkeiten (`requirements_lock.txt` liegt unter `_runner/`) und den Aufruf innerhalb eines größeren Monorepos.

**SHACL-Profile.** CMA1 (EcoSmart Office Building) hat kein Flächenmodell, daher werden nur die SHACL-Dateien von OCP, OCCP und OULD angewendet, **nicht** AMO. CMA2 (Area Model Integration) nutzt zusätzlich AMO-SHACL. Vollständige AMO-ABox-Prüfung siehe das AMO-Repository.

Der Runner führt Syntax-Validierung (Turtle-Parsing), SHACL-Validierung gegen alle relevanten Shapes laut `expected_validation.csv` und davor die vollständige CMA-CONSTRUCT-Materialisierung über [`../_shared/materialize_cma_publication.py`](../_shared/materialize_cma_publication.py), bevor SHACL läuft, siehe [`../_shared/CMA_CONSTRUCT_reference.md`](../_shared/CMA_CONSTRUCT_reference.md).

## Lizenz

CC-BY-4.0, siehe [LICENSE](../LICENSE) (cMod-Suite).
