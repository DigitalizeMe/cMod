# cMod – Chronological Model Ontology Suite

**Eine modulare Ontologie-Suite für die semantische Modellierung chronologischer Prozesse und räumlicher Verortung im Bauwesen.**

A modular ontology suite for semantic modeling of chronological processes and spatial scoping in the built environment.

---

## Überblick / Overview

cMod (Chronological Model) ist ein Rahmenwerk aus vier aufeinander abgestimmten Ontologien, das gemeinsam mit etablierten W3C-Standards (OWL-Time, PROV-O, GeoSPARQL) eine umfassende semantische Beschreibung von Bauwerken über ihren gesamten Lebenszyklus ermöglicht.

cMod (Chronological Model) is a framework of four coordinated ontologies that, together with established W3C standards (OWL-Time, PROV-O, GeoSPARQL), enables comprehensive semantic description of built assets throughout their entire lifecycle.

---

## Ontologien / Ontologies

| Ontologie | IRI | Beschreibung |
|-----------|-----|--------------|
| **OCP** | `https://w3id.org/cmod/ocp` | Ontology for Chronological Processes – Domänenunabhängige Erweiterung von OWL-Time für iterative und unvollendete Prozesse |
| **OCCP** | `https://w3id.org/cmod/occp` | Ontology for Chronological Construction Processes – Bauspezifische Phasen (PhaseA–PhaseM) und Lebenszyklen |
| **OULD** | `https://w3id.org/cmod/ould` | Ontology for Updates and Linked Data – Versionierung und Provenienz mit PROV-O-Integration |
| **AMO** | `https://w3id.org/cmod/amo` | Area Model Ontology – Räumliche Verortung mit Areas, Anchors und GeoSPARQL-Integration |

Term-Namespace, jeweils `#` anhängen (e.g. `https://w3id.org/cmod/ocp#`). Siehe auch [iri_stub/README.md](iri_stub/README.md).

---

## Abhängigkeiten / Dependencies

```
              ┌─────────────┐     ┌─────────┐
              │  OWL-Time   │     │ PROV-O  │
              │   (W3C)     │     │ (W3C)   │
              └──────┬──────┘     └────┬────┘
                     │                 │
                     ▼                 ▼
               ┌─────────┐      ┌─────────┐
               │   OCP   │      │  OULD   │
               └────┬────┘      └────┬────┘
                    │                 │
                    ▼                 │
               ┌─────────┐            │
               │  OCCP   │            │
               │(extends │            │
               │  OCP)   │            │
               └─────────┘            │
                    │                 │
        ┌───────────┴─────────┐       │
        │                       │     │
        ▼                             ▼
  ┌───────────┐          ┌─────────────┐
  │GeoSPARQL  │          │     AMO     │
  │  (OGC)    │          │ imports:    │
  └─────┬─────┘          │ OCP, OULD,  │
        │                │ GeoSPARQL   │
        └────────────────┴─────────────┘
```

### Externe Abhängigkeiten / External Dependencies

- **OWL-Time** (`http://www.w3.org/2006/time#`), W3C-Standard für zeitliche Konzepte
- **PROV-O** (`http://www.w3.org/ns/prov-o#`), W3C-Standard für Provenienz
- **GeoSPARQL** (`http://www.opengis.net/ont/geosparql`), OGC-Standard für räumliche Daten
- **Dublin Core Terms** (`http://purl.org/dc/terms/`), Metadaten-Vokabular

---

## Struktur / Structure

```
cMod/
├── README.md              # Diese Datei / This file
├── catalog.ttl            # DCAT-Katalog aller Ontologien
├── CITATION.cff           # Zitierinformationen
├── index.html             # Redirect auf docs/index.html
├── docs/                  # GitHub-Pages-Landingpage (en/de)
├── iri_stub/              # Historischer Landing-Stub (nicht Pages-Ziel)
├── w3id_registration/     # w3id-.htaccess-Entwurf (delivery/ = 303)
├── run_cma_offline.py     # CMA-Standalone-Runner
├── _runner/               # Suite-Runner und Lockfile
├── _shared/               # CMA-Pipeline, deps-Kopien der vier Module
└── CMA/                   # Integrierte ABox-Beispiele
    ├── README.md
    ├── CMA1/              # EcoSmart Office Building (15 Szenarien)
    │   └── series/
    └── CMA2/              # Area Model Integration (4 Szenarien)
        └── series/
```

Die vier Ontologien liegen in getrennten Repositories, je mit GitHub und w3id-Modul-IRI.

