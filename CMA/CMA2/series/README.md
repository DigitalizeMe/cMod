# CMA2 ABOX-Serie: AMO-integrierte Szenarien

## Überblick

Die CMA2-Serie demonstriert die **integrierte Nutzung von AMO (Area Model Ontology), Building Model (BM), OCP/OCCP-Lifecycles und LinkedData** anhand eines fiktiven Bauprojekts. S01–S03 bilden eine kumulative Kette. Jede Stufe übernimmt den Graphen ihrer Vorgängerin und ergänzt neue Tripel. S04 ist ein **paralleles Office-Building-Szenario** mit eigenen Entitäten und baut nicht auf S03 auf.

Die **Kommentarstruktur** folgt dem Muster der OCP- und CMA1-ABox-Serien. Jede Deltadatei unter `deltas/` beginnt mit einem Block aus Stufenname, **Goal** und **Demonstrates** für den neuen Inhalt. Die Vollstufe S03 führt die übernommenen Tripel zusätzlich unter dem Banner *„… (carried over from previous series element)“*. **S04** ist in sich geschlossen dokumentiert, weil es nicht auf S03 aufbaut.

## Serienelemente

| # | Datei | Fokus | Aufbau |
|---|---|---|---|
| S01 | `deltas/CMA2_S01_AM-Definition_Area-Anchor-Scope.delta.ttl` | Area + Anchors + Geometrie + CRS + Spatial Scope | Basis |
| S02 | `deltas/CMA2_S02_BuildingModel_AM-Link_UpdatableEntities.delta.ttl` | Building Model + UpdatableEntities + UpdateChain + AMO-Link | S01 + neue Triples |
| S03 | `CMA2_S03_BM-Lifecycle_OCP-OCCP-Integration.ttl` | OCP-Lifecycle + OCCP-Planungsphase + **amo:hasAreaLifecycle** | S02 + neue Triples |
| S04 | `CMA2_S04_LinkedData_Files_with_AM-BM_Scope.ttl` | LinkedData-Integration + Dokumente + **amo:hasAreaLifecycle** | Eigenes Office-Building-Szenario |

## Delta-Serie

S01–S03 liegen als Deltas unter `deltas/`. `SERIES.csv` nennt je Stufe Basis, Delta, Remove, Vollkopie-Kennzeichen und den kanonischen SHA-256 aus `pruefung/delta_serien/phase0_basis/BASIS_HASHES.csv`. S03 bleibt als Vollstufe unter dem bisherigen Dateinamen. S04 bleibt eigenständig als Vollkopie unter dem bisherigen Dateinamen, mit leerer Basis, `vollkopie=1` und eigener Deltadatei `deltas/CMA2_S04_LinkedData_Files_with_AM-BM_Scope.delta.ttl`. Keine Stufe entfernt Tripel.

Vom Suite-Root (Ordner mit den Paketen OCP, OCCP, OULD, AMO und cMod) aus:

```text
python _shared/series_compose.py --check cMod/CMA/CMA2/series
python _shared/series_compose.py --materialize ./materialize_cma2_voll cMod/CMA/CMA2/series
```

`--check` prüft Hashes, die Isomorphie der verbliebenen Vollstufen und das Monotonieprotokoll. `--materialize` schreibt Vollstufen nur auf Abruf. Diese Kopien werden nicht eingecheckt. Werkzeug: [`../../../_shared/series_compose.py`](../../../_shared/series_compose.py), Runner: [`../../../_runner/README.md`](../../../_runner/README.md).

## Schlüsselkonzepte

### amo:hasAreaLifecycle

Ab S03 wird `amo:hasAreaLifecycle` genutzt, um die Area mit einem `ocp:Lifecycle` zu verknüpfen. Dies ermöglicht Lifecycle-Management auf Projektgebietsebene, unabhängig von einzelnen Gebäude-Lifecycles.

```turtle
ex:ProjectArea_A a amo:Area ;
    amo:hasAreaLifecycle ex:ProjectArea_A_LC .

ex:ProjectArea_A_LC a ocp:Lifecycle , ocp:Process ;
    ocp:lifecycleOf ex:ProjectArea_A ;
    ocp:containsPhase ex:ProjectArea_A_PhA_Planning .
```

