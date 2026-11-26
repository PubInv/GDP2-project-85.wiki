# Global Patient Tracking

## Medical histories should follow people, not institutions.

**Public Invention | Open Source Healthcare | Project #85 | November 2026**

## The vision

Imagine having access to your essential medical history wherever life takes you, without having to depend on the hospital or country where your records were first created.

Global Patient Tracking is an open-source project exploring a secure way for people to carry a reliable medical history throughout their lives and share it with authorized healthcare professionals. The project focuses on medical records, not tracking people’s physical locations.

## 1. The problem

Our medical information is often scattered across hospitals, clinics and different countries. When we visit a new doctor, move abroad or need urgent care away from home, important details may be unavailable. People may have to repeat their medical history, request old documents or undergo additional tests.

## 2. What we are proposing

A portable electronic health record that brings essential medical information together in a protected, verifiable history. The goal is to let patients and authorized clinicians access relevant information across healthcare settings, while protecting it from unauthorized access and changes.

## 3. Who could benefit?

- **Everyday healthcare:** People who receive treatment from several doctors or manage long-term medical conditions.
- **Travel and relocation:** Tourists, business travelers, international students, expatriates and anyone moving between countries.
- **Humanitarian healthcare:** People affected by conflict, forced displacement or disrupted healthcare services.

## 4. A shared, protected medical history

The prototype uses two digital keys: one linked to the patient and one held by an authorized clinician. Both are needed to open the medical record. This approach aims to protect privacy while allowing healthcare professionals to retrieve information and add new entries.

- **Medical history:** The record can include allergies, conditions, medications, vaccinations and clinical observations.
- **Protection and verification:** Information is encrypted (made unreadable without the right credentials). The system checks who added an entry and whether the stored history has been altered.
- **Storage:** The prototype can use different storage options instead of depending on a single storage provider.

 <img width="631" height="561" alt="ChatGPT Image Nov 26, 2026 at 07_36_51 PM" src="https://github.com/user-attachments/assets/368969e5-ff28-4b6d-b69d-38ec74733129" />

*Figure 1. Simplified system architecture. The prototype uses a simulated patient credential rather than real fingerprint authentication.*

## 5. Existing solutions and next steps

### 5.1 Where we fit

Existing tools already help clinicians manage records and patients carry health information. Global Patient Tracking aims to complement these systems, with a particular focus on shared access, secure storage and a history whose integrity can be checked.

| Existing solutions | What they do and how we could connect |
| --- | --- |
| **Hospital systems:** Open Hospital, CARE, OpenMRS | Manage clinical records and healthcare workflows. Future connections could let patients carry selected records between facilities. |
| **Personal health records:** Apple Health, CommonHealth, HealthWallet.me | Help people collect or share their own information. Global Patient Tracking explores records that require both keys to open and can be checked for unauthorized changes. |
| **Cross-border exchange:** MyHealth@EU, International Patient Summary | Support the sharing of essential medical information across healthcare systems. The project could build on these approaches. |

### 5.2 What we have today

An early working prototype lets users create fictional records, add new entries and retrieve the protected history through a web browser. It is not yet intended for real patients. Connections with other healthcare systems have not been implemented or tested.

### 5.3 Work in progress

The next priorities are reliable patient identification, ways to recover lost access, privacy and safety reviews, connections with existing healthcare platforms, and operation when internet access is unreliable. Real-world testing will require appropriate approvals.

### 5.4 Expected impact

If successfully developed and adopted, the project could help people maintain continuity of care, give clinicians better access to essential information, and reduce unnecessary duplication of medical histories and tests. These are intended benefits, not measured results.

## Learn more

**Open-source project:** [Public Invention / Global Patient Tracking](https://github.com/PubInv/GDP2-project-85) Affero GPL (AGPL)

**Related projects:**

- [Open Hospital](https://www.open-hospital.org/)
- [CARE](https://docs.ohc.network/)
- [OpenMRS](https://rest.openmrs.org/)
- [Apple Health](https://support.apple.com/en-mide/guide/iphone/iph2b3a37ddd/26/ios/26)
- [CommonHealth](https://www.commonhealth.org/smart-health-cards)
- [HealthWallet.me](https://github.com/LifeValue/HealthWallet.me/)
- [MyHealth@EU](https://health.ec.europa.eu/ehealth-digital-health-and-care/digital-health-and-care/electronic-cross-border-health-services_en)
- [International Patient Summary](https://hl7.org/fhir/uv/ips/2.0.1/en/index.html)
