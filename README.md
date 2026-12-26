# HeartBridge

A patient-facing SMART on FHIR application that helps patients
review their cardiovascular health, understand their clinical
history, prepare for medical appointments and share selected
health information with healthcare providers.

It runs as static HTML, CSS and JavaScript files on GitHub Pages
against the SMART Health IT R4 sandbox, which contains synthetic
patient records.

- App: https://aamera03.github.io/Smart-App/
- Repository: https://github.com/Aamera03/Smart-App

## Launch instructions

| Item | Value |
|---|---|
| First URL to open | https://aamera03.github.io/Smart-App/ |
| Sandbox | SMART Health IT R4 sandbox ([launch.smarthealthit.org](https://launch.smarthealthit.org/)). No separate launcher setup is required. The sandbox settings are configured in `launch.html`. |
| Launch mode | Patient standalone launch (sandbox launch type 3) |
| Settings to enter | None. The application is already configured in `launch.html` (see Requirement 3). |

### Steps

1. Open the application URL above. The HeartBridge home page
   displays **Sign in** and **Health check**.

2. Select **Sign in**. This opens `launch.html` and redirects
   the browser to the SMART Health IT sandbox.

3. On the patient login screen, select a synthetic patient
   and proceed with sign-in.

4. Review the requested permissions and approve the
   application launch.

5. The browser returns to `index.html`. A successful launch
   displays the HeartBridge dashboard with the selected
   patient's profile, health measurements, clinical history
   and a **Sign out** option.

6. Under **Cardiovascular Trends**, select Blood Pressure,
   HDL or LDL to explore historical measurements. Select
   **View measurement data** to review individual values
   and dates.

7. Expand **Clinical History** to review medical conditions,
   social and environmental factors, allergies, medication
   orders and immunizations.

8. Select **Appointment notes** to enter simulated symptoms,
   review medications and prepare questions for a clinician.
   Select **Preview appointment notes** to review, edit or
   print the appointment summary.

9. Under **My clinical summary**, choose the information
   to share and select **Preview clinical summary**.
   Expand **View FHIR document** to inspect the generated
   document Bundle.

10. Under **Share my clinical summary**, confirm consent
    using simulated patient data and select
    **Generate sharing QR code**.

11. Scan the QR code using a smartphone or select
    **Copy Health Link** and open the link in a private
    browser window to view the shared information.

12. Select **Sign out** to end the application session.

[health.html](https://aamera03.github.io/Smart-App/health.html)
confirms that GitHub Pages is serving the application.

If sign-in fails, close the tab and start again from step 1.
The available clinical information may vary depending on the
synthetic patient selected.

## Requirement 1: Working app and clear purpose

**Who it is for:** Patients who want to understand their
cardiovascular health, review their medical information and
prepare for healthcare appointments.

**Problem:** Patients may have difficulty keeping track of
their blood pressure, cholesterol results, medications and
medical history across different healthcare visits. They may
also forget important symptoms or questions during appointments
and repeatedly provide information that already exists in
their health records.

**What the user can do:**

- View patient demographics, age and medical record number (MRN).
- Review the latest height, weight, BMI, blood pressure,
  HDL and LDL cholesterol measurements.
- Explore historical cardiovascular measurements through
  interactive charts and tables.
- Review categorized clinical history, medication orders,
  allergies and immunizations.
- Review medication order dates and statuses.
- Record symptoms, medication concerns and questions for
  an upcoming appointment.
- Generate and print personalized appointment notes.
- Select which clinical information to include in a
  patient summary.
- Share the selected information through a SMART Health Link
  and QR code.

**Changes from the starter app:**

I started with a patient standalone SMART on FHIR application
that retrieved and displayed information for a selected patient.
I developed HeartBridge into a cardiovascular health and visit
preparation dashboard.

I added interactive cardiovascular charts, measurement cards,
a responsive layout, categorized clinical history, grouped
medication orders and a printable appointment preparation
feature. I also customized the sharing workflow to allow
patients to select which information they want to include
before generating a SMART Health Link and QR code.

## Requirement 2: FHIR data retrieval and use

**Sandbox:** `https://launch.smarthealthit.org/v/r4/sim/{encodedLaunchOptions}/fhir`
(FHIR R4, synthetic patient data).

The application retrieves six FHIR resource types.

| Resource | Requests (all GET) | Used for |
|---|---|---|
| Patient | `Patient/{id}` | Patient name, gender, birth date, calculated age and MRN |
| Condition | `Condition?patient={id}` | Medical conditions, social findings and care reminders |
| AllergyIntolerance | `AllergyIntolerance?patient={id}` | Recorded allergies |
| MedicationRequest | `MedicationRequest?patient={id}` | Medication names, order history, dates and statuses |
| Immunization | `Immunization?patient={id}` | Vaccination history and administration dates |
| Observation | `Observation?patient={id}&code={codes}` | Health measurements and cardiovascular trends |

**Observation codes:** The application uses LOINC codes to
request specific measurements.

| Measurement | LOINC code |
|---|---|
| Height | `8302-2` |
| Weight | `29463-7` |
| Body mass index (BMI) | `39156-5` |
| Blood pressure panel | `85354-9` |
| Systolic blood pressure | `8480-6` |
| Diastolic blood pressure | `8462-4` |
| HDL cholesterol | `2085-9` |
| Calculated LDL cholesterol | `13457-7` |

**How the resources relate:**

The Patient resource represents the selected patient.
Clinical resources reference the patient through their
`subject` or `patient` fields.

The application uses `client.patient.id` from the authorized
SMART session to retrieve the corresponding patient records.

The MRN is retrieved from `Patient.identifier` when the
identifier type code is `MR`. Blood pressure values are read
from the Observation's `component` fields or separate systolic
and diastolic observations.

**Search results and counts:**

FHIR searches return searchset Bundles containing matching
resources. The application uses `{ flat: true, pageLimit: 0 }`
to retrieve all available pages and return the resources
as arrays.

Record counts are calculated from the retrieved arrays.
Medication orders with matching descriptions are grouped
for display, while the original records are retained.

**Code:** The clinical requests and data processing functions
are located in [index.html](index.html).

| Function | Purpose |
|---|---|
| `start()` | Establishes the authorized FHIR client and loads patient information |
| `showPatient()` | Displays patient demographics |
| `getMRN()` | Retrieves the medical record number |
| `loadResults()` | Requests observations and identifies the latest measurements |
| `pressure()` | Extracts systolic and diastolic blood pressure |
| `getTrendData()` | Filters and sorts historical measurements |
| `showTrend()` | Displays interactive charts and measurement tables |
| `loadConditions()` | Retrieves condition records |
| `conditionSection()` | Categorizes recognized clinical and social findings |
| `loadAllergies()` | Retrieves allergy information |
| `loadMedications()` | Retrieves and organizes medication orders |
| `loadImmunizations()` | Retrieves and sorts vaccination records |

The retrieved resources are stored in `patientSummary` in
browser memory and reused to generate the selected clinical
summary.

## Requirement 3: SMART workflow and settings

**Library:** FHIR Client JavaScript (`fhirclient`) version 3.0.1,
loaded from [jsDelivr](https://cdn.jsdelivr.net/npm/fhirclient@3.0.1/bundle/fhir-client.js).

| Component | In this application |
|---|---|
| Launch type | Patient standalone launch. The patient selects Sign in, which opens `launch.html`. The sandbox launch type is `3`, configured in the `launchOptions` array. The application requests patient context using `launch/patient`. |
| FHIR server base URL (`iss`) | The `sandboxIss` variable is constructed using `https://launch.smarthealthit.org/v/r4/sim/{encodedLaunchOptions}/fhir`. The SMART client library uses server discovery, including the `.well-known/smart-configuration` endpoint, to identify the authorization and token endpoints. |
| Client ID | `my_web_app` identifies the public application to the authorization server. It is publicly visible and is different from a private client secret or temporary access token. The application does not embed a client secret. |
| Scopes | `launch/patient` requests patient context. `openid` requests OpenID Connect authentication, and `fhirUser` requests the authenticated user's FHIR identity. Patient-level read scopes provide access to the clinical resources listed below. |
| Redirect URI | `index.html`, resolved to `https://aamera03.github.io/Smart-App/index.html`. The browser returns here after authorization. For a registered application, this URI must match the registered redirect URI to prevent authorization codes from being delivered to an unauthorized location. |
| Starting authorization | `launch.html` calls `FHIR.oauth2.authorize()` with the client ID, scopes, redirect URI and issuer. The library performs discovery, prepares authorization state and redirects the browser to the authorization server. |
| Completing authorization | `index.html` calls `FHIR.oauth2.ready()`. The library handles the authorization response, verifies the state, exchanges the authorization code for an access token when required and returns an authorized FHIR client. The client uses the access token to make authorized FHIR requests. |

### Requested scopes

| Scope | Purpose |
|---|---|
| `launch/patient` | Establish the selected patient context |
| `openid` | Request OpenID Connect authentication |
| `fhirUser` | Request the authenticated user's FHIR identity |
| `patient/Patient.read` | Read patient demographics |
| `patient/Observation.read` | Read health measurements and laboratory results |
| `patient/Condition.read` | Read medical conditions and clinical findings |
| `patient/AllergyIntolerance.read` | Read allergy records |
| `patient/MedicationRequest.read` | Read medication orders |
| `patient/Immunization.read` | Read immunization records |

The authorization server determines the permissions granted.
These may differ from the requested scopes. If access to a
resource is denied, the application displays an error message
for the affected request.

### Authorization flow

`launch.html` → SMART configuration discovery → Patient login
and authorization → Redirect to `index.html` with an
authorization code and state → Exchange authorization code
for an access token → Authorized FHIR requests → Patient dashboard.

The application uses `FHIR.oauth2.ready()` followed by
`client.patient.read()` to retrieve the selected patient.

The remaining clinical requests use the authorized client
and patient ID.

## Requirement 4: Accurate and understandable information

- Health measurements are displayed using readable labels,
  values, units and available measurement dates.
- The latest observations are selected using
  `effectiveDateTime` or `issued`.
- Measurements are rounded for readability, and units such
  as `mm[Hg]` are displayed as `mmHg`.
- Missing measurement values display **Not recorded**.
- Loading messages appear while clinical information
  is being retrieved.
- Failed requests display plain-language error messages.
- If no matching observations are returned, the application
  displays an empty-state message.
- Missing allergy records do not establish that the
  patient has no allergies.
- A single measurement is accompanied by a message explaining
  that additional measurements are needed to establish a trend.
- Medication orders are organized by status and date.
  An active prescription does not confirm that a patient
  is currently taking the medication.
- Social and environmental findings are separated from
  medical conditions using selected SNOMED CT codes and
  terminology information.

**Limitations:**

The application displays information available in the
selected sandbox record. Cardiovascular charts depend on
available historical measurements. Blood pressure charts
require complete panels, and cholesterol charts use
compatible mg/dL measurements.

Chart spacing represents recorded visits, and the time between
visits may vary. Clinical categorization uses a limited set of
terminology rules, so some records may remain unclassified.

HeartBridge does not provide medical diagnoses or treatment
recommendations.

## Requirement 5: Responsible development

**Synthetic data:** HeartBridge connects to the SMART Health IT
R4 sandbox and is intended for synthetic patient data only.
Simulated information should also be used when completing
appointment notes.

**Secret protection:** HeartBridge is a public browser-based
application. The client ID is public, and no client secret is
required for the sandbox configuration. The FHIR client library
manages authorization and access tokens in the browser session.
Signing out clears session storage.

Passwords, access tokens, authorization codes and private
credentials must be kept out of the public repository and
recorded demonstration.

The SMART Health Link encryption key is generated in the
browser and included in the URL fragment. Generated links
and QR codes must be protected because anyone with a copy
may access the shared information.

**Patient privacy:** Appointment responses are held temporarily
in the browser. Reloading the application or signing out clears
the responses.

Sensitive sharing categories are unchecked by default.
Patients can preview their selected information before
confirming the upload. MRN, address and contact fields are
excluded from the shared patient profile. Removing demographic
information does not guarantee anonymity.

**Limitations:** The application uses read-only FHIR access
and does not create, update or delete clinical records on the
FHIR server.

Encrypted summaries are uploaded to the public demonstration
service `api.vaxx.link`. Existing links are not automatically
revoked when a new link is generated.

Production use would require additional privacy safeguards,
secure hosting, access controls, expiration and revocation
mechanisms, and formal interoperability validation.

## Requirement 6: Kill the Clipboard feature

**Applicable: Yes.**

HeartBridge supports patient-directed information sharing
through an IPS-style clinical summary, SMART Health Links
and QR codes.

### What the patient can share

- Patient name, birth date and gender.
- Blood pressure.
- HDL and LDL cholesterol.
- Height, weight and BMI.
- Medical conditions and history.
- Medication orders.
- Allergies and immunizations.
- Social and environmental information.
- Care reminders and other findings.
- Patient-entered appointment notes.

The patient can select the information relevant to their
appointment. Sensitive categories and appointment notes
are excluded by default.

For example, a patient visiting a cardiologist can select
blood pressure and cholesterol results without including
unrelated social information.

Medication review dropdown responses remain local and are
included in the printable appointment notes.

### How it works

| Step | Implementation |
|---|---|
| Retrieve | Retrieve clinical resources from the SMART Health IT sandbox |
| Assemble | `selectedBundle()` filters the selected information and `buildIpsBundle()` creates a FHIR document Bundle |
| Encrypt | `encryptSummary()` encrypts the document using AES-256-GCM through the JOSE library |
| Upload | `createHealthLink()` requests a hosting location and uploads the encrypted document |
| Share | The application creates a SMART Health Link and `drawQrCode()` generates the QR code |
| View | A compatible viewer retrieves and decrypts the selected clinical summary |

The document Bundle contains a Composition as its first
resource. The Composition organizes the selected clinical
information into sections.

The application generates a random 256-bit encryption key
and encrypts the document locally using JSON Web Encryption
(JWE).

The SMART Health Link payload contains the manifest URL,
decryption key and document label. The QR code is generated
locally using QRCode.js.

The recipient can scan the QR code or open the copied
Health Link to view the shared information.

### How it reduces repeated data entry

HeartBridge supports the goal of the CMS Kill the Clipboard
initiative by allowing patients to electronically share
existing clinical information.

This could reduce the need for patients to repeatedly recall
and manually enter their medications, medical history,
allergies and laboratory results during healthcare visits.

### Current functionality and future improvements

The application currently supports selective information
sharing, encrypted document generation, QR codes and viewing
through a compatible SMART Health Link viewer.

The summary follows an IPS-style structure but has not been
formally validated for full International Patient Summary
conformance.

Future improvements could include direct EHR integration,
expiring sharing links, link revocation and additional
patient-controlled access settings.

## Files

| File | Purpose |
|---|---|
| [launch.html](launch.html) | Starts patient standalone authorization using `FHIR.oauth2.authorize()` |
| [index.html](index.html) | OAuth redirect target and main application containing the dashboard, FHIR requests, charts, appointment preparation and sharing |
| [health.html](health.html) | Static hosting health check |
| [launch/](launch/) | Contains an additional sandbox patient launch page |
| [prompts/](prompts/) | Contains development prompt documentation for observations and UI improvements |
| [.nojekyll](.nojekyll) | Allows GitHub Pages to serve static files without Jekyll processing |
| [.gitattributes](.gitattributes) | Defines Git text-file handling settings |
| [README.md](README.md) | Application documentation and launch instructions |

## Diagrams

### SMART on FHIR authorization and data retrieval

```mermaid
sequenceDiagram
    participant P as Patient
    participant A as HeartBridge
    participant S as Authorization Server
    participant F as FHIR Sandbox

    P->>A: Open application and select Sign in
    A->>F: Discover SMART configuration
    F-->>A: Authorization and token endpoints
    A->>S: Start SMART authorization
    P->>S: Sign in and approve access
    S-->>A: Redirect with authorization code and state
    A->>S: Exchange code for access token
    S-->>A: Access token and patient context
    A->>F: Authorized FHIR requests
    F-->>A: Patient and clinical resources
    A-->>P: Display HeartBridge dashboard
```

### SMART Health Link sharing

```mermaid
sequenceDiagram
    participant P as Patient
    participant A as HeartBridge
    participant F as FHIR Sandbox
    participant H as SHL Hosting Service
    participant V as Recipient Viewer

    A->>F: Retrieve authorized clinical data
    F-->>A: Return FHIR resources
    P->>A: Select information to share
    A->>A: Assemble selected FHIR document
    A-->>P: Display summary preview
    P->>A: Confirm and generate QR code
    A->>A: Encrypt summary using AES-256-GCM
    A->>H: Request hosting location
    H-->>A: Return ID and management token
    A->>H: Upload encrypted document
    H-->>A: Confirm successful upload
    A->>A: Generate SMART Health Link
    A-->>P: Display QR code and link
    P->>V: Share QR code or link
    V->>H: Request manifest and encrypted document
    H-->>V: Return encrypted information
    V->>V: Decrypt and display clinical summary
```

## Publishing your own copy

1. Fork this repository, keeping the `.nojekyll` file.
2. Open the forked repository and navigate to **Settings → Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**.
4. Select **main** and **/(root)**, then save.
5. Wait for GitHub Pages to complete deployment.
6. Open `https://<owner>.github.io/<repository-name>/`.
7. Select **Sign in** and follow the launch instructions.
8. Update the README links to match your deployment.

No application backend, build process or package installation
is required.

## References

- [SMART App Launch](https://hl7.org/fhir/smart-app-launch/)
- [FHIR R4](https://hl7.org/fhir/R4/)
- [SMART Health IT Sandbox](https://launch.smarthealthit.org/)
- [SMART JavaScript Client](https://docs.smarthealthit.org/client-js/)
- [International Patient Summary](https://hl7.org/fhir/uv/ips/)
- [SMART Health Links](https://hl7.org/fhir/uv/smart-health-cards-and-links/links-specification.html)
- [LOINC](https://loinc.org/)
- [SNOMED International](https://www.snomed.org/)
- [Chart.js](https://www.chartjs.org/)
- [JOSE](https://github.com/panva/jose)
- [QRCode.js](https://github.com/davidshimjs/qrcodejs)

## Acknowledgments

This application was developed as part of the HL7 Break the Code
Fall 2026 program using the course starter application,
weekly learning materials and AI-assisted development tools.
