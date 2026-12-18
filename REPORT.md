# Lesson 03 — Assignment 02: Interoperability Inspection Report

**Student:** Pithambhar Reddy Addula
**Course:** US Healthcare Interoperability Engineering (55 sessions)
**Date:** 2026-12-18

> All patients are fictional, generated locally with Synthea. No real
> patient data and no credentials are included.

## Method

Three synthetic patients were generated with Synthea, with both the FHIR
and C-CDA exporters enabled (Lesson 03 deck, slide 4):

```bash
git clone https://github.com/synthetichealth/synthea.git
cd synthea
./run_synthea -p 3 \
  --exporter.fhir.export=true \
  --exporter.ccda.export=true
```

(Executed with the official prebuilt `synthea-with-dependencies.jar` on
Temurin JDK 17, since this machine had no JDK and its proxy blocked the
Gradle wrapper — same generator and exporters. Seed 1797610869448,
Massachusetts.) Each patient produced one FHIR transaction Bundle
(`output/fhir/*.json`) and one C-CDA document (`output/ccda/*.xml`) with
the same UUID in both filenames. Files were inspected with Python.

| Patient (fictional) | Age | FHIR Bundle entries |
|---------------------|-----|---------------------|
| Yolanda648 Guillen740 | 6 | 407 |
| Glennie916 Wilkinson796 | 20 | 632 |
| Valorie864 Florence828 Mayert710 | 47 | 1,238 |

Record size grows with age: the 47-year-old has about 3× the resources of
the 6-year-old. Traces below use Valorie864 (Patient id
`6e9b2bd4-3680-4e4b-09e2-f0628e8a679d`).

## 1. Resources and clinical data types

19 resource types, 2,277 resources in total across the 3 patients:

| FHIR resource | Clinical / administrative data type | Total |
|---------------|-------------------------------------|-------|
| Observation | Vitals, labs, exam, survey, social history | 677 |
| Procedure | Procedures performed | 384 |
| DiagnosticReport | Lab panels and clinical notes | 210 |
| Claim | Billing claim submitted to payer | 193 |
| ExplanationOfBenefit | Adjudicated claim detail | 193 |
| Encounter | Visits / interactions | 146 |
| DocumentReference | Pointers to clinical documents | 146 |
| Condition | Diagnoses / problems | 78 |
| Immunization | Vaccines administered | 62 |
| SupplyDelivery | Supplies delivered (e.g. test strips) | 48 |
| MedicationRequest | Prescriptions ordered | 47 |
| Medication | Medication concepts (RxNorm) | 23 |
| MedicationAdministration | Doses actually given | 23 |
| ImagingStudy | Imaging series (e.g. CT) | 19 |
| Device | Devices assigned to patient | 12 |
| CarePlan | Care plans with goals/activities | 5 |
| CareTeam | Care team participants | 5 |
| Patient | Demographics and identifiers | 3 |
| Provenance | Who/what created the record | 3 |

Notes: clinical, financial (Claim = ExplanationOfBenefit, one EOB per
claim), and document resources sit side by side. One medication concept
needs three resources — Medication (drug), MedicationRequest (order),
MedicationAdministration (dose given). Inside Observation, five clinical
data types are distinguished by `category` + `code`: vital-signs (302),
laboratory (249), survey (47), exam (44), social-history (35).

## 2. Three traced cross-resource references

Synthea Bundles reference entries by `urn:uuid:` fullUrls; the server
resolves them during import (a `urn:uuid` is not automatically invalid).

1. **Encounter → Patient.** Encounter
   `6e9b2bd4-3680-4e4b-2b04-a5940c6b575f` (1990-04-06, ambulatory) has
   `subject.reference = urn:uuid:6e9b2bd4-3680-4e4b-09e2-f0628e8a679d`,
   which equals the Patient entry's `fullUrl`. Resolves, correct type,
   same patient. ✔
2. **Condition → Patient + Encounter.** Condition
   `6e9b2bd4-3680-4e4b-d249-cec827c61cf4`, SNOMED CT 37320007 "Loss of
   teeth", points to the same Patient and to the Encounter from trace 1 —
   the graph holds together: Patient → Encounter → Condition. ✔
3. **DiagnosticReport → Observation → Patient + Encounter.**
   DiagnosticReport `6e9b2bd4-3680-4e4b-237f-bfaca41f3574` (Basic
   metabolic panel) has 8 `result` references. The first lands on glucose
   Observation `…f054-2f2a698f1ba9`: LOINC 2339-0, value 108.37 mg/dL
   (UCUM unit present), with `subject` and `encounter` matching the
   report's. Same patient, same visit. ✔

