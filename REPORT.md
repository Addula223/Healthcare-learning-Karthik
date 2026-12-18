# Lesson 03 — Assignment 02: Interoperability Inspection Report

**Student:** Pithambhar Reddy Addula
**Course:** US Healthcare Interoperability Engineering (55 sessions)
**Lesson:** 03 — From Synthea Files to Real Interoperability (Hands-On)
**Date:** 2026-12-18

> All patients in this report are fictional, generated locally with Synthea.
> No real patient data and no credentials are included.

---

## 1. Objective

Generate 2–3 synthetic patients with Synthea, inspect the same simulated
histories in two representations — FHIR R4 JSON Bundles and C-CDA XML
documents — and demonstrate, with evidence from the actual files:

1. A table of FHIR resources and clinical data types found in the output.
2. At least three traced cross-resource references.
3. A comparison of three clinical concepts between FHIR JSON and C-CDA XML.
4. One plausible support defect with triage steps.

## 2. Method

Following the Lesson 03 deck (slide 4), the Synthea repository was cloned
and three patients were generated with both the FHIR and C-CDA exporters
enabled:

```bash
git clone https://github.com/synthetichealth/synthea.git
cd synthea
./run_synthea -p 3 \
  --exporter.fhir.export=true \
  --exporter.ccda.export=true
```

Environment note: this machine had no JDK and its network proxy blocked the
Gradle wrapper download, so the run was executed with the official
prebuilt `synthea-with-dependencies.jar` from the Synthea GitHub releases
(same generator and exporters) on Temurin JDK 17:

```bash
java -Xmx1024m -jar synthea-with-dependencies.jar -p 3 \
  --exporter.fhir.export=true --exporter.ccda.export=true
```

Run summary printed by Synthea: `Population: 3`, `Seed: 1797610869448`,
`Location: Massachusetts`, `Records: total=3, alive=3, dead=0`.
The generated files were then parsed with Python (`json` and
`xml.etree.ElementTree`) to count resources, resolve references, and extract
C-CDA sections and entries. Every filename, resource ID, code, and value
quoted below comes from those generated files.

## 3. Synthetic patients generated

| # | Patient (fictional) | Sex / DOB | FHIR file (output/fhir) | Bundle entries | C-CDA file (output/ccda) |
|---|---------------------|-----------|--------------------------|----------------|--------------------------|
| 1 | Yolanda648 Guillen740 | F / 2020-01-11 | `Yolanda648_Guillen740_cb422868-394d-9da3-9166-41616bfc3972.json` (1.17 MB) | 407 | `Yolanda648_Guillen740_cb422868-394d-9da3-9166-41616bfc3972.xml` |
| 2 | Glennie916 Tasha327 Wilkinson796 | F / 2006-10-02 | `Glennie916_Wilkinson796_a1cf05f5-3caa-1341-7e3a-83c167bbc24b.json` (2.42 MB) | 632 | `Glennie916_Wilkinson796_a1cf05f5-3caa-1341-7e3a-83c167bbc24b.xml` |
| 3 | Valorie864 Florence828 Mayert710 | F / 1979-03-09 | `Valorie864_Florence828_Mayert710_6e9b2bd4-3680-4e4b-09e2-f0628e8a679d.json` (4.29 MB) | 1,238 | `Valorie864_Florence828_Mayert710_6e9b2bd4-3680-4e4b-09e2-f0628e8a679d.xml` (0.72 MB) |

Observations from the file layout itself (deck slide 5):

- Each patient produces **one FHIR JSON Bundle and one C-CDA XML document**
  with the same UUID in both filenames.
- The `output/fhir` folder also contains two shared files,
  `hospitalInformation1797610869448.json` and
  `practitionerInformation1797610869448.json` — the Organizations,
  Locations, and Practitioners that patient Bundles point to (this matters
  for reference resolution in §5).
- Every patient Bundle has `"resourceType": "Bundle", "type": "transaction"`
  — a package of create interactions for a server, not a document Bundle and
  not a searchset (deck slides 6–7).

The detailed traces below use patient 3 (Valorie864 Florence828 Mayert710,
Patient id `6e9b2bd4-3680-4e4b-09e2-f0628e8a679d`), the richest record.

## 4. Resources and clinical data types

### 4.1 Resource counts

19 distinct FHIR resource types were found across the three patients
(2,277 resources in total):

