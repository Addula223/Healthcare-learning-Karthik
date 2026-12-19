# Assignment 2 — Investigating One Synthea Patient

**Student:** Pithambhar Reddy Addula · **Course:** US Healthcare
Interoperability Engineering · **Date:** 2026-12-19

> All patients are fictional, generated locally with Synthea. No real
> patient data and no credentials are included.

## Generating 15 patients

Fifteen fictional patients were generated with Synthea, with both the
FHIR R4 JSON and C-CDA XML exporters enabled:

```bash
./run_synthea -p 15 -s 12345 \
  --exporter.fhir.export=true \
  --exporter.ccda.export=true
```

(Executed with the official prebuilt `synthea-with-dependencies.jar`
on Temurin JDK 17; seed 12345, Massachusetts. Synthea's `-p 15` means
15 living patients; one additional deceased patient was also exported,
so 16 patient files were produced in each format, plus shared
hospital and practitioner files.)

## Selected patient

**Mrs. Louie190 Danita413 Ondricka197**, female, born 1946-10-19,
South Yarmouth, Massachusetts (Patient id
`3c4b499b-090b-c6fa-28d7-b56c6056d0a2`). She was chosen because her
80-year history is one of the richest readable records: 74 encounters
(including 2 inpatient stays and 1 emergency visit), 47 conditions,
590 observations, and 37 medication requests, with a clear story from
prediabetes to type 2 diabetes, heart disease, and an ankle fracture.

## Resource counts in her FHIR Bundle

Her transaction Bundle contains 1,562 entries across 19 resource
types:

- Observation: 590 (laboratory 360, vital-signs 117, survey 62, exam
  36, social-history 14, procedure 1)
- Procedure: 196
- DiagnosticReport: 154
- Claim: 111, and ExplanationOfBenefit: 111 (one adjudication per
  claim)
- SupplyDelivery: 96
- Encounter: 74 (ambulatory 55, home health 16, inpatient 2,
  emergency 1), and DocumentReference: 74 (one per encounter)
- Condition: 47
- MedicationRequest: 37
- Device: 12, ImagingStudy: 12, Immunization: 12
- Medication: 11, and MedicationAdministration: 11
- CarePlan: 6, and CareTeam: 6
- Patient: 1, Provenance: 1

## Tracing references

References use `urn:uuid:` values that match each entry's `fullUrl`.
One visit shows the whole graph. On 2019-02-23, Encounter
`...fe7d-df0561542faa` (ambulatory, general examination) has
`subject` pointing to the Patient. In that encounter:

- Condition `...cc65-2b5840eb296a` — SNOMED CT 44054006, type 2
  diabetes, active and confirmed — points to the Patient in `subject`
  and to the Encounter in `encounter`.
- Observation `...884b-e02851c1c22f` — LOINC 4548-4, HbA1c 7.58% —
  points to the same Patient and Encounter. The visit holds 38
  Observations in all, including glucose (LOINC 2339-0, 74.12 mg/dL),
  BMI 30.33 kg/m2, and a blood pressure panel (LOINC 85354-9).
- MedicationRequest `...6888-3d2cc7c1ef96` — RxNorm 860975, metformin
  500 mg extended-release — points to the Patient, the Encounter, and,
  in `reasonReference`, back to the diabetes Condition. The order
  explains itself: this drug, for this patient, because of this
  diagnosis.

DiagnosticReports group results the same way: the lipid panel report
(LOINC 57698-3, 2026-04-11) has 4 `result` references, the first
landing on a cholesterol Observation (LOINC 2093-3, 153.63 mg/dL)
whose subject and encounter match the report's.

## Medical history timeline

Key events reconstructed from the JSON, oldest first:

- **1946-10-19** — Born in Brookline, Massachusetts (Patient).
- **1961-11-25** — First recorded encounter, a well-child visit
  (Encounter, ambulatory).
- **1968-12-21** — Prediabetes recorded (Condition, SNOMED CT
  714628002).
- **1971-12-25** — Anemia (Condition, SNOMED CT 271737000).
- **1983-11-12** — Obesity, BMI 30+ (Condition, SNOMED CT 162864005).
- **2001-10-05 to 2001-10-30** — Sleep disorder, then sleep apnea
  (Conditions); inpatient stay 2001-10-29 for the sleep disorder
  (Encounter, inpatient).