### Anker von Gebäude 2 mit eigener Platzhalter-UE

In S01 bis S04 trägt der Anker von Gebäude 2 (`Anchor_Building2_A`, in S04 `Anchor_Building2_Office`) zu Beispielzwecken eine georeferenzierte Platzhalterdatei mit dem Grundrisspolygon und eine eigene Updatekette. Der Anker ist damit eine eigene UpdatableEntity neben dem Platzhaltermodell des Gebäudes. Das über `amo:hasSpatialScope` verknüpfte IFC-Modell des Gebäudes ist so indirekt georeferenziert.

### Kumulatives Serienprinzip (S01–S03)

Jede Stufe übernimmt den Graphen ihrer Vorgängerin und ergänzt eigene Tripel. Die Deltadateien enthalten nur diese Ergänzungen:
- S01: AMO-Grundstruktur
- S02: S01 + Building Model
- S03: S02 + Lifecycles + Area-Lifecycle

### Paralleles Szenario (S04)

S04 folgt dem gleichen strukturellen Muster, verwendet aber das **Office-Building-Szenario** mit eigenen IRIs und vollständiger OULD-LinkedData-Anbindung (Update / UpdateActivity / `hasChronologyEntry`), nicht kumulativ zu S03.

## Validierung

Alle Serienelemente wurden erfolgreich validiert gegen:
- `AMO_SHACL-Shapes.ttl` (Area, Anchor, Geometry, SpatialScope)
- `AMO_SHACL-Shapes.ttl` (inkl. AnchorPhysicalExclusivity; die Shape zählt nur Ist-Zeiten)
- `OCP_SHACL-Shapes.ttl` (Process, Phase, Instant)
- `OCCP_SHACL-Shapes.ttl` (bauspezifische Regeln, inkl. `ocsh:ActivePhasePrerequisiteShape` und `ocsh:ShapeOfTransitionD`)

`ocsh:ActivePhasePrerequisiteShape` wertet eine reale Phase mit Ist-Grenze nur als Verstoß, wenn der Prozess weder einen Ist-Baubeginn noch eine Ist-Fertigstellung hat. Eine PhaseD_Usage mit Ist-Beginn braucht eine Ist-Fertigstellung. Ein Ist-Ende der Phase C genügt. PhaseX und PhaseH sind ausgenommen. Rein geschätzte Phasen sind Planung. In `ocsh:ShapeOfTransitionD` greift die Prüfung, dass alle PhaseC tatsächlich beendet sind, nur, wenn die CompletionOfConstruction `ocp:hasActualTime` hat.
- `OULD_SHACL-Shapes.ttl` (LinkedData, UpdateChain)

Validierung mit einem SHACL-Validator (z. B. pyshacl, Apache Jena SHACL) unter Einbeziehung der genannten Shape-Dateien. Für OCCP-Phasen muss `occp:phaseRealization` materialisiert sein (OCCP **Minimal:** `10_phase_realization_flags.rq`; **voll:** letzte Stufen der OCCP-Pipeline — siehe [OCCP SPARQL construct README](https://github.com/DigitalizeMe/OCCP/blob/main/SPARQL/construct/README.md) und [`../../../_shared/CMA_CONSTRUCT_reference.md`](../../../_shared/CMA_CONSTRUCT_reference.md)). Für die **gesamte** CMA-Kette nach dem Transfer des Suite-Repos [cMod](https://github.com/DigitalizeMe/cMod) nutzt man `python _runner/validate.py` vom Repository-Wurzelverzeichnis aus (siehe dort `_runner/README.md`).

## Prefixes

```turtle
@prefix amo:  <https://w3id.org/cmod/amo#> .
@prefix ocp:  <https://w3id.org/cmod/ocp#> .
@prefix occp: <https://w3id.org/cmod/occp#> .
@prefix ould: <https://w3id.org/cmod/ould#> .
@prefix geo:  <http://www.opengis.net/ont/geosparql#> .
@prefix prov: <http://www.w3.org/ns/prov#> .
@prefix dct:  <http://purl.org/dc/terms/> .
```
