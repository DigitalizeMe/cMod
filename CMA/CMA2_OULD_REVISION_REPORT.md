# Bericht: CMA2-ABOX Überarbeitung (OULD / Office-Szenario)

**Datum:** 2026-04-01  
**Umfang:** Nur CMA2 (CMA1 unverändert).  
**Validierung:** Suite `CMA2` des PUBLICATION-Runners (`python _runner/validate.py --only CMA2`).

## Ergebnis

| Phase        | Ergebnis   |
|-------------|------------|
| Turtle-Syntax | 4/4 bestanden |
| SHACL (OCP, OCCP, OULD, AMO) | 4/4 bestanden |

Alle vier Dateien der CMA2-Serie validieren mit `conforms=True` gegen die im Skript geladenen PUBLICATION-Shapes.

## Durchgeführte Änderungen

### CMA2_S01 ([CMA2_S01_AM-Definition_Area-Anchor-Scope.delta.ttl](CMA2/series/deltas/CMA2_S01_AM-Definition_Area-Anchor-Scope.delta.ttl))

- Prefixes `time:`, `ocp:` ergänzt.
- **Building-2-Platzhalter:** `Building2_Placeholder_UE`, `Building2_Placeholder_UC`, `Building2_Placeholder_UE_v1` (`ould:Update`, `time:Instant`), `Building2_Placeholder_UA_Init` mit `hasAffectedLinkedData`, `hasNewOfflineData`, `hasNewHash`.
- `LD_Building2_IFC_placeholder`: `prov:generatedAtTime` 2025-01-12T10:00:00Z, `hasChronologyEntry` → `Building2_Placeholder_UE_v1` (Update-Zeit 2025-01-12T11:00:00Z, nach AMO-IFC 2025-01-10, vor Building 1 in S02).

### CMA2_S02 ([CMA2_S02_BuildingModel_AM-Link_UpdatableEntities.delta.ttl](CMA2/series/deltas/CMA2_S02_BuildingModel_AM-Link_UpdatableEntities.delta.ttl))

- Gleicher Building-2-Block wie in S01 (kumulativ).
- **Building 1:** `hasLinkedData` → `LD_Building1_IFC_v1`; `Building1_UE_v1` als `time:Instant`; `Building1_UA_Init` mit `hasAffectedLinkedData`, `hasNewOfflineData`; LD mit `hasChronologyEntry` und `prov:generatedAtTime` ≤ Update.

### CMA2_S03 ([CMA2_S03_BM-Lifecycle_OCP-OCCP-Integration.ttl](CMA2/series/CMA2_S03_BM-Lifecycle_OCP-OCCP-Integration.ttl))

- Kumulativer Inhalt wie S02 für Building 2 und Building 1 angeglichen (dieselben OULD-Erweiterungen).

### CMA2_S04 ([CMA2_S04_LinkedData_Files_with_AM-BM_Scope.ttl](CMA2/series/CMA2_S04_LinkedData_Files_with_AM-BM_Scope.ttl))

- **Neufassung:** EcoSmart-Namen durch **Office** bzw. „Office Building“ ersetzt; eigene IRIs (`ProjectArea_Office`, `Anchor_*_Office`, `Office_*`), parallele `prov:Collection` `AMO_cMod_Office`.
- **AMO-Site-IFC:** `Office_AMO_SiteModel_UE` + Update-Kette zum Zeitpunkt des Site-Modells (2025-01-10), `LD_Office_AMO_SiteModel_v1`, `AMO_Office_IFC_SiteModel_v1` mit `hasLinkedData`.
- **Building 2:** `Office_Building2_Placeholder_*`, `LD_Office_Building2_IFC_placeholder`, Zeit 2025-01-12 (wie S01–S03).
- **Building 1:** `Office_Building1_*`, `LD_Office_Building1_IFC_v1`, 2025-01-15.
- **Lifecycles:** `Office_ProjectArea_LC`, `Office_Building1_Lifecycle`, OCCP-Instants, `Office_PlanningStart_Inst ould:isChronologyEntryOf Office_Building1_UE`.
- **Geotechnischer Bericht / Baugenehmigung:** je `LinkedData` + `UpdatableEntity`, eigene `UpdateChain`, einführendes Update + Activity mit Deltas (2025-01-20 bzw. 2025-03-15).

### README ([CMA2/series/README.md](CMA2/series/README.md))

- EcoSmart-Formulierungen durch Office-Building-Szenario ersetzt; S04-Beschreibung um OULD-LinkedData-Kern ergänzt.

## Hinweise für das weitere Vorgehen (CMA1)

- CMA1 wurde **nicht** geändert; nächster Schritt laut Abstimmung: kumulative OULD-Anpassung (LinkedData → `ould:Update`, Window-Muster IFC, Dokumente, Entfernen von `hasOfflineData` auf reinen IFC-UEs wo nötig).
- Die Suite `CMA2` materialisiert vor SHACL die volle CMA-CONSTRUCT-Kette. Damit greifen auch die OCCP-Zusatzconstraints.

## Offene Punkte / Rückfragen

- Keine technischen Blocker für CMA2. Wenn ihr S03 und S04 **gemeinsam** in einem Graph ladet, überschneiden sich die Präfixe nicht, aber **unterschiedliche IRIs** für Areas (A vs. Office) bleiben bewusst getrennt.
