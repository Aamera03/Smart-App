# HeartBridge

### Cardiovascular Health and Visit Preparation Dashboard

HeartBridge helps patients understand their cardiovascular health,
review their medical history, prepare for healthcare appointments
and share selected health information with healthcare providers.

The application runs in a web browser using HTML, CSS and
JavaScript. It is hosted on GitHub Pages and connects to the
SMART Health IT FHIR R4 sandbox.

The sandbox contains synthetic patient records used for
educational and development purposes.

## Project Links

- [Live Application](https://aamera03.github.io/Smart-App/)
- [GitHub Repository](https://github.com/Aamera03/Smart-App)
- [Health Check](https://aamera03.github.io/Smart-App/health.html)

## Launch Instructions

| Setting | Details |
|---|---|
| URL to open | https://aamera03.github.io/Smart-App/ |
| Sandbox | [SMART Health IT](https://launch.smarthealthit.org/) |
| FHIR version | R4 |
| Launch mode | Patient Standalone |
| Client ID | `my_web_app` |
| Settings to enter | None. Already configured in the application. |
| Installation | No installation required |

### Steps

1. Open the [HeartBridge application](https://aamera03.github.io/Smart-App/).
2. Click **Sign in**.
3. Select a synthetic patient from the SMART Health IT sandbox.
4. Review and approve the requested permissions.
5. Wait for the browser to return to HeartBridge.
6. Explore the patient dashboard and available clinical information.
7. Click **Sign out** when finished.

### Expected Result

After successful authorization, the application displays the
selected patient's profile, health measurements, cardiovascular
trends and available clinical history.

The information displayed depends on the selected patient's
available records.

---

## Requirement 1: Working App and Clear Purpose

### Who is it for?

HeartBridge is designed for patients who want to understand their
cardiovascular health and prepare for appointments with their
healthcare providers.

### What problem does it address?

Patients may have difficulty remembering their medical history,
medications, previous test results and questions during healthcare
appointments.

HeartBridge brings this information together in one place and
helps patients prepare for more informed conversations with
their healthcare providers.

### What can the user do?

- View personal demographics and medical record number (MRN).
- Review height, weight, BMI, blood pressure and cholesterol.
- Explore historical cardiovascular measurements.
- Review medical conditions, allergies and immunizations.
- Review medication orders and their recorded status.
- Document symptoms, concerns and appointment questions.
- Generate and print personalized appointment notes.
- Select clinical information to share through a QR code.

### Changes from the Starter App

| Feature added or improved | Purpose |
|---|---|
| HeartBridge branding | Create a cardiovascular-focused application |
| Health measurement cards | Make important results easier to locate |
| Interactive trend charts | Compare measurements across visits |
| Measurement tables | Provide accessible numerical information |
| Categorized clinical history | Separate medical conditions from social findings |
| Grouped medication orders | Reduce repeated information |
| Appointment preparation | Help patients organize concerns before visits |
| Selective sharing | Give patients control over shared information |
| Responsive design | Improve the experience on mobile devices |

---

## Requirement 2: FHIR Data Retrieval and Use

### Sandbox

HeartBridge retrieves synthetic patient data from the
[SMART Health IT R4 Sandbox](https://launch.smarthealthit.org/).

The application retrieves six FHIR resource types using
read-only requests.

### FHIR Resources and Requests

| FHIR Resource | Request | Used for |
|---|---|---|
| Patient | `GET Patient/{id}` | Name, gender, birth date and MRN |
| Observation | `GET Observation?patient={id}&code={codes}` | Health measurements and cardiovascular trends |
| Condition | `GET Condition?patient={id}` | Medical conditions and clinical findings |
| AllergyIntolerance | `GET AllergyIntolerance?patient={id}` | Recorded allergies |
| MedicationRequest | `GET MedicationRequest?patient={id}` | Medication orders, dates and status |
| Immunization | `GET Immunization?patient={id}` | Vaccination history |

All clinical data retrieval requests listed above use GET.

### How the Resources Relate

The Patient resource represents the selected patient.

Other clinical resources are associated with that patient through
FHIR references such as `subject` and `patient`.

HeartBridge uses the authorized patient's ID to request the
corresponding clinical records.

### How the Data Is Retrieved

The application retrieves the selected patient using:

```javascript
const patient = await client.patient.read();
```

The patient's ID is obtained dynamically using:

```javascript
const patientId = client.patient.id;
```

For example, medical conditions are retrieved using:

```javascript
const conditions = await client.request(
  "Condition?patient=" + encodeURIComponent(patientId),
  { flat: true, pageLimit: 0 }
);
```

- `flat: true` returns the resources as a list.
- `pageLimit: 0` retrieves all available result pages.
- `client.patient.id` identifies the selected patient.

FHIR search results are normally returned in a searchset Bundle.
The FHIR client library simplifies these results into arrays for
processing and display.

### LOINC Codes Used

HeartBridge uses standardized LOINC codes to identify observations.

| Measurement | LOINC Code |
|---|---|
| Height | `8302-2` |
| Weight | `29463-7` |
| Body Mass Index (BMI) | `39156-5` |
| Blood pressure panel | `85354-9` |
| Systolic blood pressure | `8480-6` |
| Diastolic blood pressure | `8462-4` |
| HDL cholesterol | `2085-9` |
| Calculated LDL cholesterol | `13457-7` |

### How the Application Uses the Data

- Displays the latest available measurements.
- Uses historical observations to generate charts.
- Groups repeated medication orders.
- Displays record counts and medication order history.
- Organizes selected conditions using SNOMED CT codes.
- Sorts immunizations from newest to oldest.
- Uses retrieved resources to create a patient summary.

The original clinical resources are retained in browser memory
for summary generation.

---

## Requirement 3: SMART Workflow and Settings

### Library

HeartBridge uses the SMART on FHIR JavaScript Client Library
(fhirclient version 3.0.1).

- [SMART FHIR Client Documentation](https://docs.smarthealthit.org/client-js/)
- [FHIR Client Library](https://cdn.jsdelivr.net/npm/fhirclient@3.0.1/bundle/fhir-client.js)

### SMART Configuration

| Component | Implementation in HeartBridge |
|---|---|
| Launch type | Patient Standalone |
| FHIR server | SMART Health IT R4 Sandbox |
| Issuer (`iss`) | Dynamically constructed using `sandboxIss` |
| Client ID | `my_web_app` |
| Authorization | OAuth 2.0 authorization code flow |
| Redirect URI | `index.html` |
| Starting authorization | `FHIR.oauth2.authorize()` |
| Completing authorization | `FHIR.oauth2.ready()` |
| Patient context | `client.patient.id` |

### Launch Type

HeartBridge uses a standalone patient launch.

The patient opens the application independently through GitHub
Pages. The number `3` in the sandbox launch options specifies
a patient standalone launch.

The patient context is established during sandbox authorization.

### FHIR Server and Issuer

The issuer identifies the FHIR server that the application
connects to.

The application constructs its issuer using the following
sandbox address and encoded launch options:

`https://launch.smarthealthit.org/v/r4/sim/`

The resulting FHIR server URL is stored in `sandboxIss`.

The SMART client library discovers the authorization and token
endpoints using the server's SMART configuration.

### Client ID

The application uses the public client ID `my_web_app`.

The client ID identifies the application. A client secret is a
private credential, while an access token is used to authorize
requests after successful authorization.

HeartBridge is a public browser-based application and does not
embed a client secret.

### Scopes

The application requests the following scopes.

| Scope | Purpose |
|---|---|
| `launch/patient` | Request patient launch context |
| `openid` | Request OpenID Connect authentication |
| `fhirUser` | Request the authenticated user's FHIR identity |
| `patient/Patient.read` | Read patient demographics |
| `patient/Observation.read` | Read clinical measurements |
| `patient/Condition.read` | Read medical conditions |
| `patient/AllergyIntolerance.read` | Read allergy records |
| `patient/MedicationRequest.read` | Read medication orders |
| `patient/Immunization.read` | Read immunization records |

The authorization server determines which permissions are
granted. Granted scopes may differ from the requested scopes.

### Redirect URI

The application redirects to:

`https://aamera03.github.io/Smart-App/index.html`

This is where the browser returns after authorization.

For a registered SMART application, the redirect URI must match
the URI configured with the authorization server.

### Starting Authorization

File: [launch.html](launch.html)

The application starts authorization using:

```javascript
FHIR.oauth2.authorize({
  clientId: "my_web_app",
  scope: "launch/patient openid fhirUser patient/Patient.read patient/Observation.read patient/Condition.read patient/AllergyIntolerance.read patient/MedicationRequest.read patient/Immunization.read",
  redirectUri: "index.html",
  iss: sandboxIss
});
```

This directs the browser to the authorization server, where
the patient signs in and approves access.

### Completing Authorization

File: [index.html](index.html)

```javascript
client = await FHIR.oauth2.ready();
```

After successful authorization, the browser returns to the
application with an authorization code.

The SMART client library handles the authorization response
and exchanges the authorization code for an access token.

The authorized client then uses the access token to make
FHIR requests for the selected patient.

### SMART Authorization Flow

```mermaid
sequenceDiagram
    participant P as Patient
    participant A as HeartBridge
    participant S as Authorization Server
    participant F as FHIR Server

    P->>A: Open app and click Sign in
    A->>F: Discover SMART configuration
    F-->>A: Authorization and token endpoints
    A->>S: Start authorization
    P->>S: Sign in and approve access
    S-->>A: Redirect with authorization code
    A->>S: Exchange code for access token
    S-->>A: Access token and patient context
    A->>F: Authorized FHIR requests
    F-->>A: Patient and clinical resources
    A-->>P: Display dashboard
```

---

## Requirement 4: Accurate and Understandable Information

HeartBridge presents clinical information using patient-friendly
labels, measurement cards, interactive charts, tables and
expandable sections.

Measurement values include their units and available dates.

### Handling Missing Data and Errors

| Situation | Application behaviour |
|---|---|
| Data is loading | Displays a loading message |
| Missing measurement | Displays Not recorded |
| Missing MRN | Displays Not recorded |
| No matching observations | Displays an empty-state message |
| No allergy records | Displays No allergies recorded |
| Failed clinical request | Displays an error message |
| Missing medication name | Groups orders with unavailable names |
| One historical measurement | Explains that more data is required for a trend |
| Failed authorization | Displays a sign-in message or error |

### Data Limitations

- Missing allergy information does not establish that a patient
  has no allergies.
- An active medication order does not confirm current medication use.
- Historical measurements depend on available patient records.
- Chart spacing represents visit order rather than exact elapsed time.
- Blood pressure trends require complete blood pressure panels.
- Cholesterol charts use compatible mg/dL measurements.
- Clinical categorization uses a limited set of terminology rules.
- The shared summary contains selected clinical information and
  may not represent the complete medical record.

HeartBridge does not provide diagnoses or treatment recommendations.

---

## Requirement 5: Responsible Development

### Synthetic Data

HeartBridge uses synthetic patient records from the SMART Health
IT sandbox.

Only simulated information should be entered into appointment
notes or used during demonstrations.

### Secret Protection

- The application uses a public client ID.
- No client secret is embedded in the application.
- Authorization and access-token handling are managed by the
  SMART client library.
- Passwords, access tokens and private credentials must remain
  outside the public repository.
- Generated SMART Health Links and QR codes must be protected
  because they contain access information.

### Privacy

- The application requests read-only access to FHIR resources.
- Original patient records are not modified.
- Appointment responses are temporarily held in the browser.
- Reloading the application or signing out clears appointment answers.
- Sensitive sharing categories are unchecked by default.
- Patients can preview selected information before sharing.
- The patient must confirm consent before uploading a summary.
- MRN, address and contact fields are excluded from the shared profile.

### Implementation Limitations

HeartBridge is an educational prototype.

The application uses a public demonstration hosting service
for encrypted health information sharing.

Anyone who obtains a generated Health Link may access the
shared summary. Hiding the QR code or creating another link
does not revoke previous links.

The application is not intended for real patient data or
clinical decision-making.

Production use would require additional security controls,
access management, privacy safeguards and interoperability
validation.

---

## Requirement 6: Kill the Clipboard Feature

**Applicable: Yes**

HeartBridge supports patient-directed information sharing
through an IPS-style patient summary, SMART Health Links
and QR codes.

### Purpose

Patients are often required to repeatedly provide their medical
history, medications and other health information during
healthcare visits.

This feature demonstrates how existing electronic health
information can be shared with healthcare providers to reduce
repetitive paperwork and manual data entry.

### Information Available for Sharing

- Patient demographics
- Blood pressure
- HDL and LDL cholesterol
- Height, weight and BMI
- Medical conditions
- Medication orders
- Allergies
- Immunizations
- Social and environmental information
- Care reminders
- Other clinical findings
- Patient-entered appointment notes

Patients can choose which categories to include.

Social information, care reminders, other findings and
appointment notes are excluded by default.

Medication review dropdown responses remain local.

### How to Create a SMART Health Link

1. Sign in and select a synthetic patient.
2. Navigate to **My clinical summary**.
3. Select the information to share.
4. Click **Preview clinical summary**.
5. Review the selected information and resource counts.
6. Confirm the simulated-data consent checkbox.
7. Click **Generate sharing QR code**.
8. Scan the QR code or open the copied Health Link.
9. Review the shared information in the receiving viewer.

### How the Sharing Process Works

| Step | Description |
|---|---|
| Retrieve | Retrieve patient information from the FHIR sandbox |
| Assemble | Organize selected resources into a FHIR document Bundle |
| Encrypt | Encrypt the document using AES-256-GCM |
| Upload | Upload the encrypted document to the demonstration hosting service |
| Share | Generate a SMART Health Link and QR code |
| View | Retrieve and decrypt the document using a compatible viewer |

The FHIR document contains a Composition that organizes the
selected clinical information into sections.

The application uses the JOSE library for JSON Web Encryption
and generates a random 256-bit encryption key.

The SMART Health Link contains the manifest URL, encryption
key and document label.

The QR code is generated locally using QRCode.js.

### SMART Health Link Sequence Diagram

```mermaid
sequenceDiagram
    participant P as Patient
    participant A as HeartBridge
    participant F as FHIR Sandbox
    participant H as SHL Hosting Service
    participant V as Recipient Viewer

    A->>F: Retrieve authorized clinical records
    F-->>A: Return FHIR resources
    P->>A: Select information to share
    A->>A: Assemble FHIR document Bundle
    P->>A: Preview and confirm sharing
    A->>A: Encrypt document
    A->>H: Request sharing location
    H-->>A: Return ID and management token
    A->>H: Upload encrypted document
    H-->>A: Confirm successful upload
    A->>A: Create SMART Health Link
    A-->>P: Display QR code
    P->>V: Share link or scan QR code
    V->>H: Request manifest and encrypted document
    H-->>V: Return encrypted information
    V->>V: Decrypt and display summary
```

### Current Limitations and Future Improvements

The current implementation supports selective sharing and
viewing through a compatible SMART Health Link viewer.

The generated document follows an IPS-style structure but
has not been formally validated for full IPS conformance.

Potential future improvements include:

- Expiring and revocable sharing links.
- Additional access controls.
- Direct integration with healthcare provider EHR systems.
- Formal IPS validation.
- Additional patient-controlled sharing preferences.

---

## Repository Files

| File or Folder | Purpose |
|---|---|
| [index.html](index.html) | Main application, dashboard, FHIR requests, charts, appointment preparation and sharing |
| [launch.html](launch.html) | Starts SMART authorization and contains launch settings |
| [health.html](health.html) | Checks whether GitHub Pages is serving the application |
| [launch/launch.html](launch/launch.html) | Additional sandbox patient launch page |
| [prompts/](prompts/) | Contains development prompt documentation |
| [prompts/observations-and-ui.md](prompts/observations-and-ui.md) | Documents observation retrieval and UI development instructions |
| [.nojekyll](.nojekyll) | Allows GitHub Pages to serve static files without Jekyll processing |
| [.gitattributes](.gitattributes) | Defines Git text-file handling settings |
| [README.md](README.md) | Project documentation and launch instructions |

## Technologies Used

| Technology | Purpose |
|---|---|
| HTML | Application structure |
| CSS | Styling and responsive layout |
| JavaScript | Application logic and data processing |
| GitHub Pages | Static application hosting |
| SMART on FHIR | Authorization and healthcare application integration |
| FHIR R4 | Standardized healthcare data exchange |
| OAuth 2.0 | Authorization |
| LOINC | Identification of clinical measurements |
| SNOMED CT | Clinical terminology and categorization |
| Chart.js | Interactive cardiovascular charts |
| JOSE | JSON Web Encryption |
| QRCode.js | QR code generation |

## Publishing Your Own Copy

1. Fork this GitHub repository.
2. Open your forked repository.
3. Navigate to Settings.
4. Select Pages.
5. Under Build and deployment, select Deploy from a branch.
6. Select the main branch and the /(root) folder.
7. Click Save.
8. Wait for GitHub Pages deployment to complete.
9. Open your deployed application.

The default GitHub Pages URL follows this format:

`https://<username>.github.io/<repository-name>/`

The application uses relative redirect paths so the deployed
location can be resolved by the SMART client library.

Update the README links to match your own repository and
deployment.

No separate backend or build process is required.

## References

- [HL7 FHIR R4](https://hl7.org/fhir/R4/)
- [SMART App Launch Framework](https://hl7.org/fhir/smart-app-launch/)
- [SMART Health IT Sandbox](https://launch.smarthealthit.org/)
- [SMART JavaScript Client](https://docs.smarthealthit.org/client-js/)
- [International Patient Summary](https://hl7.org/fhir/uv/ips/)
- [SMART Health Links](https://hl7.org/fhir/uv/smart-health-cards-and-links/links-specification.html)
- [LOINC](https://loinc.org/)
- [SNOMED International](https://www.snomed.org/)
- [Chart.js](https://www.chartjs.org/)
- [JOSE](https://github.com/panva/jose)
- [QRCode.js](https://github.com/davidshimjs/qrcodejs)
- [GitHub Pages](https://docs.github.com/en/pages)

## Acknowledgments

This application was developed as part of the HL7 Break the
Code Fall 2026 program using the course starter application,
educational materials and weekly build sessions.

AI-assisted development tools were used to support learning,
code development, troubleshooting and application design.
