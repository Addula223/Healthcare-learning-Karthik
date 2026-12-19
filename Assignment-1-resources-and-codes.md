# Assignment 1 — Five FHIR Resources and Terminology Codes

**Student:** Pithambhar Reddy Addula · **Course:** US Healthcare
Interoperability Engineering · **Date:** 2026-12-19

Notes from the HL7 FHIR R4 specification pages for five resources,
followed by the basics of SNOMED CT, LOINC, and RxNorm. Every example
follows the same fictional patient, Ravi.

## Patient

HL7 defines Patient as "demographics and other administrative
information about an individual or animal receiving care." It holds the
"who" of the record: the information needed for administrative,
financial, and logistic work, not clinical findings. Each organization
that treats a person keeps its own Patient resource, so Ravi may exist
as several Patient resources in different systems, linked by
identifiers.

Key elements: `identifier` (medical record number and other ids),
`active` (whether the record is in use), `name`, `telecom`, `gender`
(male, female, other, unknown), `birthDate`, `deceased[x]`, `address`,
`maritalStatus`, `contact` (guardian or family), `communication`
(preferred language), `generalPractitioner`, `managingOrganization`,
and `link` (points to another Patient resource for the same person,
with type replaced-by, replaces, refer, or seealso). Patient has no
status element; `active` does that job. Almost every clinical resource
points back to Patient through a `subject` reference.

Example: Ravi's Patient resource carries his name, birth date, phone,
address, and medical record number, and every visit, diagnosis, and
lab result in his chart references it.

Source: https://hl7.org/fhir/R4/patient.html

## Encounter

An Encounter is an interaction between a patient and healthcare
provider(s) to provide services or assess health status. It covers
ambulatory, emergency, home health, inpatient, and virtual settings,
from pre-admission through admission, stay, and discharge. It is not
the appointment: Appointment books the slot, Encounter records that
Ravi actually showed up and what happened.

Key elements: `status` and `statusHistory`, `class` (the setting, such
as ambulatory, emergency, or inpatient), `type` and `serviceType`,
`subject` (reference to Patient), `participant` (practitioners
involved), `appointment`, `period` (start and end), `reasonCode` and
`reasonReference` (why the visit happened), `diagnosis` (references to
Condition, with role and rank), `hospitalization` (admission details),
`location`, and `partOf` (a smaller encounter inside a bigger one,
such as a ward stay inside a hospitalization). Status values:
planned, arrived, triaged, in-progress, onleave, finished, cancelled —
typically moving planned, then in-progress, then finished.

Example: Ravi's Tuesday cardiology visit is an Encounter with class
ambulatory, status finished, subject pointing to Ravi, and a diagnosis
reference to his hypertension Condition.

Source: https://hl7.org/fhir/R4/encounter.html

## Condition

A Condition is a clinical condition, problem, diagnosis, or other
event, situation, or issue that has risen to a level of concern. It
can be a diagnosis made during one encounter, an item on the problem
list, or a health concern needing monitoring, such as pregnancy or
susceptibility to falls. Signs and symptoms that only support a
diagnosis usually belong in Observation; Condition is for problems
that need long-term management or tracking. Other resources reference
Condition as the reason for an action, for example a medication order.

Key elements: `clinicalStatus`, `verificationStatus`, `category`
(problem-list-item or encounter-diagnosis), `severity`, `code` (what
the condition is, usually a SNOMED CT code), `bodySite`, `subject`
(reference to Patient, required), `encounter` (where it was recorded),
`onset[x]` and `abatement[x]` (when it started and ended),
`recordedDate`, `recorder`, `asserter`, `stage`, `evidence`, and
`note`. Clinical status values: active, recurrence, relapse,
inactive, remission, resolved. Verification status values:
unconfirmed, provisional, differential, confirmed, refuted,
entered-in-error.

Example: Ravi's type 2 diabetes is a Condition with code SNOMED CT
44054006, clinicalStatus active, verificationStatus confirmed, onset
in 2026, subject pointing to Ravi.

Source: https://hl7.org/fhir/R4/condition.html

## Observation

Observation holds measurements and simple assertions about a patient:
vital signs, laboratory results, imaging findings, clinical findings,
device measurements, assessment scores, and social history. Most are
simple name/value pairs. DiagnosticReport gives clinical context for a
set of Observations, such as a lab panel. Observation should not be
used for diagnoses (that is Condition) or for things with their own
resource, such as allergies or procedures.