| FHIR resource | Clinical / administrative data type | Yolanda648 (6 y/o) | Glennie916 (20 y/o) | Valorie864 (47 y/o) | Total |
|---------------|-------------------------------------|--------------------|---------------------|---------------------|-------|
| Observation | Vitals, labs, exam, survey, social history | 179 | 134 | 364 | 677 |
| Procedure | Procedures performed | 25 | 164 | 195 | 384 |
| DiagnosticReport | Lab panels and clinical notes | 25 | 60 | 125 | 210 |
| Claim | Billing claim submitted to payer | 31 | 49 | 113 | 193 |
| ExplanationOfBenefit | Adjudicated claim detail | 31 | 49 | 113 | 193 |
| Encounter | Visits / interactions | 23 | 40 | 83 | 146 |
| DocumentReference | Pointers to clinical documents | 23 | 40 | 83 | 146 |
| Condition | Diagnoses / problems | 12 | 23 | 43 | 78 |
| Immunization | Vaccines administered | 33 | 17 | 12 | 62 |
| SupplyDelivery | Supplies delivered (e.g. test strips) | 6 | 21 | 21 | 48 |
| MedicationRequest | Prescriptions ordered | 8 | 9 | 30 | 47 |
| Medication | Medication concepts (RxNorm) | 2 | 6 | 15 | 23 |
| MedicationAdministration | Doses actually given | 2 | 6 | 15 | 23 |
| ImagingStudy | Imaging series (e.g. CT) | 2 | 2 | 15 | 19 |
| Device | Devices assigned to patient | 1 | 4 | 7 | 12 |
| CarePlan | Care plans with goals/activities | 1 | 3 | 1 | 5 |
| CareTeam | Care team participants | 1 | 3 | 1 | 5 |
| Patient | Demographics and identifiers | 1 | 1 | 1 | 3 |
| Provenance | Who/what created the record | 1 | 1 | 1 | 3 |
| **Total entries** | | **407** | **632** | **1,238** | **2,277** |

What the table shows:

- Record size grows with age and history length: the 47-year-old has roughly
  3× the resources of the 6-year-old.
- The clinical core (Observation, Procedure, Condition, Encounter,
  MedicationRequest, Immunization) sits alongside financial resources
  (Claim, ExplanationOfBenefit — exactly equal counts, one EOB per claim)
  and document resources (DocumentReference, one per Encounter here).
- Medication appears in three distinct resources — Medication (the drug
  concept), MedicationRequest (the order), MedicationAdministration (the
  dose given) — the deck's slide-15 warning that one clinical concept can
  need several FHIR resources.

### 4.2 Observation categories (clinical data types inside Observation)

| Observation category | Count (3 patients) | Example |
|----------------------|--------------------|---------|
| vital-signs | 302 | Blood pressure panel, LOINC 85354-9 |
| laboratory | 249 | Glucose, LOINC 2339-0 |
| survey | 47 | Questionnaire-style assessments |
| exam | 44 | Visual acuity, SNOMED CT 413077008 |
| social-history | 35 | Smoking / social findings |

One resource type, five clinical data types — distinguished by
`Observation.category` plus the coded `Observation.code`, not by separate
resource types.

## 5. Cross-resource reference traces

Synthea transaction Bundles reference entries by `urn:uuid:` fullUrls
(deck slide 10: a `urn:uuid` reference is not automatically invalid — the
server resolves it through the entry `fullUrl` during import). Three traces
from Valorie864's Bundle, each checked against the deck's three questions
(does it resolve? correct resource type? same patient context?):

### Trace 1 — Encounter.subject → Patient

```json
{
  "resourceType": "Encounter",
  "id": "6e9b2bd4-3680-4e4b-2b04-a5940c6b575f",
  "status": "finished",
  "class": { "system": "http://terminology.hl7.org/CodeSystem/v3-ActCode", "code": "AMB" },
  "type": [{ "coding": [{ "system": "http://snomed.info/sct", "code": "185347001",
                          "display": "Encounter for problem (procedure)" }] }],
  "subject": { "reference": "urn:uuid:6e9b2bd4-3680-4e4b-09e2-f0628e8a679d",
               "display": "Mrs. Valorie864 Florence828 Mayert710" },
  "period": { "start": "1990-04-06T09:34:40+00:00", "end": "1990-04-06T10:35:42+00:00" }
}
```

