# Lesson 03 — Synthea Hands-On: Example Scenarios

**Student:** Pithambhar Reddy Addula · **Course:** US Healthcare
Interoperability Engineering · **Date:** 2026-12-19

One concrete example for each key concept in the Lesson 03 deck. Every
example follows the same patient, Ravi.

### 1. One journey, two representations

Ravi's hospital visit is exported twice: once as a FHIR JSON Bundle and
once as a C-CDA XML document. Same history, two shapes — neither file is
converted from the other.

### 2. Generate a tiny synthetic dataset

Running `./run_synthea -p 3` creates three fictional patients, including
Ravi, with full medical histories and no real patient data.

### 3. Explore the output folders

Ravi's files land in two folders: `output/fhir/Ravi_....json` and
`output/ccda/Ravi_....xml`, with the same UUID in both filenames.

### 4. JSON: begin with the outermost object

Opening Ravi's JSON file, the first thing to check is the outermost
object: `"resourceType": "Bundle"`, which tells you the file is a
package of resources, not a single Patient.

### 5. Bundle types are not interchangeable

Ravi's Synthea file is a `transaction` Bundle meant for importing into a
server. A search result for Ravi would come back as a `searchset` Bundle
instead — same wrapper, different purpose.

### 6. Patient: demographics and identifiers

Ravi's Patient resource carries his name, birth date, and two
identifiers: his Synthea UUID and his medical record number.

### 7. Resources are a graph, not a spreadsheet

Ravi's diabetes Condition does not sit in a table row; it points to Ravi
and to the Encounter where Dr. Shah diagnosed it, like nodes in a graph.

### 8. Reading references in JSON

Ravi's Encounter has `subject.reference = urn:uuid:...`, and following
that reference inside the Bundle lands exactly on Ravi's Patient entry.

### 9. Observation: code + value + unit

Ravi's glucose result is only meaningful with all three parts: LOINC
2339-0 (what was measured), 108.37 (the value), and mg/dL (the unit).

### 10. C-CDA: start at ClinicalDocument

Ravi's XML file begins with `ClinicalDocument`, and its `templateId`
declares that the document follows C-CDA rules.

### 11. C-CDA header: identity and context

The header of Ravi's C-CDA names him in `recordTarget`, and also says
who wrote the document, which hospital is responsible, and when it was
created.

### 12. C-CDA sections: narrative and coded entries

The Problems section of Ravi's C-CDA shows a readable table for humans
and, underneath, coded entries with SNOMED CT codes for computers.

### 13. Crosswalk: similar concepts, different shapes

Ravi's diabetes is a `Condition` resource in FHIR, but in C-CDA it is an
`observation` entry inside the Problems section — same concept,
different shape.

### 14. Mini-lab: trace one patient

Starting from Ravi's Patient resource, follow his Encounter, then the
Condition diagnosed there, then the lab Observation from that visit —
one patient traced end to end.

### 15. FHIR REST: reading one resource

`GET /Patient/ravi-101` returns just Ravi's Patient resource, nothing
else.

### 16. FHIR REST: searching returns a Bundle

`GET /Observation?patient=ravi-101` returns a searchset Bundle holding
all of Ravi's Observations.

### 17. Common HTTP support symptoms

When Ravi's app sends a wrong patient id, the server answers 404 Not
Found; when it sends a broken resource, it answers 400 Bad Request.

### 18. OperationOutcome: a structured clue

Instead of a plain error page, the server returns an OperationOutcome
saying exactly which field in Ravi's Observation failed and why.

### 19. Validation has several layers

Ravi's blood-pressure Observation can pass JSON syntax and base FHIR
rules, yet still fail the US Core profile if a required component is
missing.

### 20. Java lab: parse FHIR with HAPI

A small Java program using HAPI FHIR reads Ravi's Bundle file and prints
his name and his number of Conditions.

### 21. Support ticket: what evidence matters

When Ravi's record fails to import, the ticket includes the server
version, the endpoint, the status code, and the redacted
OperationOutcome — never his real data.

### 22. Case study: an Observation fails import

Ravi's glucose Observation is rejected with "subject reference could not
be resolved", even though his Patient entry is in the same Bundle, so
the team checks how the importer handles `urn:uuid` references.

## References

- Synthea: https://github.com/synthetichealth/synthea
- HL7 FHIR R4 Bundle: https://hl7.org/fhir/R4/bundle.html
- Lesson 03 deck: `Lesson_03_Synthea_CCDA_FHIR_Hands_On.pptx`
