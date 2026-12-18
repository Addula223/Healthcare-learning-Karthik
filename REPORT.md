# Lesson 03 — Assignment 02: Interoperability Inspection Report

**Student:** Pithambhar Reddy Addula · **Course:** US Healthcare
Interoperability Engineering · **Date:** 2026-12-18

> All patients are fictional, generated locally with Synthea. No real
> patient data, no credentials.

## Method

Generated 3 synthetic patients with both exporters on (deck slide 4):

```bash
./run_synthea -p 3 --exporter.fhir.export=true --exporter.ccda.export=true
```

Each patient produced one FHIR transaction Bundle (`output/fhir/`) and
one C-CDA document (`output/ccda/`): Yolanda648 Guillen740, age 6, 407
entries; Glennie916 Wilkinson796, age 20, 632 entries; Valorie864
Florence828 Mayert710, age 47, 1,238 entries. Record size grows with age.
Traces below use Valorie864 (Patient id
`6e9b2bd4-3680-4e4b-09e2-f0628e8a679d`).

## 1. Resources and clinical data types

19 resource types, 2,277 resources across the 3 patients:

| Resource | Data type | Total | Resource | Data type | Total |
|----------|-----------|-------|----------|-----------|-------|
| Observation | Vitals, labs, exam, survey | 677 | MedicationRequest | Prescriptions | 47 |
| Procedure | Procedures performed | 384 | Medication | Drug concepts | 23 |
| DiagnosticReport | Lab panels, notes | 210 | MedicationAdministration | Doses given | 23 |
| Claim | Billing claims | 193 | ImagingStudy | Imaging series | 19 |
| ExplanationOfBenefit | Adjudicated claims | 193 | Device | Assigned devices | 12 |
| Encounter | Visits | 146 | CarePlan | Care plans | 5 |
| DocumentReference | Document pointers | 146 | CareTeam | Care team | 5 |
| Condition | Diagnoses | 78 | Patient | Demographics | 3 |
| Immunization | Vaccines | 62 | Provenance | Record origin | 3 |
| SupplyDelivery | Supplies delivered | 48 | | | |

Clinical, financial (one ExplanationOfBenefit per Claim), and document
resources sit side by side. Inside Observation, `category` + `code`
separate vital-signs (302), laboratory (249), survey (47), exam (44),
and social-history (35).

## 2. Three traced cross-resource references

Bundles reference entries by `urn:uuid:` fullUrls, resolved at import.

1. **Encounter → Patient:** Encounter `…2b04-a5940c6b575f`
   `subject.reference` = the Patient entry's `fullUrl`. Resolves,
   correct type, same patient. ✔
2. **Condition → Patient + Encounter:** Condition SNOMED CT 37320007
   "Loss of teeth" points to the same Patient and to that Encounter —
   Patient → Encounter → Condition. ✔
3. **DiagnosticReport → Observation:** Basic metabolic panel report has
   8 `result` references; the first is glucose Observation LOINC 2339-0,
   108.37 mg/dL, whose `subject`/`encounter` match the report's. ✔

Of 6,285 references in this Bundle, 4,518 resolve to entry fullUrls; the
rest are conditional (`Practitioner?identifier=…`, resolving against
shared practitioner/hospital files) or contained (`#coverage`) —
unresolved-in-this-file does not mean invalid.

## 3. Three concepts: FHIR JSON vs C-CDA XML

**Patient identity.** Same UUID in both files. FHIR: server-local `id`
plus business `identifier`s with `system` URIs. C-CDA: OID `root` +
`extension` in the header's `recordTarget`, plus document context
(type, templateId, author, custodian) that FHIR spreads elsewhere.

**Diagnosis.** SNOMED CT 37320007 in both, same start date. FHIR:
`Condition.code` is the diagnosis. C-CDA: a Problems-section `observation`
entry whose `code` says "Condition" and whose `value` carries the
diagnosis, plus a readable narrative table. Counts match: 43 = 43
(likewise Medications 30, Encounters 83, Procedures 195).

**Lab result.** Identical LOINC, value, unit: glucose 2339-0,
108.37 mg/dL. FHIR groups the panel explicitly (DiagnosticReport + 8
result references); C-CDA flattens results into section entries. The
FHIR blood-pressure panel (LOINC 85354-9, 128/71 mm[Hg]) has no single
C-CDA equivalent — same history, different grouping, no lossless 1:1
conversion.

## 4. Support defect and triage

**Defect:** Import rejects Bundles with "Observation subject reference
could not be resolved", though the Patient entry is present; Encounters
import fine. **Hypotheses:** (A) Patient entry failed validation first,
cascading; (B) importer strips/reorders `urn:uuid:` fullUrls; (C)
references rewritten for some resource types only; (D) conditional
references flagged because shared practitioner/hospital files were never
loaded.

**Triage:** 1) Collect evidence without PHI (version, endpoint, status,
correlation ID, redacted OperationOutcome). 2) Check Bundle type, Patient
entry, exact fullUrl match. 3) Test a minimal Patient + Encounter +
Observation Bundle. 4) Import Encounter alone, then Observation alone.
5) Audit reference styles; load shared files first. 6) Validate in
layers: syntax → FHIR R4 → US Core; check the Patient's outcome too.
7) Re-import and verify with `GET /Observation?patient=<id>`.
8) Document root cause; add a synthetic regression test.

## Conclusion

Same simulated history, two shapes: FHIR is a graph of referenced
resources; C-CDA is one document with header context and narrative +
coded entries. Codes, values, and identity match across formats;
structure and grouping do not. Knowing the shape, how references
resolve, and which validation layer failed is the core support skill.

**References:** hl7.org/fhir/R4/bundle.html · hl7.org/fhir/R4/http.html ·
hl7.org/fhir/R4/observation.html · github.com/synthetichealth/synthea