**OCP** [https://github.com/DigitalizeMe/OCP](https://github.com/DigitalizeMe/OCP), IRI [https://w3id.org/cmod/ocp](https://w3id.org/cmod/ocp).

**OCCP** [https://github.com/DigitalizeMe/OCCP](https://github.com/DigitalizeMe/OCCP), IRI [https://w3id.org/cmod/occp](https://w3id.org/cmod/occp).

**OULD** [https://github.com/DigitalizeMe/OULD](https://github.com/DigitalizeMe/OULD), IRI [https://w3id.org/cmod/ould](https://w3id.org/cmod/ould).

**AMO** [https://github.com/DigitalizeMe/AMO](https://github.com/DigitalizeMe/AMO), IRI [https://w3id.org/cmod/amo](https://w3id.org/cmod/amo).

---

## CMA – Chronological Model ABox

Die CMA (Chronological Model ABox) enthält integrierte Beispiel-Instanzen, die alle cMod-Ontologien gemeinsam nutzen.

Siehe [CMA/README.md](CMA/README.md).

### CMA1 – EcoSmart Office Building

15 aufeinander aufbauende Szenarien eines fiktiven Bürogebäudes.
- Planung und Genehmigung
- Bauausführung und Abnahme
- Nutzung und Wartung
- Schäden und Reparatur
- Dekonstruktion

### CMA2 – Area Model Integration

4 Szenarien zur räumlichen Verortung mit amo.
- Areas und Anchors
- Gebäude-Zuordnung zu Arealen
- Spatial Scoping

---

## Verwendung / Usage

### Ontologien importieren / Importing Ontologies

```turtle
@prefix owl: <http://www.w3.org/2002/07/owl#> .

<http://example.org/my-ontology>
    a owl:Ontology ;
    owl:imports <https://w3id.org/cmod/ocp> ;
    owl:imports <https://w3id.org/cmod/occp> ;
    owl:imports <https://w3id.org/cmod/ould> ;
    owl:imports <https://w3id.org/cmod/amo> .
```

### SPARQL-Abfragen / SPARQL Queries

```sparql
PREFIX ocp: <https://w3id.org/cmod/ocp#>
PREFIX occp: <https://w3id.org/cmod/occp#>
PREFIX ould: <https://w3id.org/cmod/ould#>
PREFIX amo: <https://w3id.org/cmod/amo#>
PREFIX time: <http://www.w3.org/2006/time#>

SELECT ?phase ?instant ?time
WHERE {
    ?phase a occp:PhaseA_Planning ;
           ocp:hasActualBeginning ?instant .
    ?instant ocp:hasActualTime ?time .
}
```

---

## Validierung / Validation

Jede Ontologie enthält SHACL-Shapes zur Validierung (je Repository unter `SHACL/`).

**CMA-CONSTRUCT-Kette.** Vor SHACL materialisiert die Pipeline den zusammengeführten CMA-Graphen. Die Skripte liegen nach dem Transfer in diesem Suite-Repository unter `_shared/`, siehe [materialize_cma_publication.py](https://github.com/DigitalizeMe/cMod/blob/main/_shared/materialize_cma_publication.py), [CMA_CONSTRUCT_reference.md](https://github.com/DigitalizeMe/cMod/blob/main/_shared/CMA_CONSTRUCT_reference.md) und [pipeline_order.py](https://github.com/DigitalizeMe/cMod/blob/main/_shared/pipeline_order.py).

### Standalone (this repository)

CMA1 and CMA2 run from this package root. TBox, SHACL and CONSTRUCT of OCP, OCCP, OULD and AMO lie under `_shared/deps/` when the sibling folders are absent. GitHub ZIP extracts named `cMod-main` are accepted.

```text
pip install -r _runner/requirements_lock.txt
python run_cma_offline.py
```

### Full suite

The unified runner needs all five module folders as siblings (`OCP`, `OCCP`, `OULD`, `AMO`, `cMod`). A clone of only this repository is not sufficient for the OCP, OCCP, OULD and AMO suites.

From the suite root (the parent of those five folders):

```text
pip install -r _runner/requirements_lock.txt
python _runner/validate.py
```

Details zur Umgebung, Abhängigkeiten und zu optionalen Parametern stehen in [`_runner/README.md`](_runner/README.md).

Per-package release certificates liegen in den Modul-Repositories, siehe [OCP/VALIDATION.md](https://github.com/DigitalizeMe/OCP/blob/main/VALIDATION.md), [OCCP/VALIDATION.md](https://github.com/DigitalizeMe/OCCP/blob/main/VALIDATION.md), [OULD/VALIDATION.md](https://github.com/DigitalizeMe/OULD/blob/main/VALIDATION.md), [AMO/VALIDATION.md](https://github.com/DigitalizeMe/AMO/blob/main/VALIDATION.md) und [CMA/VALIDATION.md](CMA/VALIDATION.md).

**SHACL reference.** pyshacl (not GraphDB SHACL for certificate). Runners **as is**, at your own risk.

### Runner pipeline

The runner is a local, offline check of the frozen package. It does not fetch anything from the network.

```text
  frozen .ttl + .rq
  (TBox, SHACL, ABox, queries)
           |
           v
  +------------------------------+
  | 1  Load and offline imports  |
  |    iri_map, local copies     |
  |    aCQ unless --stored-acq   |
  +--------------+---------------+
                 |
                 v
  +------------------------------+
  | 2  CONSTRUCT pipeline        |
  |    rdflib, pipeline_order    |
  |    derived triples into ABox |
  +--------------+---------------+
                 |
                 v
  +------------------------------+
  | 3  SHACL (pyshacl)           |
  |    enriched graph vs shapes  |
  |    including failcases       |
  +--------------+---------------+
                 |
                 v
  +------------------------------+
  | 4  SPARQL series (rdflib)    |
  |    SELECT vs expected CSV    |
  |    CONSTRUCT isomorphism     |
  +--------------+---------------+
                 |
                 v
  +------------------------------+
  | 5  Sort and hash comparison  |
  |    vs fl_v8_261211           |
  |    and ontology digest       |
  +--------------+---------------+
                 |
                 v
         report.md / run.json
```

1. **Inputs and offline import resolution.** The runner loads the frozen `.ttl` files (TBox, SHACL, ABox) and `.rq` queries from disk. It applies `iri_map` and resolves external `owl:imports` onto local copies under `_runner/imports/`. No internet access is used. In the default run (without `--stored-acq`) the `aCQ` files are generated fresh and compared with the stored `aCQ` files.

2. **CONSTRUCT pipeline (`rdflib`).** CONSTRUCT queries are executed in the fixed order from `_shared/pipeline_order.py`. The ABox graph is enriched with the derived triples.

3. **SHACL validation (`pyshacl`).** The graph after CONSTRUCT enrichment is checked against the SHACL shapes (`inference=rdfs`, `advanced=True`), including targeted negative tests and failcases.

4. **SPARQL query series and CONSTRUCT verification (`rdflib`).** `SELECT` query series are run against the expected CSV files. CONSTRUCT queries are additionally checked individually by graph isomorphism and against the documented order (`pipeline_order`).

5. **Determinism and hash comparison.** Results are sorted deterministically and compared with the stored reference hashes of run `fl_v8_261211` and with the ontology digest in `run.json`.

All domain logic lives in the frozen `.ttl` and `.rq` files. The runners are only the reproducible offline frame around `rdflib` and `pyshacl`. Entry points are `run_<module>_offline.py` for a single module (here `run_cma_offline.py`) and `validate.py` for the full suite.

---

## FAIR Principles

Die cMod-Ontologien folgen den FAIR-Prinzipien.

- **Findable** bedeutet persistenter IRI, DCAT-Katalog
- **Accessible** bedeutet HTTP-Zugriff, Content Negotiation (TTL/HTML)
- **Interoperable** bedeutet Integration mit W3C-Standards (OWL-Time, PROV-O, SHACL)
- **Reusable** bedeutet CC-BY-4.0 license, umfassende Dokumentation, CITATION.cff

---

## Publikation / Publication

Persistent identifiers use `https://w3id.org/cmod/...` (ontology IRIs without `#`, term namespaces with `#`). The w3id.org reservation for these paths is complete. The GitHub Pages root `index.html` redirects to `docs/index.html`. The historical landing stub remains under [iri_stub/](iri_stub/) and is not the Pages target. Content negotiation (303) is prepared in [w3id_registration/delivery/.htaccess](w3id_registration/delivery/.htaccess), see [iri_stub/README.md](iri_stub/README.md).

Remaining publication work includes content negotiation and a Zenodo deposit when ready.

---

## Lizenz / License

CC-BY-4.0, siehe [LICENSE](LICENSE) (Suite) und die `LICENSE` in jedem Modul-Repository auf GitHub.

---

## Zitierung / Citation

Zitierinformationen stehen in [CITATION.cff](CITATION.cff).

---

## Kontakt / Contact

**Albrecht Vaatz**

- Projekt cMod, Chronological Model Ontology Suite
- Repository `https://w3id.org/cmod/`

---

## Verwandte Dokumentation / Related Documentation

- [OCP Documentation](https://github.com/DigitalizeMe/OCP/blob/main/Documentation/EN/Title_Page_and_Introduction.md)
- [OCCP Documentation](https://github.com/DigitalizeMe/OCCP/blob/main/Documentation/EN/Title_Page_and_Introduction.md)
- [OULD Documentation](https://github.com/DigitalizeMe/OULD/blob/main/Documentation/EN/Title_Page_and_Introduction.md)
- [AMO Documentation](https://github.com/DigitalizeMe/AMO/blob/main/Documentation/EN/Title_Page_and_Introduction.md)