- **2011-01-08** — Ischemic heart disease diagnosed (Condition,
  SNOMED CT 414545008). Heart medicines start 2011-01-15:
  clopidogrel, simvastatin 20 mg, metoprolol, nitroglycerin spray
  (MedicationRequests, RxNorm codes).
- **2011-02-05** — Hospital admission after abnormal heart imaging;
  history of coronary artery bypass grafting recorded 2011-02-06
  (Encounter inpatient; Condition SNOMED CT 399261000).
- **2017-05-19** — Emergency visit for a fractured ankle: X-ray, bone
  immobilization, bone density scan, acetaminophen (Encounter
  emergency; Conditions SNOMED CT 125605004 and 16114001; Procedures).
- **2018-02-17** — Influenza and Td vaccines (Immunizations, CVX 140
  and 113); flu shots repeat in later years, COVID-19 doses in 2021.
- **2019-02-23** — Type 2 diabetes diagnosed, HbA1c 7.58%, BMI 30.33;
  metformin 500 mg extended-release started (Condition SNOMED CT
  44054006; Observations; MedicationRequest RxNorm 860975). Diabetic
  retinal eye exams begin 2019-03-30.
- **2020-02-29** — Metabolic syndrome, hyperlipidemia,
  hypertriglyceridemia, and hyperglycemia recorded (Conditions);
  simvastatin 10 mg starts 2020-03-21 for the hyperlipidemia.
- **2021-08-21** — Acute bronchitis, treated with a cough solution
  (Condition; MedicationRequest).
- **2021-11-13** — Referred to home health care; nursing, physical,
  occupational, and speech therapy follow (Procedures; 16 home-health
  Encounters in total).
- **2024-04-20** — Severe anxiety (panic) recorded, later resolved
  (Condition).
- **2026-04-04** — Latest check-up: HbA1c down to 5.54%, BMI 28.16,
  blood pressure 91/71 mm[Hg], metformin and simvastatin still active
  (Observations; MedicationRequests).
- **2026-11-23** — Most recent encounter, an ophthalmic examination
  (Encounter, ambulatory).

## The same patient in C-CDA

Her C-CDA document (LOINC 34133-9, Summarization of episode note)
carries the same UUID in the header `recordTarget`, the same name,
gender F, and birth date. Its sections hold the equivalent
information:

- Problems (LOINC 11450-4): 47 entries — exactly her 47 Conditions,
  including diabetes SNOMED CT 44054006.
- Medications (10160-0): 37 entries — exactly her 37
  MedicationRequests, including metformin RxNorm 860975.
- Encounters (46240-8): 74 entries — exactly her 74 Encounters.
- Surgeries (47519-4): 196 entries — exactly her 196 Procedures.
- Immunizations (11369-6): 12 entries — exactly her 12 Immunizations.
- Diagnostic Results (30954-2): 80 entries — the 80 DiagnosticReports
  that carry results; the other 74 reports are clinical notes, which
  C-CDA does not list here.
- Allergies (48765-2): 0 entries, matching the absence of any
  AllergyIntolerance in FHIR. Plan of Care (18776-5): 0 entries,
  although FHIR has 6 CarePlans. Vital Signs (8716-3) has only 1
  entry and Social History (29762-2) 1, against 590 FHIR
  Observations; Functional Status (47420-5) has 38.

Where they differ: FHIR is a graph — every Condition, Observation,
and MedicationRequest references the Patient and Encounter, and a
MedicationRequest references its reason Condition. C-CDA is one
document: the header gives patient and document context once, and
each section pairs a human-readable narrative table with coded
entries, with no references between entries. Grouping also differs:
FHIR groups a lipid panel as one DiagnosticReport with 4 result
references, and blood pressure as one Observation (LOINC 85354-9)
with systolic/diastolic components; C-CDA flattens results into
section entries, and the blood pressure panel code does not appear in
her XML at all. The codes, values, and counts largely match; the
shape does not.

## Conclusion

Fifteen generated patients gave one rich 80-year history that reads
clearly in both formats. In FHIR, references tie Patient, Encounter,
Condition, Observation, and MedicationRequest into one traceable
story; in C-CDA, the same story is a single document whose sections
mirror the resource counts almost exactly. Knowing where each fact
lives in both shapes is the core interoperability skill.
