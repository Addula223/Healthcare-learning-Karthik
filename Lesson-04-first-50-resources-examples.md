# Lesson 04 — First 50 FHIR R4 Resources: Example Scenarios

**Student:** Pithambhar Reddy Addula · **Course:** US Healthcare
Interoperability Engineering · **Date:** 2026-12-18

One concrete example scenario for each of the first 50 resources in the
Lesson 04 deck (slides 11–60, alphabetical atlas). All names and values
are fictional.

| # | Resource | Example scenario |
|---|----------|------------------|
| 1 | Account | After Ravi's three-day hospital stay, the billing department opens Account ACC-7781 to collect his room, lab, and pharmacy charges in one place. |
| 2 | ActivityDefinition | The clinic defines a reusable "measure blood pressure" instruction once, so every hypertension care plan can reuse the same steps. |
| 3 | AdverseEvent | Two hours after her flu shot, Meena develops a rash on her arm, and the nurse records it as an adverse event linked to the vaccination. |
| 4 | AllergyIntolerance | Arun's chart warns every clinician that penicillin causes him hives, so the system blocks penicillin orders for him. |
| 5 | Appointment | Priya books a cardiology visit for Tuesday at 10:30 AM with Dr. Shah to review her ECG results. |
| 6 | AppointmentResponse | Dr. Shah's office accepts Priya's Tuesday appointment, and the response changes its status from proposed to booked. |
| 7 | AuditEvent | At 10:00 AM, the patient-portal app reads Patient/101's record, and the server logs who accessed it and when. |
| 8 | Basic | The hospital needs to store a parking-pass record for patient families, so it uses Basic because no dedicated FHIR resource fits. |
| 9 | Binary | The signed discharge letter is stored as a PDF file, and the Binary resource holds the actual PDF bytes. |
| 10 | BiologicallyDerivedProduct | The blood bank labels one donated unit of red blood cells, batch B-441, so it can be traced to the donor and the patient who receives it. |
| 11 | BodyStructure | The dermatologist records that Kavya's lesion is on her left forearm, 5 cm below the elbow, before scheduling its removal. |
| 12 | Bundle | When the app searches for Ravi's lab results, the server returns one Bundle containing three Observation resources. |
| 13 | CapabilityStatement | A new app connects to the hospital server and first reads its CapabilityStatement to learn that Patient search by name is supported. |
| 14 | CarePlan | Dr. Rao creates a diabetes care plan for Suresh: check HbA1c every three months, walk 30 minutes daily, and review medicines in June. |
| 15 | CareTeam | Anitha's care team lists her nurse, endocrinologist, and dietitian, so everyone knows who is responsible for her diabetes care. |
| 16 | CatalogEntry | The hospital's service catalog lists "MRI Brain with contrast" as an orderable item with its price and department. |
| 17 | ChargeItem | Yesterday's CT scan for Vikram generates a charge of $450 on his hospital account. |
| 18 | ChargeItemDefinition | Finance defines once that every MRI brain scan costs $800, and all future MRI charges reuse that definition. |
| 19 | Claim | The clinic sends a claim to the insurer asking payment for Priya's outpatient knee procedure. |
| 20 | ClaimResponse | The insurer replies that it will pay $720 of the $900 claim, and the patient owes the remaining $180. |
| 21 | ClinicalImpression | After examining a coughing patient with fever, Dr. Lee records her assessment: possible pneumonia, pending chest X-ray. |
| 22 | CodeSystem | The hospital publishes its own list of visit-reason codes, such as "FOLLOW-UP" and "NEW-CONSULT", as a CodeSystem. |
| 23 | Communication | The clinic sends Meena a secure message: "Your lab results are normal; no action needed." |
| 24 | CommunicationRequest | The scheduling system is asked to send appointment reminders to all patients booked for tomorrow. |
| 25 | CompartmentDefinition | The server defines that a patient's compartment includes their Conditions, Observations, and Encounters, so access can be limited to one patient. |
| 26 | Composition | The discharge document's Composition arranges its sections in order: reason for admission, hospital course, discharge medicines. |
| 27 | ConceptMap | The lab maps its local code "GLU" to the standard LOINC code 2339-0 so other systems understand it as blood glucose. |
| 28 | Condition | Arun is diagnosed with type 2 diabetes on 2026-03-15, and it is recorded as a Condition on his chart. |
| 29 | Consent | Kavya signs a consent allowing the hospital to share her records with her family doctor, Dr. Menon. |
| 30 | Contract | The hospital and the insurer sign a Contract defining the terms under which patient data will be exchanged. |
| 31 | Coverage | Suresh's insurance policy POL-123 with Star Health is recorded as his Coverage for billing. |
| 32 | CoverageEligibilityRequest | Before booking an MRI, the clinic asks the insurer whether Vikram's imaging benefit is still active. |
| 33 | CoverageEligibilityResponse | The insurer confirms Vikram is eligible for imaging, with a $50 copay. |
| 34 | DetectedIssue | The system alerts Dr. Rao that two active orders for Anitha conflict: warfarin and a new NSAID that raises bleeding risk. |
| 35 | Device | Ravi is assigned insulin pump serial number IP-90210, and the Device record tracks it as his. |
| 36 | DeviceDefinition | The manufacturer's specification for ECG monitor model CardioX200 — its leads, battery, and measurements — is stored once as a DeviceDefinition. |
| 37 | DeviceMetric | The pulse oximeter's oxygen-saturation metric is defined with its unit (percent) and update rate. |
| 38 | DeviceRequest | Dr. Lee orders a home oxygen concentrator for Meena to use after discharge. |
| 39 | DeviceUseStatement | At his visit, Suresh reports that he uses a home glucometer every morning before breakfast. |
| 40 | DiagnosticReport | The CBC report groups Priya's hemoglobin, WBC, and platelet Observations into one lab report for the doctor. |
| 41 | DocumentManifest | When Arun transfers hospitals, a DocumentManifest lists every document in his transfer package: discharge summary, lab reports, and imaging. |
| 42 | DocumentReference | The chart points to Arun's C-CDA discharge summary file so any clinician can open it from his record. |
| 43 | EffectEvidenceSynthesis | Researchers summarize 12 studies and conclude the new drug lowers HbA1c by 0.8% on average. |
| 44 | Encounter | Priya attends her outpatient cardiology appointment on Tuesday; the visit itself is recorded as an Encounter. |
| 45 | Endpoint | The hospital publishes its FHIR base address, https://fhir.hospital.example/r4, as an Endpoint so apps know where to connect. |
| 46 | EnrollmentRequest | A new employee, Nikhil, requests enrollment in the company's health insurance plan. |
| 47 | EnrollmentResponse | The insurer replies that Nikhil is enrolled from January 1, with member ID M-5567. |
| 48 | EpisodeOfCare | Anitha's pregnancy is tracked as one EpisodeOfCare across all her prenatal visits, delivery, and postnatal checkup. |
| 49 | EventDefinition | The system defines a reusable trigger: when a potassium result exceeds 6.0, start the urgent-alert workflow. |
| 50 | Evidence | A research record stores the finding that daily walking reduced readmissions by 15% in heart-failure patients. |

## References

- HL7 FHIR R4 resource list: https://hl7.org/fhir/R4/resourcelist.html
- Lesson 04 deck: `Lesson_04_FHIR_R4_Deep_Concepts_All_Resources.pptx`