Key elements: `status`, `category` (vital-signs, laboratory, exam,
survey, social-history, and others), `code` (what was measured,
usually a LOINC code, required), `subject` (reference to Patient),
`encounter`, `effective[x]` (when it was measured), `issued`,
`performer`, `value[x]` (the result: quantity with unit, coded value,
string, boolean, and other types), `dataAbsentReason`,
`interpretation` (high, low, normal), `referenceRange`, `hasMember`
(grouping related Observations), `derivedFrom`, and `component`
(parts of one measurement, such as systolic and diastolic in a blood
pressure panel). Status values: registered, preliminary, final,
amended, corrected, cancelled, entered-in-error, unknown.

Example: Ravi's glucose result is an Observation with code LOINC
2339-0, valueQuantity 108 mg/dL, status final, subject pointing to
Ravi, and encounter pointing to his lab visit.

Source: https://hl7.org/fhir/R4/observation.html

## MedicationRequest

MedicationRequest is an order or request for both supply of a
medication and the instructions for giving it to a patient. It covers
inpatient orders, community prescriptions, over-the-counter medicines,
and supplements, and each request covers only one medication. It is
the "order" step of the medication chain: MedicationDispense is the
pharmacy supplying it, MedicationAdministration is the patient
actually taking it, and MedicationStatement is a report that the
patient takes it.

Key elements: `status`, `intent`, `priority` (routine, urgent, asap,
stat), `medication[x]` (the drug, as a code, usually RxNorm, or a
reference to a Medication resource, required), `subject` (reference
to Patient, required), `encounter`, `authoredOn`, `requester` (the
prescriber), `reasonCode` and `reasonReference` (why it was ordered,
often pointing to a Condition), `dosageInstruction` (how to take it),
`dispenseRequest` (quantity, refills, validity period), `substitution`,
and `priorPrescription`. Status values: active, on-hold, cancelled,
completed, entered-in-error, stopped, draft, unknown. Intent values
include proposal, plan, and order — an actual prescription is intent
order.

Example: Dr. Shah's prescription of metformin 500 mg extended-release
for Ravi is a MedicationRequest with status active, intent order, an
RxNorm medication code, subject pointing to Ravi, and reasonReference
pointing to his diabetes Condition.

Source: https://hl7.org/fhir/R4/medicationrequest.html

## SNOMED CT

SNOMED CT is the clinical terminology for diagnoses, findings,
procedures, and body structures — the "what is wrong" and "what was
done" language of the chart. Every concept has a numeric concept ID,
a fully specified name, and synonyms; for example, 44054006 is
"Diabetes mellitus type 2 (disorder)". Concepts sit in a hierarchy, so
type 2 diabetes is a kind of diabetes mellitus, which is a kind of
metabolic disease; a computer can therefore find all diabetic patients
even if their exact codes differ. In FHIR, SNOMED CT appears in
Condition.code, Procedure.code, Encounter.type and reasonCode,
Observation values for findings, and bodySite. The code system URI is
http://snomed.info/sct. In C-CDA, SNOMED CT codes appear in the
Problems section entries.

## LOINC

LOINC (Logical Observation Identifiers Names and Codes) identifies
observations and documents — lab tests, vital signs, measurements,
and clinical document types. A LOINC code such as 2339-0 means
"Glucose [Mass/volume] in Blood"; the code itself is just a number
with a check digit, and its meaning comes from six parts behind it:
what was measured, the property, timing, specimen, scale, and method.
Panel codes group related results: 85354-9 is the blood pressure
panel, with components 8480-6 (systolic) and 8462-4 (diastolic). In
FHIR, LOINC appears in Observation.code, DiagnosticReport.code, and
DocumentReference.type. In C-CDA, LOINC identifies the document type
and each section, such as Problems (11450-4) and Diagnostic Results
(30954-2).

## RxNorm

RxNorm is the medication terminology: it names drugs in a standard,
computable way. Every drug concept has an RxCUI, a numeric identifier.
RxNorm separates the ingredient (metformin, RxCUI 6809) from the
clinical drug, which adds strength and dose form — for example,
"24 HR Metformin hydrochloride 500 MG Extended Release Oral Tablet"
(RxCUI 860975). This lets systems match a brand product, a generic
product, and the plain ingredient as the same medication family. In
FHIR, RxNorm appears in MedicationRequest.medicationCodeableConcept,
Medication.code, and MedicationAdministration. The code system URI is
http://www.nlm.nih.gov/research/umls/rxnorm. In C-CDA, RxNorm codes
appear in the Medications section.

## How the three divide the work

One patient story uses all three: SNOMED CT says what Ravi has
(diabetes, 44054006) in his Condition; LOINC says what was measured
(glucose, 2339-0; blood pressure panel, 85354-9) in his Observations;
RxNorm says what he takes (metformin 500 mg extended-release, 860975)
in his MedicationRequest. Diagnoses, observations, medications —
each code system owns one job, and together they make the record
understandable to other systems.