The `subject.reference` equals the Patient entry's `fullUrl`
(`urn:uuid:6e9b2bd4-3680-4e4b-09e2-f0628e8a679d`), so it resolves inside the
Bundle; the target is a Patient; the display name matches. ✔

### Trace 2 — Condition.subject / Condition.encounter → Patient + Encounter

```json
{
  "resourceType": "Condition",
  "id": "6e9b2bd4-3680-4e4b-d249-cec827c61cf4",
  "code": { "coding": [{ "system": "http://snomed.info/sct", "code": "37320007",
                         "display": "Loss of teeth (disorder)" }] },
  "subject":   { "reference": "urn:uuid:6e9b2bd4-3680-4e4b-09e2-f0628e8a679d" },
  "encounter": { "reference": "urn:uuid:6e9b2bd4-3680-4e4b-2b04-a5940c6b575f" }
}
```

The diagnosis points at the same Patient as Trace 1 and at the very
Encounter from Trace 1 (`...2b04-a5940c6b575f`, 1990-04-06) — the graph
holds together: Patient → Encounter → Condition. ✔

### Trace 3 — DiagnosticReport.result → Observation → Patient + Encounter

```json
{
  "resourceType": "DiagnosticReport",
  "id": "6e9b2bd4-3680-4e4b-237f-bfaca41f3574",
  "code": { "coding": [{ "display": "Basic metabolic panel - Blood" }] },
  "subject":   { "reference": "urn:uuid:6e9b2bd4-3680-4e4b-09e2-f0628e8a679d" },
  "encounter": { "reference": "urn:uuid:6e9b2bd4-3680-4e4b-40bb-054e4b8563c8" },
  "result": [
    { "reference": "urn:uuid:6e9b2bd4-3680-4e4b-f054-2f2a698f1ba9" },
    "… 7 more result references …"
  ]
}
```

Following the first `result` reference lands on the glucose Observation:

```json
{
  "resourceType": "Observation",
  "id": "6e9b2bd4-3680-4e4b-f054-2f2a698f1ba9",
  "code": { "coding": [{ "system": "http://loinc.org", "code": "2339-0",
                         "display": "Glucose [Mass/volume] in Blood" }] },
  "valueQuantity": { "value": 108.37, "unit": "mg/dL",
                     "system": "http://unitsofmeasure.org", "code": "mg/dL" },
  "effectiveDateTime": "2019-03-15T09:34:40+00:00",
  "subject":   { "reference": "urn:uuid:6e9b2bd4-3680-4e4b-09e2-f0628e8a679d" },
  "encounter": { "reference": "urn:uuid:6e9b2bd4-3680-4e4b-40bb-054e4b8563c8" }
}
```

Code + value + UCUM unit are all present (deck slide 11), and the
Observation's `encounter` matches the DiagnosticReport's `encounter` — same
patient, same visit, consistent context. ✔

### 5.1 Whole-Bundle reference audit

Counting every `reference` value in Valorie864's Bundle programmatically:
**6,285 references** in total. **4,518** resolve directly to an entry
`fullUrl` inside the Bundle. The remaining **1,767** are not broken links —
they are other reference styles a support engineer must recognize:

| Reference style | Count | Resolves against |
|-----------------|-------|------------------|
| `Practitioner?identifier=http://hl7.org/fhir/sid/us-npi\|…` | 734 | `practitionerInformation1797610869448.json` (conditional reference by NPI) |
| `Location?identifier=https://github.com/synthetichealth/synthea\|…` | 501 | `hospitalInformation1797610869448.json` |
| `Organization?identifier=https://github.com/synthetichealth/synthea\|…` | 306 | `hospitalInformation1797610869448.json` |
| `#referral`, `#coverage` (contained references) | 226 | `contained` resources inside the Claim/EOB itself |

Lesson: "reference does not resolve inside this file" ≠ "reference is
invalid." The resolution target depends on the reference style.

## 6. Three clinical concepts: FHIR JSON vs C-CDA XML

Same patient (Valorie864), same simulated history, two serializations.
Synthea generates the history first and exports both views; neither file is
converted from the other (deck slide 3).

### Concept 1 — Patient identity: `Patient` vs `recordTarget`

FHIR (`…Mayert710_6e9b2bd4-….json`):

