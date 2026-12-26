# HeartBridge

[Open HeartBridge](https://aamera03.github.io/Smart-App/) · [Source code](https://github.com/Aamera03/Smart-App) · [Hosting check](https://aamera03.github.io/Smart-App/health.html)

HeartBridge is a patient-facing SMART on FHIR R4 app for cardiovascular health and visit preparation. Patients can review blood pressure and cholesterol trends, prepare questions for a clinician, and choose which records to share through a SMART Health Link or QR code.

> **Educational prototype. Use synthetic sandbox data only**, including in free-text fields. HeartBridge is unsuitable for clinical decisions or real patient records.

## Launch the app

1. Open [HeartBridge](https://aamera03.github.io/Smart-App/) in a current browser with JavaScript enabled. No installation, GitHub account or local server is needed.
2. Select **Sign in**. In the SMART Health IT R4 sandbox, choose a simulated patient and approve the requested read access if prompted.
3. When HeartBridge reopens, check the patient profile and wait for the results and clinical history to load. The medical record number appears when a suitable identifier is available.
4. Select **Sign out** when finished. To compare records, sign in again and choose another simulated patient.

## Try a cardiology visit

Imagine a patient who wants to discuss changes in blood pressure and is unsure whether one prescription is still current.

1. **Review the measurements.** Under **Cardiovascular Trends**, switch between Blood Pressure, HDL and LDL. Open **View measurement data** for exact dates. Points are spaced by visit, so time intervals vary. A single result cannot establish a trend.
2. **Check orders.** Open **Clinical history → Medication orders**. Expand **More orders** when available. An active prescription alone cannot establish whether the patient takes the medicine.
3. **Prepare questions.** Open **Appointment notes**. Enter “How has my blood pressure changed?” Under **Review my medications**, mark one medicine **Unsure**. Choose **Preview appointment notes** to see the response alongside recent measurements. Use **Edit answers** or **Print or save PDF**. Reloading or signing out clears the form.
4. **Preview a focused summary.** Under **My clinical summary**, select only blood pressure and HDL. Click **Preview clinical summary**, review the counts and expand **View FHIR document**. Check that the selected measurements appear together in one Results section and that medication orders are absent. This preview stays in the browser.

### Optional sharing test

Only proceed if you agree to upload an encrypted synthetic summary to a public demo service.

1. Review the preview. Every available date for a selected measurement is included. Social history, care reminders, unclassified findings and appointment notes start unchecked.
2. Under **Share my clinical summary**, confirm the simulated-data checkbox and click **Generate sharing QR code**.
3. Scan privately with a second device or open the copied link in a private browser window. Compare the viewer’s results with the preview. The viewer may display systolic and diastolic values separately.
4. Change a selection and preview again to create a different summary. **Existing links remain usable independently.** Hiding the QR code, signing out or generating a new link does not revoke an earlier link.

**Keep links and QR codes private.** They contain the decryption key. Anyone with a copy may access the summary. Cover both in public recordings. The shared profile omits MRN, address and contact fields. Omitting demographics does not ensure anonymity. Selecting appointment notes includes typed text, medication concerns and symptoms. Medication dropdown answers appear only in the appointment preview and printout.

## Changes to the starter app

| Patient need | HeartBridge design |
| --- | --- |
| Compare results across visits | Six measurement cards, interactive charts and a dated table reuse the same observations. |
| Navigate long histories | Expandable groups separate recognized medical, social and reminder codes. Unclassified records remain accessible. Repeated medication descriptions expand into dated orders. |
| Remember questions during a visit | A printable worksheet separates patient responses from clinical measurements. |
| Share a focused summary | Category controls, a preview and fresh consent let patients review each snapshot before upload. |

The sharing workflow illustrates the CMS *Kill the Clipboard* goal of reducing repeated manual entry. HeartBridge does not import records into a provider’s EHR.

## How the code works

- [launch.html](launch.html) starts a standalone patient launch using `FHIR.oauth2.authorize()`. The sandbox issuer, public client ID, scopes and redirect to `index.html` are configured here.
- [index.html](index.html) resumes authorization with `FHIR.oauth2.ready()`, calls `client.patient.read()` and scopes searches to the authorized patient. It reads Patient, Observation, Condition, AllergyIntolerance, MedicationRequest and Immunization. It never writes to the FHIR server.
- `loadResults()` searches for height (8302-2), weight (29463-7), BMI (39156-5), blood pressure (85354-9, 8480-6, 8462-4), HDL (2085-9) and calculated LDL (13457-7). Blood pressure trends require complete panels. Cholesterol charts use mg/dL. Condition grouping uses a limited set of SNOMED CT codes and terminology labels.
- `selectedBundle()` and `buildIpsBundle()` assemble an IPS-style FHIR document with a Composition first. The document is selective and has not been validated for full [International Patient Summary](https://hl7.org/fhir/uv/ips/) conformance.
- `encryptSummary()` uses JOSE and AES-256-GCM in the browser. `createHealthLink()` sends the encrypted file to [the public demo service](https://api.vaxx.link), then builds a [SMART Health Link](https://hl7.org/fhir/uv/smart-health-cards-and-links/links-specification.html) with a manifest URL and key. QRCode.js encodes the [viewer](https://viewer.tcpdev.org/) link locally.

## Troubleshooting and deployment

- If sign-in fails, retry [the standalone launch](https://aamera03.github.io/Smart-App/launch.html). The [health check](https://aamera03.github.io/Smart-App/health.html) verifies static hosting only.
- If a category fails to load, retry sign-in or exclude that category before previewing. Missing sandbox data varies by patient.
- If sharing fails, try **Developer & security tools → Test Encryption**. This tests encryption locally. Upload and viewing depend on separate external services.
- To publish a fork, keep the HTML files and `.nojekyll` at the repository root. In **Settings → Pages**, deploy from **main** and **/(root)**. Open the Pages URL for your fork. No build step or application backend is required.

Built from the HL7 course starter app using [SMART App Launch](https://hl7.org/fhir/smart-app-launch/app-launch.html), the SMART Health IT sandbox, FHIR Client JS, Chart.js, JOSE and QRCode.js.
