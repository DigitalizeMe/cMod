# OCCP CONSTRUCT queries

SPARQL `CONSTRUCT` queries to enrich OCCP ABoxes. Executable order matches the multi-stage OCCP pipeline (loads these files by stem without `.rq`).

**Minimal vs. full:** For OCCP SHACL on a small, correctly typed ABox, often **only** `10_phase_realization_flags.rq` is enough (proof: `ABOX/CONSTRUCT_verification/`). For typical whole-graph enrichment, run the **entire** pipeline below; **`10` is always the last step** before SHACL.

This publication package ships **10 unique** `.rq` files: `01`–`10`.

## Dependencies

- **OCP** — sibling package (`owl:imports <https://w3id.org/cmod/ocp>`; folder `ocp/` in the suite repo)
- **OCCP TBox** — `TBOX/OCCP_TBOX.ttl`
- **OULD** — for queries using `ould:hasParent`, `ould:hasChild`, `ould:hasChronologyEntry` (sibling package)
- **OWL-Time** — imported via OCP

## Pipeline (`OCCP_POST_GRAPH_RQ_STEMS`)

| Order | File | Role |
|-------|------|------|
| 1–7 | `01_phase_a1` … `07_cycle_a` | Phase/cycle bounds from ABox (raw graph only) |
| 8 | `08_parent_phases` | Gap filler: a parent phase without own actual boundary gets the earliest actual beginning / latest actual end of the child phases of the same type (parent and child via `ould:hasParent`/`ould:hasChild`, phases via the component lifecycles); own parent boundaries take precedence |
| 9 | `08_parent_phases` | second pass: hierarchies with up to three levels |
| 10 | `09_parent_phases_estimated` | Gap filler for estimated boundaries, same form as `08_parent_phases`: a parent phase without own estimated or actual boundary gets the earliest estimated beginning / latest estimated end of the child phases of the same type |
| **last** | `10_phase_realization_flags` | `occp:phaseRealization` on phase instances (**before SHACL**) |

`01`, `02`, `05`, `06`, `07` and `09` close a real gap. `02`, `07` and `09` stay invisible in the demonstrators, because the same edge is already asserted by hand. `01`, `05` and `06` are visible in Demonstrator 2. The raw graph leaves one phase beginning out. The matching start instant still carries `ocp:startsPhase` and `ocp:hasActualTime`. The template restores `ocp:hasActualBeginning`.

Full stem list in execution order (including the second `08` pass):

`01_phase_a1`, `02_phase_a2`, `03_phase_b`, `04_phase_c`, `05_phase_d`, `06_phase_m`, `07_cycle_a`, `08_parent_phases`, `08_parent_phases`, `09_parent_phases_estimated`, `10_phase_realization_flags`

For suite-wide CMA context see `_runner/validate.py` and [`../../../../CMA_CONSTRUCT_reference.md`](../../../../CMA_CONSTRUCT_reference.md) §4.

An aggregation CONSTRUCT can return an empty graph when the input data does not match the pattern.

## Verification

- `_runner/validate.py`, suite `OCCP_construct` (isolated run for `10_phase_realization_flags` + expected graph)
- Full pipeline stems must match the list above (used by the minimal step `occp_min` and the CMA pipeline `full_cma` of `_runner/validate.py`).