Audit note: Valorie864's Bundle holds 6,285 references. 4,518 resolve to
entry `fullUrl`s; the rest are conditional references
(`Practitioner?identifier=…`, resolving against the shared
practitioner/hospital files) or contained references (`#coverage`).
"Does not resolve inside this file" does not mean "invalid."

## 3. Three clinical concepts: FHIR JSON vs C-CDA XML

Same patient, same simulated history, two serializations — Synthea
generates the history first and exports both views; neither file is
converted from the other.

**Patient identity — `Patient` vs `recordTarget`.** The same UUID
identifies the patient in both files. FHIR separates the server-local
`id` from business `identifier`s, each with a `system` URI; C-CDA uses an
OID `root` + `extension` pair in the header's `recordTarget` — the same
idea (assigning authority + value) in HL7 v3 form. The C-CDA header also
carries document context (document type LOINC 34133-9, `templateId`,
author, custodian) that FHIR spreads across Provenance and
DocumentReference.

**Diagnosis — `Condition` vs Problems section.** Both carry SNOMED CT
37320007 "Loss of teeth", start date 1990-04-06. In FHIR the diagnosis
*is* the resource (`Condition.code`). In C-CDA it is an `observation`
entry whose `code` says "this is a Condition" (SNOMED CT 64572001) and
whose `value` carries the diagnosis, plus a human-readable narrative
table. Counts match exactly: 43 Conditions = 43 Problems entries (same
for Medications 30, Encounters 83, Immunizations 12, Procedures 195).

**Lab result — `Observation` vs Diagnostic Results entry.** Identical
LOINC code, value, and unit in both: glucose 2339-0, 108.37 mg/dL.
Terminology is the shared language; syntax is not. FHIR models the panel
explicitly (one DiagnosticReport, 8 result references); C-CDA flattens
results into section entries with grouping implied by proximity. Vital
signs differ more: the FHIR blood-pressure panel (LOINC 85354-9, US Core
profile, 128/71 mm[Hg]) has no single equivalent C-CDA entry — same
history, different inclusion and grouping, exactly the deck's "no
lossless 1:1 conversion" warning.

## 4. Plausible support defect and triage

**Defect:** An import job rejects Synthea-style transaction Bundles with
"Observation subject reference could not be resolved", even though the
Patient entry is in the same Bundle. Encounters from the same Bundle
import fine.

**Hypotheses:** (A) the Patient entry failed earlier (e.g. profile
validation), cascading downstream; (B) the importer strips or reorders
`urn:uuid:` fullUrls so references no longer match entries; (C) a mapping
step rewrites references for some resource types but not others —
consistent with Encounters succeeding; (D) conditional references
(`Practitioner?identifier=…`) are flagged broken because the shared
practitioner/hospital files were never loaded.

**Triage steps:**

1. Collect evidence without PHI: environment/version, endpoint, method,
   status, correlation ID, timestamp, redacted `OperationOutcome`
   (severity, code, diagnostics, expression), expected vs actual.
2. Inspect the Bundle: `type` is `transaction`, Patient entry exists,
   its `fullUrl` matches the Observation's `subject.reference` exactly.
3. Test transaction semantics with a minimal Patient + Encounter +
   Observation Bundle on a test endpoint.
4. Isolate by resource type (Encounter alone, then Observation alone) to
   confirm type-specific rewriting.
5. Audit reference styles separately; confirm shared
   Practitioner/Organization/Location files were loaded first.
6. Validate in layers: JSON syntax → base FHIR R4 → US Core profile.
   Check the Patient entry's outcome, not only the Observation's.
7. Verify the fix: re-import, then `GET /Observation?patient=<id>` and
   confirm the searchset links to the correct Patient and Encounter.
8. Document root cause and add a regression test with a synthetic
   fixture — never real patient payloads in tickets or logs.

## Conclusion

Three Synthea patients produced 2,277 FHIR resources across 19 types,
plus matching C-CDA documents. The same history is recognizable in both
formats — identical patient UUID, SNOMED CT and LOINC codes, values, and
units — but the shapes differ: FHIR is a graph of referenced resources,
C-CDA is one document whose header gives context and whose sections pair
narrative with coded entries. Knowing which shape you are looking at, how
its references resolve, and which validation layer failed is the core
troubleshooting skill of this lesson.

## References

- HL7 FHIR R4 Bundle: https://hl7.org/fhir/R4/bundle.html
- HL7 FHIR R4 REST: https://hl7.org/fhir/R4/http.html
- HL7 FHIR R4 Observation: https://hl7.org/fhir/R4/observation.html
- Synthea: https://github.com/synthetichealth/synthea
- HAPI FHIR parsing: https://hapifhir.io/hapi-fhir/docs/model/parsers.html
