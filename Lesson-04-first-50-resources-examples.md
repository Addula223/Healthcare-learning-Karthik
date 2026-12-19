# Lesson 04 — First 50 FHIR R4 Resources: Example Scenarios

**Student:** Pithambhar Reddy Addula · **Course:** US Healthcare
Interoperability Engineering · **Date:** 2026-12-18

One concrete example scenario for each of the first 50 resources in the
Lesson 04 deck (slides 11–60, alphabetical atlas). Every example follows
the same patient, Ravi, so the resources connect into one story.

| # | Resource | Example scenario |
|---|----------|------------------|
| 1 | Account | After Ravi's three-day hospital stay, the billing department opens Account ACC-7781 to collect his room, lab, and pharmacy charges in one place. |
| 2 | ActivityDefinition | The clinic defines a reusable "measure blood pressure" instruction once, so every care plan for Ravi can reuse the same steps. |
| 3 | AdverseEvent | Two hours after his flu shot, Ravi develops a rash on his arm, and the nurse records it as an adverse event linked to the vaccination. |
| 4 | AllergyIntolerance | Ravi's chart warns every clinician that penicillin causes him hives, so the system blocks penicillin orders for him. |
| 5 | Appointment | Ravi books a cardiology visit for Tuesday at 10:30 AM with Dr. Shah to review his ECG results. |
| 6 | AppointmentResponse | Dr. Shah's office accepts Ravi's Tuesday appointment, and the response changes its status from proposed to booked. |
| 7 | AuditEvent | At 10:00 AM, the patient-portal app reads Ravi's record, and the server logs who accessed it and when. |
| 8 | Basic | The hospital needs to store a parking-pass record for Ravi's family, so it uses Basic because no dedicated FHIR resource fits. |
| 9 | Binary | Ravi's signed discharge letter is stored as a PDF file, and the Binary resource holds the actual PDF bytes. |
| 10 | BiologicallyDerivedProduct | The blood bank labels one donated unit of red blood cells, batch B-441, so it can be traced to the donor and to Ravi, who receives it. |
| 11 | BodyStructure | The dermatologist records that Ravi's lesion is on his left forearm, 5 cm below the elbow, before scheduling its removal. |
| 12 | Bundle | When the app searches for Ravi's lab results, the server returns one Bundle containing three Observation resources. |
| 13 | CapabilityStatement | A new app connects to the hospital server and first reads its CapabilityStatement to learn that Patient search by name is supported, so it can find Ravi. |
| 14 | CarePlan | Dr. Shah creates a diabetes care plan for Ravi: check HbA1c every three months, walk 30 minutes daily, and review medicines in June. |
| 15 | CareTeam | Ravi's care team lists his nurse, Dr. Shah, and his dietitian, so everyone knows who is responsible for his diabetes care. |
| 16 | CatalogEntry | The hospital's service catalog lists "MRI Brain with contrast" as an orderable item, the same scan Dr. Shah later orders for Ravi. |
| 17 | ChargeItem | Yesterday's CT scan for Ravi generates a charge of $450 on his hospital account. |
| 18 | ChargeItemDefinition | Finance defines once that every MRI brain scan costs $800, and Ravi's MRI charge reuses that definition. |
| 19 | Claim | The clinic sends a claim to the insurer asking payment for Ravi's outpatient knee procedure. |
| 20 | ClaimResponse | The insurer replies that it will pay $720 of Ravi's $900 claim, and Ravi owes the remaining $180. |
| 21 | ClinicalImpression | After examining Ravi, who has a cough and fever, Dr. Shah records her assessment: possible pneumonia, pending chest X-ray. |
| 22 | CodeSystem | The hospital publishes its own list of visit-reason codes, such as "FOLLOW-UP" and "NEW-CONSULT", and Ravi's visit uses "FOLLOW-UP". |
| 23 | Communication | The clinic sends Ravi a secure message: "Your lab results are normal; no action needed." |
| 24 | CommunicationRequest | The scheduling system is asked to send Ravi an appointment reminder for tomorrow's visit. |
| 25 | CompartmentDefinition | The server defines that Ravi's compartment includes his Conditions, Observations, and Encounters, so access can be limited to just his record. |
| 26 | Composition | Ravi's discharge document Composition arranges its sections in order: reason for admission, hospital course, discharge medicines. |
| 27 | ConceptMap | The lab maps its local code "GLU" to the standard LOINC code 2339-0, so Ravi's glucose result is understood by other systems. |
| 28 | Condition | Ravi is diagnosed with type 2 diabetes on 2026-03-15, and it is recorded as a Condition on his chart. |
| 29 | Consent | Ravi signs a consent allowing the hospital to share his records with his family doctor, Dr. Shah. |
| 30 | Contract | The hospital and Ravi's insurer sign a Contract defining the terms under which his data will be exchanged. |
| 31 | Coverage | Ravi's insurance policy POL-123 with Star Health is recorded as his Coverage for billing. |
| 32 | CoverageEligibilityRequest | Before booking an MRI, the clinic asks the insurer whether Ravi's imaging benefit is still active. |
| 33 | CoverageEligibilityResponse | The insurer confirms Ravi is eligible for imaging, with a $50 copay. |
| 34 | DetectedIssue | The system alerts Dr. Shah that two active orders for Ravi conflict: warfarin and a new NSAID that raises bleeding risk. |
| 35 | Device | Ravi is assigned insulin pump serial number IP-90210, and the Device record tracks it as his. |
| 36 | DeviceDefinition | The manufacturer's specification for ECG monitor model CardioX200 — the model used on Ravi — is stored once as a DeviceDefinition. |
| 37 | DeviceMetric | Ravi's pulse oximeter defines its oxygen-saturation metric with its unit (percent) and update rate. |
| 38 | DeviceRequest | Dr. Shah orders a home oxygen concentrator for Ravi to use after discharge. |
| 39 | DeviceUseStatement | At his visit, Ravi reports that he uses a home glucometer every morning before breakfast. |
| 40 | DiagnosticReport | The CBC report groups Ravi's hemoglobin, WBC, and platelet Observations into one lab report for Dr. Shah. |
| 41 | DocumentManifest | When Ravi transfers hospitals, a DocumentManifest lists every document in his transfer package: discharge summary, lab reports, and imaging. |
| 42 | DocumentReference | Ravi's chart points to his C-CDA discharge summary file so any clinician can open it from his record. |
| 43 | EffectEvidenceSynthesis | Researchers summarize 12 studies and conclude the drug Ravi takes lowers HbA1c by 0.8% on average. |
| 44 | Encounter | Ravi attends his outpatient cardiology appointment on Tuesday; the visit itself is recorded as an Encounter. |
| 45 | Endpoint | The hospital publishes its FHIR base address, https://fhir.hospital.example/r4, as an Endpoint so Ravi's app knows where to connect. |
| 46 | EnrollmentRequest | Ravi, a new employee, requests enrollment in his company's health insurance plan. |
| 47 | EnrollmentResponse | The insurer replies that Ravi is enrolled from January 1, with member ID M-5567. |
| 48 | EpisodeOfCare | Ravi's diabetes care is tracked as one EpisodeOfCare across all his clinic visits, lab checks, and medicine reviews. |
| 49 | EventDefinition | The system defines a reusable trigger: when Ravi's potassium result exceeds 6.0, start the urgent-alert workflow. |
| 50 | Evidence | A research record stores the finding behind Ravi's care plan: daily walking reduced readmissions by 15% in heart-failure patients. |

## References

- HL7 FHIR R4 resource list: https://hl7.org/fhir/R4/resourcelist.html
- Lesson 04 deck: `Lesson_04_FHIR_R4_Deep_Concepts_All_Resources.pptx`
