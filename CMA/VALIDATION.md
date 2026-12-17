# cMod CMA — validation certificate

**Certificate date:** 2026-12-15

## Command

The run below used the publication layout. The working directory was the repository root that contains the publication layout. The entry point was the `validate` script inside the publication runner directory next to `_shared`.

**Observed exit code of the full run:** 0. Ergebnis-Digest `b8be3545257a2ff6e23b6d63e436fb684602d606bb2504e4902f268e72d78e85`.

Run date 2026-12-15T20:50:10+00:00. Duration 2603.9 s. Jobs 3. The full run used no `--only`. The CMA suites in that run are OK (CMA1 16/16, CMA2 4/4). The certificate text from that run referred to the monorepo runner entry point. That run printed this digest.

Nach dem Transfer des Suite-Pakets nach [DigitalizeMe/cMod](https://github.com/DigitalizeMe/cMod) gilt der öffentliche Aufruf vom **cMod-Repository-Wurzelverzeichnis** aus.

```text
python _runner/validate.py
```

## Environment

| Field | Value |
|-------|-------|
| Python | 3.12.3 |
| rdflib | 7.6.0 |
| pyshacl | 0.40.2 |
| owlrl | 7.6.2 |
| Lock file | `_runner/requirements_lock.txt` im Suite-Repo nach Transfer, im Monorepo im gleichen Ordner relativ zur Publikationsstruktur |

The table below lists the CMA checks in the scope `--only CMA1,CMA2`. The full run used no `--only` and additionally covers AMO, OCP, OCCP, OULD and the alignment term check.

## Results (suite scope with `--only CMA1,CMA2`)

| Check | Expected | Observed |
|-------|----------|----------|
| CMA1 SHACL (15 series files and `CMA_Fail_BuildingTimeAfterUpdateTime.ttl`) | OCP+OCCP+OULD only (**AMO SHACL not applied**) | 16/16 OK |
| CMA2 SHACL (4 files) | OCP+OCCP+OULD+AMO | 4/4 OK |
| CONSTRUCT before SHACL | full CMA chain (`full_cma`) | applied for both series |

## CMA1 — AMO SHACL not applied

CMA1 examples have no area model. The CMA1 SHACL profile loads only OCP, OCCP and OULD shapes, not AMO. Spatial constraints are covered in CMA2 and the AMO package. See `README.md`.

## SHACL engine note

**Reference implementation:** pyshacl with `inference=rdfs` and `advanced=True`. GraphDB SHACL may diverge on `sh:sparql` constraints.

## Runner disclaimer

The PUBLICATION runner is provided **as is**; run at your own risk.
