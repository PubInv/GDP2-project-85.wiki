 

**Project:** Global Patient Record Project (Public Invention)  
**Date:** October 11, 2026  
**Status:** Research-stage strategic assessment  
**Basis:** October 9 landscape report, subsequent source-checking, and reported public project documentation. Current software capabilities should be independently validated against code and tests.

## Executive Assessment

**Project 85 should position itself as an open-source, patient-authorized health-record portability and provenance system for fragmented healthcare environments—not as another electronic health record (EHR), national digital identity solution, or universal health wallet.**

The opportunity is to let patients securely make essential clinical information available to authorized clinicians across disconnected healthcare organizations, while preserving source attribution and integrity evidence.

It is **not** to invent fingerprint identification, offline data capture, verifiable credentials, or FHIR exchange from scratch. Existing efforts—including Sierra Leone's VaxTrac immunization registry, MOSIP/Inji, SMART Health Cards, WHO GDHCN, and established EHR platforms—already address portions of these needs. Their capabilities do not, by themselves, establish an integrated patient-held multi-condition record service for the intended workflow.

**Proposed positioning:** *The portable trust layer between patients and disconnected healthcare systems.*

## 1. Current Position and Evidence Level

Public project descriptions have reported:

- A dual-unlock research concept combining a synthetic patient factor and clinician private key.
- Encrypted record fragments and provenance checks using signatures, hashes, MACs, or parent links.
- Append-oriented history with concurrent-update considerations.
- FHIR-shaped records covering allergies, conditions, immunizations, medications, and observations.
- Local browser/API demonstrations and pluggable storage backends.

These are **reported prototype capabilities, not verified production guarantees**. A synthetic patient token must not be confused with clinically validated fingerprint capture or matching. The prototype should not be described as fully patient-side, fully offline, or deployed across multiple clinics without corresponding tests.

| Capability | Strategic assessment | Evidence gap |
|---|---|---|
| Authorization and provenance | Promising research core | Code review, adversarial tests, key lifecycle |
| Developer-facing demonstration | Useful starting asset | Reproducible end-to-end test results |
| Clinical interoperability | Incomplete | Profile validation and external EHR integration |
| Multi-clinic synchronization | Future work | Reconciliation under offline/concurrent edits |
| Operational readiness | Research stage | Clinical safety, governance, field usability, approvals |

## 2. Problem Definition

The unmet problem to validate is **not simply the absence of digital health data**. It is that information is fragmented across providers, custodians, and systems. A patient arriving at another clinic may be unable to bring a trustworthy and clinically useful summary when the original facility is unreachable.

### Target scenario

1. Clinic A records a patient's allergy, medication, or vaccination information.
2. The record is represented in a defined clinical data format, with source attribution and integrity evidence.
3. The patient holds a secure record or access mechanism.
4. At Clinic B, an authorized clinician requests access with appropriate patient authorization.
5. The clinician views a current, understandable summary and can inspect provenance or conflicting entries.
6. Changes are recorded and, where supported, reconciled with authorized systems when connectivity returns.

Potential benefits include continuity of care, less manual reconstruction of histories, and transparent provenance. These remain **hypotheses until tested in clinical workflows**.

## 3. Landscape and Positioning

| Ecosystem | Primary purpose | Project 85 relationship |
|---|---|---|
| OpenMRS | Facility-based EHR | Candidate clinical source or integration target |
| DHIS2 / eCBDS | Health information and surveillance | Integrate only if case-level access is lawful and clinically relevant |
| VaxTrac and other immunization registries | Immunization tracking, including offline workflows | Prior art, lessons, and possibly integration |
| MOSIP / Inji | Digital identity and verifiable credentials | Evaluate for credential issuance, presentation, and verification |
| SMART Health Cards / DIVOC | Signed portable health credentials | Reuse certificate patterns where appropriate |
| WHO GDHCN | Trust network for recognized health documents | Potential future alignment, subject to issuer and trust rules |
| HL7 FHIR | Structured clinical data exchange | Primary interoperable data model to profile and validate |

**Important caveats:** WHO GDHCN is not the issuer of all health records, and adopting signatures does not imply international recognition. SMART Health Cards should not be described as a WHO-owned standard. Existing digital registries in Sierra Leone mean Project 85 must demonstrate operational differentiation rather than claim that all offline identification or cross-facility exchange is new.

**Differentiator to test:** Patient-authorized disclosure of multi-condition clinical information with verifiable provenance, available across facilities without requiring a shared EHR vendor.

## 4. Build vs. Integrate

### Build: The distinctive Project 85 contribution

1. **Patient-authorized clinician access:** Clarify the dual-authorization model, alternative authentication methods, consent and delegated/emergency access.
2. **Provenance and amendment history:** Maintain source attribution and tamper-evident changes, including corrections and superseding entries.
3. **Offline operation and reconciliation:** Define when records can be read or modified offline; design deterministic reconciliation and conflict alerts.
4. **Credential and device recovery:** Address lost devices, unavailable patients, revoked keys, and unreachable issuers without unsafe silent bypasses.
5. **Patient and clinician usability:** Make clinical summaries fast to read and authorization feasible without depending on specialist technology skills.