```json
{
  "resourceType": "Patient",
  "id": "6e9b2bd4-3680-4e4b-09e2-f0628e8a679d",
  "identifier": [
    { "system": "https://github.com/synthetichealth/synthea",
      "value": "6e9b2bd4-3680-4e4b-09e2-f0628e8a679d" },
    { "type": { "coding": [{ "system": "http://terminology.hl7.org/CodeSystem/v2-0203",
                             "code": "MR", "display": "Medical Record Number" }] },
      "system": "http://hospital.smarthealthit.org",
      "value": "6e9b2bd4-3680-4e4b-09e2-f0628e8a679d" }
  ],
  "name": [{ "family": "Mayert710", "given": ["Valorie864", "Florence828"] }],
  "gender": "female",
  "birthDate": "1979-03-09"
}
```

C-CDA (`…Mayert710_6e9b2bd4-….xml`, header):

```xml
<ClinicalDocument xmlns="urn:hl7-org:v3">
  <templateId root="2.16.840.1.113883.10.20.22.1.1" extension="2015-08-01"/>
  <id root="2.16.840.1.113883.19.5"
      extension="6e9b2bd4-3680-4e4b-09e2-f0628e8a679d"
      assigningAuthorityName="https://github.com/synthetichealth/synthea"/>
  <code code="34133-9" displayName="Summarization of episode note"
        codeSystem="2.16.840.1.113883.6.1" codeSystemName="LOINC"/>
  <effectiveTime value="20261225093440"/>
  <recordTarget>
    <patientRole>
      <id root="2.16.840.1.113883.19.5"
          extension="6e9b2bd4-3680-4e4b-09e2-f0628e8a679d"
          assigningAuthorityName="https://github.com/synthetichealth/synthea"/>
      <patient>
        <name><given>Valorie864 Florence828</given><family>Mayert710</family></name>
        <administrativeGenderCode code="F" codeSystem="2.16.840.1.113883.5.1"
                                  codeSystemName="HL7 AdministrativeGender"/>
        <birthTime value="19790309093440"/>
      </patient>
    </patientRole>
  </recordTarget>
  <!-- author and custodian (OUTER CAPE HEALTH SERVICES) follow in the header -->
```

Comparison:

- The **same UUID** identifies the patient in both files — as FHIR
  `Patient.id` and `identifier.value`, and as the C-CDA `id/@extension` in
  `recordTarget`. Identity survives the format change; the *shape* does not.
- FHIR separates the server-local `id` from business `identifier`s, each
  with a `system` URI. C-CDA uses an OID `root` + `extension` pair — the
  same idea (assigning authority + value) in HL7 v3 clothing.
- Gender: FHIR `"female"` (a code from a small value set) vs C-CDA
  `administrativeGenderCode code="F"` with its code system OID spelled out.
- The C-CDA header additionally carries document context FHIR spreads
  elsewhere: document type (LOINC 34133-9, Summarization of episode note),
  `templateId` declaring the C-CDA constraints, `effectiveTime`, author,
  and custodian organization. In FHIR, that provenance lives in the
  `Provenance` resource and `DocumentReference` metadata instead.

### Concept 2 — Diagnosis: `Condition` vs Problems section entry

FHIR: the Condition from Trace 2 — SNOMED CT `37320007`
"Loss of teeth (disorder)", `subject` → Patient, `encounter` → the
1990-04-06 Encounter.

C-CDA: Problems section (LOINC `11450-4`), which carries **both** a
human-readable narrative table and coded entries (deck slide 14). Narrative
excerpt:

```
Start                  Stop   Description                              Code
1990-04-06T09:34:40Z          Loss of teeth (disorder)                 SNOMED-CT 37320007
1997-05-02T10:18:14Z          Serving in military service (finding)    SNOMED-CT 1187604002
1997-05-02T10:18:14Z          Housing unsatisfactory (finding)         SNOMED-CT 105531004
```

Coded entry for the same problem:

```xml
<observation classCode="OBS" moodCode="EVN">
  <code code="64572001" displayName="Condition"
        codeSystem="2.16.840.1.113883.6.96" codeSystemName="SNOMED-CT"/>
  <value xsi:type="CD" code="37320007"
         codeSystem="2.16.840.1.113883.6.96"
         displayName="Loss of teeth (disorder)"/>
</observation>
```

Comparison:

