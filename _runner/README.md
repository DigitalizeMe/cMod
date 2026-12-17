# Runner für die veröffentlichten Ontologiepakete

Der Runner prüft die Ontologiepakete OCP, OCCP, OULD, AMO und cMod ohne weitere Werkzeuge. Er validiert die ABox-Serien und Failcases mit SHACL, prüft die CONSTRUCT-Abfragen und vergleicht die SPARQL-Serien mit den hinterlegten Ergebnissen.

## Aufruf

Aus dem Suite-Root, der die Pakete OCP, OCCP, OULD, AMO und cMod enthält:

```text
python -m venv .venv
.venv/bin/pip install -r _runner/requirements_lock.txt
.venv/bin/python _runner/validate.py
```

Die Ergebnisse landen in `validation_out/`. Ein anderer Ordner geht mit `--out <Ordner>`. Exit 0 heißt, alles entspricht den Sollwerten. Exit 1 heißt Abweichung, Exit 2 Konfigurationsfehler.

Der Runner liest nur aus diesem Suite-Root.

## Was geprüft wird

| Suite | Inhalt |
|---|---|
| `OCP`, `OCCP`, `OULD`, `AMO`, `CMA1`, `CMA2` | SHACL je ABox laut `expected_validation.csv`, Failcases mit erwarteten Verstößen |
| `OCP_construct`, `OCCP_construct`, `OULD_construct` | CONSTRUCT-Eingabe, Abfrage und erwartetes Ergebnis per Graph-Isomorphie |
| `OCP_queries`, `OCCP_queries`, `OCCP_change_queries`, `OULD_queries`, `AMO_queries` | SPARQL-Serien gegen `expected_results/` |
| `Alignments` | Termprüfung der Alignments auf undefinierte cMod-Terme |
| `OCP_order`, `OCCP_order`, `OULD_order`, `AMO_order` | jede `.rq` in `*/SPARQL/construct/` steht in der Reihenfolge aus `_shared/pipeline_order.py` und umgekehrt |

Die Suiten stehen in `manifest.yaml`. Die CONSTRUCT-Reihenfolge kommt aus `_shared/pipeline_order.py`. Alle Sollwerte stehen in den Paketordnern, nie im Code.

## Serien aus Deltas (`series` und `series_compose`)

Die ABox-Serien können statt als Vollkopie je Stufe als Deltas liegen. Der optionale Manifest-Schlüssel `series` je Validierungssuite zeigt auf `SERIES.csv` (zum Beispiel `ABOX/series/SERIES.csv` relativ zum Paketordner). Ohne diesen Schlüssel liest der Runner die Stufendateien unverändert vom Baum.

Ist `series` gesetzt, setzt `_shared/series_compose.py` jede Stufe als Graph(Basis) plus Delta minus Remove zusammen. Der Runner legt den virtuellen Datensatz unter dem heutigen Dateinamen ab (zum Beispiel `series/OCP_S05_ProcessInterval.ttl`). SHACL, Abfragepaarung und Ergebnis-Digest bleiben mit dem Vollkopien-Stand vergleichbar. Eigenständige Stufen haben eine leere Basis (OCCP S26, CMA2 S04).

`SERIES.csv` hat die Spalten `stufe;basis;delta;remove;vollkopie;kanon_sha256`. Deltas liegen unter `series/deltas/` als `<Stufenname>.delta.ttl` (neue Tripel, mit Goal-Kommentar) und bei entfallenden Tripeln zusätzlich `<Stufenname>.remove.ttl`. Eine Vollstufe bleibt als Datei (OCP S16, OCCP S25, OULD S12, CMA1 S15, CMA2 S03). Weitere Vollkopien erzeugt nur `--materialize`, sie werden nicht eingecheckt.

Der Prüfposten `series_integrity` prüft je Serie den kanonischen SHA-256 (`rdflib.compare.to_canonical_graph`, N-Triples zeilenweise sortiert), die Isomorphie jeder als Datei vorhandenen Vollstufe und das Monotonieprotokoll (welche Stufen Tripel entfernen). Er steht getrennt im Bericht und in `run.json` unter `series_integrity`. Er geht nicht in den Ergebnis-Digest ein.

Werkzeug, unabhängig vom Runner:

```text
python _shared/series_compose.py --check OCP/ABOX/series
python _shared/series_compose.py --materialize ./materialize_ocp_voll OCP/ABOX/series
```


## SHACL-Einstellungen

pySHACL läuft mit `inference="rdfs"`, `advanced=True` und `allow_warnings=False`. Die TBox-Hülle ist der `ont_graph`. Die externen Importe aus `_runner/imports` gehören standardmäßig dazu.

Warum `allow_warnings=False`. Mit dieser Einstellung macht auch eine reine Warning das Ergebnis `conforms` falsch. Das ist gewollt. Eine Warning soll im Lauf sichtbar werden und nicht im Bericht untergehen. Jede erwartete Warning steht darum ausdrücklich in `expected_validation.csv` mit dem Präfix `W:`. Eine Datei mit nur erwarteten Warnings hat die Erwartung `gueltig` (Warnings stehen in `erwartete_verstoesse` mit `W:`-Präfix). Eine unerwartete Warning erscheint als Abweichung. Mit `allow_warnings=True` gälte eine Datei mit Warnings als gültig. Neue Warnings fielen dann nur noch über den Vergleich der Treffer auf. Die Erwartungen müssten dafür umgeschrieben werden.

OCP, OCCP und AMO tragen für einen Warning-Negativtest in expected_validation.csv die Erwartung ungueltig. OULD trägt dafür gueltig.

Die Schwere eines Treffers kommt aus der Shape. Ein `sh:severity` innerhalb von `sh:sparql` wertet pySHACL nicht aus. Warnungen stehen in eigenen NodeShapes mit der Schwere Warning.

Pflichtspalten. Erwartungsdateien vom Typ csv können die Spalte `pflichtspalten` tragen. Sie nennt Variablen mit `|` als Trenner. Jede Zeile des Ergebnisses muss diese Variablen gebunden und nicht leer liefern. Sonst lautet das Urteil Abweichung.

## Optionen

| Option | Bedeutung |
|---|---|
| `--out` | Ausgabeordner, Standard `validation_out` |
| `--only` | Komma-Liste von Suite-IDs |
| `--no-external-imports` | lädt die lokalen Kopien externer owl:imports nicht mit. Standard ist mitladen |
| `--no-queries` | nur SHACL und CONSTRUCT-Prüfung |
| `--jobs` | parallele Prozesse |
| `--tree` | Baumwurzel, Standard der Ordner mit den Paketen OCP, OCCP, OULD, AMO und cMod |

## Ausgaben

`report.md`, `results.csv` (je SHACL-Prüfung), `findings.csv` (je Treffer), `queries.csv` (je Abfrage mit Ist, Soll und Urteil), `construct_verification.csv`, `pipeline_order.csv` und `run.json` mit Umgebung und Ergebnis-Digest. Der Digest enthält weder Datum noch Laufzeit und ist bei Wiederholung gleich.