### Integrate: Established systems and standards

1. **HL7 FHIR:** Select a versioned baseline and validate relevant resources and profiles.
2. **International Patient Summary (IPS):** Evaluate it as the model for concise transferable clinical content.
3. **Verifiable credentials:** Evaluate W3C VC / OpenID-based presentation and Inji where they solve actual issuer-verifier requirements.
4. **Clinical data sources:** Test one FHIR-enabled environment or OpenMRS adapter before widening support.
5. **Terminology:** Reuse recognized codes and mappings rather than inventing diagnosis, vaccine, allergy, or medication vocabularies.
6. **Public trust services:** Evaluate GDHCN only for supported trust domains and issuer requirements; do not assume automatic acceptance.

### Recommended two-layer record architecture

**Clinical summary:** Current allergies, relevant medications, conditions, vaccinations, and selected observations, optimized for point-of-care decisions.

**Provenance history:** Signed or otherwise authenticated source events, amendments, origins, timestamps, and integrity evidence, optimized for audit and dispute resolution.

The summary must distinguish *verified source*, *clinician-entered observation*, and *patient-reported information*. Cryptographic integrity does not prove clinical truth.

## 5. First Use Case and Geographic Scope

**Recommended initial use case:** Cross-clinic continuity of care focused on allergies, medications, and vaccinations.

This is narrow enough to test without operating an entire national EHR. Two independent simulated clinics can demonstrate a meaningful record handoff and source verification.

Secondary use cases to evaluate later:

- Disaster-displaced patients needing essential records.
- Cross-border verification of selected credentials.
- Broader longitudinal medical histories.

**Sierra Leone is a candidate context, not yet a confirmed deployment location.** Validate current digital infrastructure, implementation partners, consent/governance, clinical requirements, hosting constraints, and Ministry of Health expectations before choosing a country-specific pilot.

## 6. Phased Development Roadmap

Timings are **illustrative**, dependent on the engineering team's capacity.

### Phase 1 — Consolidate the proof of concept (Weeks 1–4)

- Review source code, dependencies, existing tests, and architecture.
- Describe the actual patient-factor and clinician-key flows.
- Document a threat model and record lifecycle.
- Validate the chosen FHIR data structures and test error handling.
- Establish a fully reproducible synthetic demonstration.

**Exit gate:** The team can reproduce permitted access, rejected access, tamper detection, and traceable records under a documented configuration.

### Phase 2 — Two-clinic interoperability (Weeks 5–10)

- Connect two independent synthetic clinic environments.
- Import or create FHIR-compatible entries at Clinic A.
- Produce a concise patient summary and portable access mechanism.
- Demonstrate authorized access and provenance verification at Clinic B.
- Test amendments and source conflicts.

**Exit gate:** Clinic B retrieves and interprets essential information from Clinic A without using a shared patient-name search or a common operational database.

### Phase 3 — Disconnected operation and security (Weeks 11–16)

- Define and test offline read capability.
- Test connectivity loss during updates.
- Introduce concurrent edits and reconciliation rules.
- Test revoked clinician keys, lost patient access, and absent issuers.
- Document what cannot safely be done offline.

**Exit gate:** Supported offline scenarios and failures have explicit, audited outcomes; conflicting records are never silently merged into misleading clinical information.

### Phase 4 — Workflow and operational validation (Weeks 17–24)

- Review prototypes with clinicians and patient representatives.
- Identify a potential clinical or implementation partner.
- Refine user-facing summaries, accessibility, and consent flows.
- Document governance, hosting, incident handling, and maintenance responsibility.
- Decide whether to move toward a supervised pilot.

**Exit gate:** A documented workflow, partner requirements, accountable operator, and evidence-based go/no-go decision. No real patient-data pilot before appropriate approval and safeguards.

## 7. Risks and Mitigations

| Risk | Why it matters | Mitigation |
|---|---|---|
| Patient recovery or lost access | A strong security design can inadvertently block care | Multiple recovery paths, authorization policy, and tested exceptions |
| Clinician credential governance | A signature only helps if the signer and authority are trustworthy | Trusted issuer model, revocation, expiry, logging, governance owner |
| Clinical data inaccuracy | Untampered data can still be wrong or outdated | Visible source, date, amendments, uncertainty, clinician review |
| Interoperability mismatch | FHIR-shaped JSON is not necessarily interoperable | Profiles, conformance tests, terminology mapping |
| Biometric failures and exclusion | Some patients cannot or should not rely on fingerprints | Alternative patient factors and accessibility testing |
| Offline conflicts | Concurrent clinical changes can diverge | Event-based reconciliation, explicit conflict detection, no silent overwrite |
| Privacy and device compromise | Patient-carried data can be exposed | Encryption, data minimization, threat modeling, device-loss response |
| Lack of institutional ownership | Technically sound pilots can stop when funding ends | Secure operational sponsor, funding model, maintenance and support plan |
| Deployment approvals | Research prototype cannot simply become a clinical system | Local governance review, legal and clinical-safety pathway |

