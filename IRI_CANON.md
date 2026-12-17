# IRI-Kanon (PUBLICATION)

Verbindliche IRI-Regeln für die veröffentlichten Ontologiepakete. Alle cMod-IRIs folgen `https://w3id.org/cmod/`.

---

## 1. Ziel-IRIs


| Rolle                                                                        | Ziel-IRI                                                                                                             |
| ---------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| Suite                                                                        | `https://w3id.org/cmod/`                                                                                             |
| Ontology-IRI (ohne `#`)                                                      | `https://w3id.org/cmod/ocp`, `https://w3id.org/cmod/occp`, `https://w3id.org/cmod/ould`, `https://w3id.org/cmod/amo` |
| Term-Namespace (mit `#`)                                                     | `https://w3id.org/cmod/ocp#`, `…/occp#`, `…/ould#`, `…/amo#`                                                         |
| `owl:imports` auf OCP/OCCP/OULD/AMO                                          | **ohne** `#`                                                                                                         |
| Prefix / `@prefix` / `@base` / `vann:preferredNamespaceUri` / `sh:namespace` | **mit** `#`                                                                                                          |
| OCP SHACL-Shapes                                                             | `https://w3id.org/cmod/ocp/shapes#` (Prefix `osh:`)                                                                  |
| OCCP SHACL-Shapes                                                            | `https://w3id.org/cmod/occp/shapes#` (Prefix `ocsh:`)                                                                |


`@base` mit Hash bleibt korrekt: relative Terme expandieren in den Term-Namespace. Die **Ontology-Resource** (`rdf:type owl:Ontology`) ist davon getrennt und hat **keinen** Hash.

---



## 2. Hash/Slash — Entscheidungsregel


| Konstrukt                                                 | Hash?                  | Beispiel                                    |
| --------------------------------------------------------- | ---------------------- | ------------------------------------------- |
| `owl:Ontology` Subject                                    | nein                   | `<https://w3id.org/cmod/ocp>`               |
| `owl:imports` cMod-Ontologie                              | nein                   | `owl:imports <https://w3id.org/cmod/ocp>`   |
| `@prefix ocp:` / `PREFIX ocp:`                            | ja                     | `@prefix ocp: <https://w3id.org/cmod/ocp#>` |
| `@base`                                                   | ja                     | `@base <https://w3id.org/cmod/ocp#>`        |
| `vann:preferredNamespaceUri`                              | ja                     | alle vier: `…/ocp#`, `…/occp#`, `…/ould#`, `…/amo#` |
| `sh:namespace` / SPARQL `PREFIX` in SHACL                 | ja                     | `"https://w3id.org/cmod/ocp#"`              |
| Term-IRI in Kommentaren (`### https://…/ocp#beginsAfter`) | ja (Term)              | `https://w3id.org/cmod/ocp#beginsAfter`     |
| Suite-URL (README, CITATION `url:`)                       | Slash, kein Modul-Hash | `https://w3id.org/cmod/`                    |


Falsch: Ontology-IRI `https://w3id.org/cmod/ocp#`; Import `…/ocp#`; Prefix ohne `#`.

---



## 3. Shapes und CURIEs

OCP- und OCCP-Shapes liegen in eigenen Namensräumen, `https://w3id.org/cmod/ocp/shapes#` und `https://w3id.org/cmod/occp/shapes#`. OULD- und AMO-Shapes liegen im jeweiligen Term-Namensraum (`ould:`, `amo:`). Das ist Absicht.

Der w3id-Pfad ist klein geschrieben (`cmod`), nicht wie der GitHub-Reponame `cMod`.

---

## 4. Pfade

Modul: [`_shared/publication_paths.py`](_shared/publication_paths.py).

| Rolle | Pfad (unter dem Suite-Root) |
|-------|----------------------------------|
| `PUBLICATION_ROOT` | dieses Verzeichnis (Parent von `_shared/`) |
| OCP TBox (**kanonisch, einzige**) | `OCP/TBOX/OCP_TBOX.ttl` |
| OCCP TBox | `OCCP/TBOX/OCCP_TBOX.ttl` |
| OULD TBox | `OULD/TBOX/OULD_TBOX.ttl` |
| AMO TBox | `AMO/TBOX/AMO_TBOX.ttl` |
| SHACL analog | `{OCP\|OCCP\|OULD\|AMO}/SHACL/*_SHACL-Shapes.ttl` |
| CONSTRUCT-Dirs | `{Paket}/SPARQL/construct/` |
| OCCP minimal CONSTRUCT | `OCCP/SPARQL/construct/10_phase_realization_flags.rq` |

**Verboten:** `OCCP/TBOX/OCP_TBOX.ttl` (Phantom; Runner retargeten auf die kanonische OCP-TBox).

`require_file(path, role)`: fehlendes **required**-Artefakt → Exception / Exit ≠ 0. Silent skip nur für optional dokumentierte Graphen (Fuseki-Live; OCCP-TBox in OCP-Query 09).