- Same SNOMED CT code (`37320007`), same start date (1990-04-06) in both.
- In FHIR the diagnosis **is** the resource (`Condition.code`). In C-CDA it
  is an `observation` entry whose `code` says "this entry is a Condition"
  (SNOMED CT 64572001) and whose `value` carries the actual diagnosis —
  an extra layer of indirection.
- Counts line up exactly: **43 Conditions** in FHIR, **43 entries** in the
  C-CDA Problems section. (The same holds across sections — Medications
  30 = MedicationRequest 30, Encounters 83, Immunizations 12,
  Surgeries 195 = Procedure 195 — because both exporters serialize the
  same simulated history.)
- Only C-CDA carries the narrative table a clinician can read without
  software; only FHIR carries machine-followable references to the Patient
  and Encounter. If narrative and entries ever disagreed, that would be a
  data-quality defect to investigate, not silently resolve (slide 14).

### Concept 3 — Lab result: `Observation` vs Diagnostic Results entry

FHIR: the glucose Observation from Trace 3 — LOINC `2339-0`,
`valueQuantity` 108.37 mg/dL (UCUM), grouped under a Basic metabolic panel
`DiagnosticReport`, linked to Patient and Encounter.

C-CDA: Diagnostic Results section (LOINC `30954-2`, 42 entries), entry
excerpt:

```xml
<observation classCode="OBS" moodCode="EVN">
  <code code="2339-0" displayName="Glucose [Mass/volume] in Blood"
        codeSystem="2.16.840.1.113883.6.1" codeSystemName="LOINC"/>
  <value xsi:type="PQ" value="108.37" unit="mg/dL"/>
</observation>
```

Neighbouring entries in the same section: Urea nitrogen (LOINC 6299-2,
11.77 mg/dL), Creatinine (38483-4, 1.04 mg/dL), Calcium (49765-1,
9.57 mg/dL) — the rest of the metabolic panel.

Comparison:

- Identical LOINC code, value, and unit (2339-0, 108.37, mg/dL) in both
  formats. Terminology is the shared language; syntax is not.
- FHIR models the panel explicitly: one `DiagnosticReport` with 8 `result`
  references to 8 Observations. C-CDA flattens results into section entries;
  the panel grouping is implied by proximity, not by references.
- The FHIR Observation also carries `category` (laboratory),
  `effectiveDateTime`, `issued`, and subject/encounter references. The C-CDA
  entry relies on section context and the document header for patient and
  timing context.
- Vital signs show the same pattern: the FHIR blood-pressure panel
  (LOINC 85354-9, US Core profile, components systolic 8480-6 = 128 mm[Hg]
  and diastolic 8462-4 = 71 mm[Hg] on 2019-03-15) has no single equivalent
  entry in the C-CDA Vital Signs section (LOINC 8716-3), which instead
  lists individual measurements such as intraocular pressure
  (LOINC 79893-4, 15 mm[Hg]). Same history, different inclusion and
  grouping — exactly the "do not assume a lossless 1:1 conversion" warning
  from slide 3.

### C-CDA section inventory (Valorie864, for reference)

| Section (LOINC) | Title | Entries | FHIR counterpart count |
|-----------------|-------|---------|------------------------|
| 48765-2 | Allergies | 0 | AllergyIntolerance: 0 |
| 10160-0 | Medications | 30 | MedicationRequest: 30 |
| 30954-2 | Diagnostic Results | 42 | DiagnosticReport: 125 (incl. notes) |
| 11450-4 | Problems | 43 | Condition: 43 |
| 47519-4 | Surgeries | 195 | Procedure: 195 |
| 46240-8 | Encounters | 83 | Encounter: 83 |
| 8716-3 | Vital Signs | 1 | Observation (vital-signs): part of 364 |
| 11369-6 | Immunizations | 12 | Immunization: 12 |
| 18776-5 | Plan of Care | 0 | CarePlan: 1 |
| 29762-2 | Social History | 1 | Observation (social-history): part of 364 |
| 47420-5 | Functional Status | 19 | Observation (survey/exam): part of 364 |

## 7. Plausible support defect and triage

### Defect report (simulated)

**Title:** Observation import fails — "subject reference could not be resolved"

**Scenario:** An integration engine imports Synthea-style transaction
Bundles into a FHIR server. The import job rejects a batch with
`Observation subject reference could not be resolved`, even though the
Patient entry is present in the same Bundle. (This mirrors the Lesson 03
case study, slide 24, and the reference styles found in §5.1.)