**Highest strategic risk:** Building technology that no healthcare institution can sustainably operate, govern, procure, or maintain.

## 8. Sustainability and Partnerships

Project 85 should be pursued as **open-source public-health infrastructure**, not a standalone consumer app that relies on patients independently discovering it.

| Stakeholder | Main need | Design implication |
|---|---|---|
| Patients | Privacy, control, continuity | Simple and accessible consent and recovery |
| Clinicians | Timely trustworthy information | Fast summary and clear provenance |
| Clinics and hospitals | Workflow fit | Integration instead of EHR replacement |
| Health authorities | Accountability and compliance | Clear governance, standards and auditability |
| NGOs and humanitarian organizations | Low-connectivity resilience | Offline use and practical deployment support |
| Funders | Outcomes and sustainability | Measurable value, local ownership and upkeep |

**Near-term partnerships:** Recruit one **technical integration partner** and one **clinical workflow partner**. Treat MOSIP, WHO, and open-source EHR communities as ecosystems to engage, not already committed collaborators.

## 9. Proposed Success Metrics

These are **engineering acceptance targets for synthetic testing**, not clinical safety or regulatory thresholds.

| Metric | Initial acceptance criterion |
|---|---|
| Authorized access | 100% of predefined positive test cases pass |
| Unauthorized access | 100% of predefined negative test cases are denied |
| Tamper detection | All intentional alterations in test fixtures are detected |
| Record representation | All required sample fields map correctly to chosen profiles |
| Two-clinic exchange | Two independent simulated environments exchange and verify a record |
| Offline access | Explicit supported read scenario completes without a network |
| Conflict management | All predefined conflicts yield deterministic, auditable results |
| Usability | At least five clinician workflow reviews, with findings recorded |

Follow engineering metrics with operational measures: time to obtain essential information, correctness of clinician interpretation, access failures, recovery burden, and deployment/support costs.

## 10. Decisions Required at the Next Project Meeting

1. **First use case:** Adopt cross-clinic continuity of care, or select a better-evidenced alternative.
2. **Patient-carried mechanism:** Encrypted local record, portable access token with remote retrieval, or hybrid model.
3. **Initial integration:** FHIR test server, OpenMRS test environment, or credential-wallet infrastructure.
4. **Authorization roadmap:** Continue synthetic dual-unlock research while defining multiple patient factors, recovery and consent.
5. **Next milestone:** Prioritize two-clinic synthetic demonstration over broad UI or platform expansion.
6. **Ownership:** Assign leads for security, interoperability, clinical content, patient UX, and operational partnerships.

### Recommended initial choices

- Cross-clinic continuity of care.
- A **hybrid access architecture**, to be confirmed through threat modeling and offline testing.
- A **FHIR-compatible clinical test server** first.
- Multiple patient-factor options and recovery mechanisms as explicit design requirements.
- **Two-clinic synthetic end-to-end demonstration** as the next funded or scheduled milestone.

## 11. Final Recommendation

**Mission statement:**

> Enable patients to securely authorize access to essential medical information across disconnected healthcare environments, while preserving record provenance, clinical history, and interoperability with existing health information systems.

Project 85 should move forward, with a deliberately narrow scope: demonstrate that essential patient information created by one healthcare provider can be made available to another, with reliable authorization, clinically usable presentation, and verifiable provenance, without requiring the two providers to replace their existing systems.

**Primary validation question:**

> If a patient receives care at Clinic A and visits Clinic B tomorrow—with limited connectivity and no shared clinical database—can the second clinician securely obtain, understand, and assess the provenance of the essential information necessary for care?

If the answer can be demonstrated under realistic constraints, Project 85 will have identified a focused contribution. If not, the failure modes should guide redesign before any larger deployment commitment.

## References and Verification Notes

- Project 85 repository: https://github.com/PubInv/GDP2-project-85
- WHO Global Digital Health Certification Network: https://www.who.int/initiatives/global-digital-health-certification-network
- WHO SMART Trust implementation guide: https://smart.who.int/trust/
- MOSIP / Inji: https://www.mosip.io/inji
- Sierra Leone VaxTrac evaluation: https://pmc.ncbi.nlm.nih.gov/articles/PMC10869104/
- HL7 FHIR R4: https://hl7.org/fhir/R4/
- International Patient Summary: https://build.fhir.org/ig/HL7/fhir-ips/

**Evidence note:** This document synthesizes the previously discussed source audit and public descriptions. It is a strategic proposal, not a claim of completed code audit, verified clinical deployment, formal security certification, or regulatory approval.
