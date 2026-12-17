# CMA1-Serie als Deltas

Die Kette S01–S15 liegt als Deltas. `SERIES.csv` nennt je Stufe die Basis, die Deltadatei, eine optionale Remove-Datei, ob eine Vollkopie bleibt, und den kanonischen SHA-256 aus `pruefung/delta_serien/phase0_basis/BASIS_HASHES.csv`.

## Aufbau

- `deltas/<Stufe>.delta.ttl` enthält die neuen Tripel der Stufe samt Goal-Kommentarblock der bisherigen Stufendatei.
- `deltas/<Stufe>.remove.ttl` gibt es nur, wo Tripel gegenüber der Basis entfallen (S07, S10, S14).
- `CMA_S15_Lifecycle-Summary_Complete-Documentation.ttl` bleibt als Vollstufe.
- `CMA_Fail_BuildingTimeAfterUpdateTime.ttl` bleibt als Vollkopie in diesem Ordner. Der Failcase gehört nicht zur Kette und steht nicht in `SERIES.csv`.
- `expected_validation.csv` ist unverändert.

Zusammensetzung je Stufe: Graph der Basis plus Delta minus Remove. S07 entfernt 2 Tripel, S10 entfernt 1 Tripel, S14 entfernt 1 Tripel.

## Aufruf

Vom Suite-Root (Ordner mit den Paketen OCP, OCCP, OULD, AMO und cMod) aus.

```text
python _shared/series_compose.py --check cMod/CMA/CMA1/series
python _shared/series_compose.py --materialize ./materialize_cma1_voll cMod/CMA/CMA1/series
```

`--check` prüft Hashes, die Isomorphie der verbliebenen Vollstufe und das Monotonieprotokoll. `--materialize` schreibt Vollstufen nur auf Abruf. Diese Kopien werden nicht eingecheckt.

Der Runner liest die Serie, sobald die Suite `CMA1` den Schlüssel `series` trägt. Siehe [`../../../_shared/series_compose.py`](../../../_shared/series_compose.py) und [`../../../_runner/README.md`](../../../_runner/README.md). Die Paketübersicht steht in [`../../README.md`](../../README.md).