**Expected:** The server resolves `urn:uuid:` references through entry
`fullUrl` values during transaction processing and creates the Patient,
Encounter, and Observation with correct links.

**Actual:** Observations are rejected; Encounters from the same Bundle
import successfully.

### Hypotheses

- **A — Referenced Patient missing on the server.** The Patient entry failed
  earlier in the transaction (e.g. profile validation), so every resource
  pointing at it fails downstream.
- **B — `fullUrl` / URN not resolved.** The importer rewrites or strips
  `urn:uuid:` fullUrls, or processes entries out of order, so
  `subject.reference` values no longer match any entry.
- **C — Reference rewritten incorrectly during import.** A mapping step
  converts `urn:uuid:6e9b2bd4-…` to `Patient/6e9b2bd4-…` (or vice versa)
  for some resource types but not others — consistent with Encounters
  succeeding while Observations fail.
- **D — Conditional references treated as broken.** References like
  `Practitioner?identifier=…` (734 in this Bundle) are flagged unresolved
  because the Practitioner/Organization/Location resources live in separate
  files (`practitionerInformation…json`, `hospitalInformation…json`) that
  were never loaded.

### Triage steps

1. **Collect evidence first (no PHI):** environment and server version,
   endpoint and HTTP method, response status, correlation/request ID,
   timestamp, and the redacted `OperationOutcome` (`severity`, `code`,
   `diagnostics`, `expression`). Expected vs actual result, and exact
   reproduction steps with a synthetic Bundle.
2. **Inspect the Bundle structure:** confirm `Bundle.type` is `transaction`;
   confirm a Patient entry exists; compare its `fullUrl` character-for-
   character with the failing Observation's `subject.reference`.
3. **Check transaction semantics:** verify entry `request` elements
   (method/url) are present and that the server supports atomic transaction
   processing with URN resolution; test with a minimal 3-resource Bundle
   (Patient + Encounter + Observation) on a test endpoint.
4. **Isolate by resource type:** import the Encounter alone, then the
   Observation alone, to confirm hypothesis C's type-specific rewriting.
5. **Check reference styles separately:** count `urn:uuid:`, conditional
   (`Type?identifier=…`), and contained (`#…`) references; confirm the
   shared Practitioner/Organization/Location files were loaded before
   patient Bundles (hypothesis D).
6. **Validate in layers:** JSON syntax → base FHIR R4 rules → US Core
   profile (e.g. the blood-pressure Observation declares
   `us-core-blood-pressure`). A Patient failing profile validation would
   cascade into reference failures (hypothesis A) — check the
   `OperationOutcome` for the Patient entry, not only the Observation.
7. **Verify the fix:** re-import the synthetic Bundle; confirm all
   references resolve, then query
   `GET /Observation?patient=<id>` and confirm the searchset returns the
   expected Observations linked to the correct Patient and Encounter.
8. **Document:** root cause, evidence, fix, and a regression test using a
   synthetic fixture — never real patient payloads in tickets or logs.

## 8. Conclusion

Three Synthea patients produced 2,277 FHIR resources across 19 resource
types, plus matching C-CDA documents. The same simulated history is
recognizable in both formats — identical patient UUID, identical SNOMED CT
and LOINC codes, identical values and units, and section counts that mirror
resource counts — but the shapes differ in ways that matter for support
work: FHIR is a graph of referenced resources (6,285 references in one
Bundle, in four distinct styles), while C-CDA is a single document whose
header gives context and whose sections pair human-readable narrative with
coded entries. Knowing which shape you are looking at, how its references
resolve, and which validation layer failed is the core troubleshooting
skill this lesson builds.

## 9. References

- HL7 FHIR R4 — Bundle: https://hl7.org/fhir/R4/bundle.html
- HL7 FHIR R4 — RESTful API: https://hl7.org/fhir/R4/http.html
- HL7 FHIR R4 — Observation: https://hl7.org/fhir/R4/observation.html
- HL7 FHIR R4 — OperationOutcome: https://hl7.org/fhir/R4/operationoutcome.html
- Synthea repository: https://github.com/synthetichealth/synthea
- HAPI FHIR parsing: https://hapifhir.io/hapi-fhir/docs/model/parsers.html
- Lesson 03 deck: `Lesson_03_Synthea_CCDA_FHIR_Hands_On.pptx`
