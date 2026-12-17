# Changelog

All notable changes to the cMod suite publication package are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

- DCAT catalog uses w3id module IRIs for `dcat:downloadURL`, updates agent mailbox and ORCID homepage, and sets AMO TBox metadata to `owl:versionInfo` 1.0 and `dct:modified` 2026-10-27.
- Suite and CMA documentation use GitHub URLs for the four module repositories and w3id IRIs instead of monorepo-relative paths. Runner and shared scripts are described as `_runner/` and `_shared/` after copy to `DigitalizeMe/cMod`.
- A transfer manifest stays in the source monorepo only and is not part of the copied package. It lists copy mapping, exclusions, stub note, and path assumptions for `publication_paths.py`.

## [1.0] — PUBLICATION snapshot

Publication-ready suite package for **cMod – Chronological Model Ontology Suite** (`https://w3id.org/cmod/`), bundling DCAT catalog, CITATION.cff, integrated CMA example ABoxes, landing stub material, and validation runners.

- **License** CC-BY-4.0 (suite `LICENSE`)
- **Catalog** `catalog.ttl`
- **Examples** `CMA/` (CMA1 and CMA2 series, including the intentional failcase `CMA_Fail_BuildingTimeAfterUpdateTime.ttl`)
- **Landing stub** `iri_stub/` (mapped to repo root `index.html` on transfer)
- **w3id registration reference** `w3id_registration/` (302 stub until 303 cutover)
- **Validation** `_runner/` with `requirements_lock.txt`, `_shared/` for CMA materialization

This snapshot prepares the layout for transfer to `DigitalizeMe/cMod`. It does not by itself denote a published GitHub Release or Zenodo deposit.
