# Kennesaw State University — Marietta Campus

> Regional surveillance connection involving Kennesaw State University, the Marietta Campus, Flock Safety, and Atlanta-area public-safety agencies.

## Research credit

This sub-dossier was inspired by the investigation published by [KSUALPRs](https://ksualprs.com/).

KSUALPRs has documented Kennesaw State University's Flock Safety deployment, mapped known ALPR and Raven locations, obtained KSU public records, and published Flock network-sharing data.

Their work provided several of the records and leads used here. Where possible, those records have been checked against KSU, Georgia government, EFF, or the underlying Flock-derived data.

KSUALPRs resources:

- [KSUALPRs](https://ksualprs.com/)
- [KSU ALPR and Raven map](https://ksualprs.com/map/)
- [KSU open-records responses](https://ksualprs.com/blog/10-29-2025-ksu-foia/)
- [Flock sharing data repository](https://github.com/ksualprs/flock-sharing-data)
- [KSU Flock sharing report — January 22, 2026](https://raw.githubusercontent.com/ksualprs/flock-sharing-data/main/reports/kennesaw-state-university-ga-pd/2026-01-22.csv)

KSUALPRs has published two KSU records releases:

- October 20, 2025 — searchable combined PDF and original files
- February 24, 2026 — original files

These releases are available through the KSUALPRs open-records page above.

---

## Scope

Kennesaw State University is separate from the City of Atlanta and the Atlanta Police Department.

The Marietta Campus appears in this dossier because KSU operates surveillance systems there and KSU's Flock environment has documented sharing relationships with Atlanta Police, Marietta Police, Cobb County Police, and other outside organizations.

KSU equipment should not be counted as Atlanta Police Department equipment.

---

## KSU Police + Public Safety

The [Kennesaw State University Department of Public Safety and University Police](https://campus.kennesaw.edu/offices-services/public-safety-police/) provides law-enforcement and public-safety services across KSU.

KSU Public Safety states that it oversees the university's primary Video Management System and accepts requests for installation of IP surveillance cameras and access to existing cameras.

Source:

- [KSU Public Safety Services](https://campus.kennesaw.edu/offices-services/public-safety-police/services/)

KSU Police maintains a Marietta Campus location in Norton Hall.

---

## Flock Safety ALPR network

KSU Police operates a Flock Safety automated license plate reader network.

The [EFF Atlas of Surveillance](https://www.atlasofsurveillance.org/a/GA0331200ALPR) lists **49 Flock Safety ALPRs** operated by Kennesaw State University Police as of September 2025.

EFF traces that count to a Flock shared-device list obtained from the Pittsboro Police Department in Indiana through a public-records request.

Sources:

- [EFF Atlas of Surveillance — Kennesaw State University Police](https://www.atlasofsurveillance.org/a/GA0331200ALPR)
- [Pittsboro Police Department Flock shared-device list — DocumentCloud](https://www.documentcloud.org/documents/26182924-pittsboro-police-department-flock-safety-shared-devices-list/)

The 49-camera figure is KSU-wide.

It is not a count of cameras on the Marietta Campus alone.

### KSUALPRs mapping

[KSUALPRs](https://ksualprs.com/map/) currently reports:

- **33 of 49 ALPR locations mapped**
- **26 Raven microphone locations mapped**
- total Raven count unknown

Its map separates known Kennesaw Campus and Marietta Campus locations.

The KSUALPRs map is an investigative mapping project rather than a KSU equipment inventory.

See also:

- [Flock Safety and LPR](Flock-Safety-and-LPR)
- [Metro Atlanta Surveillance Integration](Metro-Atlanta-Surveillance-Integration)

---

## Flock Raven

Georgia's Governor's Office of Planning and Budget lists a **$642,213** award for:

**KSU Flock-Raven Safety System**

Recipient:

**Kennesaw State University Research and Service Foundation**

Source:

- [Georgia OPB — Public Safety and Community Violence Reduction Grant](https://opb.georgia.gov/public-safety-and-community-violence-reduction-grant-0)

KSU identifies the [Kennesaw State University Research and Service Foundation](https://campus.kennesaw.edu/offices-services/research/about/research-service-foundation/index.php) as the contracting entity for externally funded KSU projects.

The January 22, 2026 KSU Flock sharing report identifies a separate network named:

**Kennesaw State University Raven**

Source:

- [KSU Flock sharing report — January 22, 2026](https://raw.githubusercontent.com/ksualprs/flock-sharing-data/main/reports/kennesaw-state-university-ga-pd/2026-01-22.csv)

The $642,213 figure is the documented award for the named Flock-Raven project.

It is not an established per-device purchase total.

The underlying project budget, equipment schedule, invoices, and total Raven quantity have not been located in the public material reviewed here.

---

## Atlanta Police connection

The January 22, 2026 KSU Flock sharing report contains an entry for **Atlanta GA PD**.

The report lists Atlanta-associated networks under:

**Networks Shared With Me**

and lists:

- Kennesaw State University
- Kennesaw State University Raven

under:

**Networks I'm Sharing**

Source:

- [KSU Flock sharing report — January 22, 2026](https://raw.githubusercontent.com/ksualprs/flock-sharing-data/main/reports/kennesaw-state-university-ga-pd/2026-01-22.csv)

This documents configured Flock sharing in both directions between KSU and Atlanta Police as of January 22, 2026.

It does not show whether Atlanta Police actually searched a KSU record, whether KSU searched an Atlanta Police record, or how frequently either side used the shared networks.

The Atlanta entry includes an APD network labeled **Atlanta GA PD - Genetec**. The existence of that network label is not evidence that KSU data is directly integrated into APD's Genetec environment.

See:

- [Atlanta Police Department](Atlanta-Police-Department)
- [Flock Safety and LPR](Flock-Safety-and-LPR)
- [Relationships](Relationships)

---

## Marietta Police connection

The KSU report dated January 22, 2026 lists **Marietta GA PD**.

It shows Marietta networks under **Networks Shared With Me** and both KSU networks under **Networks I'm Sharing**.

The Marietta networks listed in that report include:

- Marietta GA PD - Falcon
- Marietta GA PD - Flex
- Marietta GA PD - Raven
- Marietta GA - FlockOS Live Video
- Marietta GA PD - Condor

Source:

- [KSU Flock sharing report — January 22, 2026](https://raw.githubusercontent.com/ksualprs/flock-sharing-data/main/reports/kennesaw-state-university-ga-pd/2026-01-22.csv)

A separate **Marietta Police Department sharing report dated April 9, 2026** independently shows the same relationship from the Marietta side.

Its KSU row lists:

**Networks Shared With Me**

- Kennesaw State University
- Kennesaw State University Raven

and shows Marietta's Falcon, Flex, FlockOS Live Video, Raven, and Condor networks under **Networks I'm Sharing**.

Source:

- [Marietta Police Flock sharing report — April 9, 2026](https://raw.githubusercontent.com/ksualprs/flock-sharing-data/main/reports/marietta-ga-pd/2026-04-09.csv)

The January and April reports independently document a reciprocal KSU-Marietta Flock sharing configuration.

They do not establish actual searches.

---

## Other documented Flock relationships

The January 22, 2026 KSU report contains additional organizations for which one or both KSU networks appear under **Networks I'm Sharing**.

Selected entries:

| Organization | KSU network shown as shared |
|---|---|
| Atlanta GA PD | Kennesaw State University; Kennesaw State University Raven |
| Marietta GA PD | Kennesaw State University; Kennesaw State University Raven |
| Cobb County GA PD | Kennesaw State University; Kennesaw State University Raven |
| Georgia Attorney General's Office | Kennesaw State University; Kennesaw State University Raven |
| U.S. Postal Inspection Service | Kennesaw State University; Kennesaw State University Raven |
| Tennessee Valley Authority Police | Kennesaw State University; Kennesaw State University Raven |
| Wright-Patterson Air Force Base | Kennesaw State University |

Source:

- [KSU Flock sharing report — January 22, 2026](https://raw.githubusercontent.com/ksualprs/flock-sharing-data/main/reports/kennesaw-state-university-ga-pd/2026-01-22.csv)

This table is not a complete list of organizations in the report.

It records configured network-sharing relationships, not proof that a listed organization searched KSU data.

---

## Flock Network Audit records

A KSU Legal Affairs response published by KSUALPRs provides additional information about records available inside KSU's Flock environment.

The April 8, 2026 response concerned a request for records of searches by a Milwaukee Police Department user that may have queried KSU cameras.

KSU stated that responsive data could include **Network Audit logs** showing whether and when someone from Milwaukee Police Department ran a search that queried KSU's network.

KSU also stated that its responsive data would not show:

- the license plate searched
- specific KSU camera IDs searched
- the name of the individual Milwaukee Police Department user who ran the search

KSU said it did not possess the latter information and that it would have to come from Milwaukee Police Department.

Source:

- [KSU Legal Affairs open-records response — April 8, 2026](https://ksualprs.com/uploads/petition/asklegal-mail1.jpg)

This establishes that KSU can retrieve at least some network-level Flock audit information.

It also identifies limits KSU said applied to the audit information in that request.

---

## Video Management System

KSU Public Safety manages the Video Management System predominantly used by the university for surveillance cameras.

KSU departments can request:

- installation of IP surveillance cameras
- access to existing cameras related to their department
- VMS client software

Sources:

- [KSU Public Safety Services](https://campus.kennesaw.edu/offices-services/public-safety-police/services/)
- [KSU VMS End User Guide](https://campus.kennesaw.edu/offices-services/public-safety-police/services/docs/video-management-user-guide.pdf)
- [KSU Video Monitoring Standard](https://campus.kennesaw.edu/offices-services/uits/docs/standards-procedures/video-monitoring-standard-09-2024.pdf)

### Video retention

KSU's VMS guide gives the following default retention periods:

| Camera use | Default minimum retention |
|---|---:|
| Locations where cash handling, monetary transactions, or associated storage are a primary function | 30 days |
| All other cameras | 12 days |

After the applicable period, footage that has not been separately archived may be overwritten or deleted.

Departments may request longer retention when funding is available.

The guide also permits funded cloud storage instead of, or in addition to, KSU-maintained storage.

KSU Public Safety reviews identified VMS client-software installations and their authorization annually.

Source:

- [KSU VMS End User Guide](https://campus.kennesaw.edu/offices-services/public-safety-police/services/docs/video-management-user-guide.pdf)

The public guide does not name the current VMS software vendor.

---

## Marietta Campus video surveillance

### Housing

KSU Housing states:

> All housing communities are protected by 24-hour video surveillance.

Source:

- [KSU Housing and Residence Life — Residential Living](https://campus.kennesaw.edu/offices-services/housing/life/)

This is a KSU-wide housing policy and includes housing communities on the Marietta Campus.

The page does not provide a camera count or model inventory.

### K-Space MakerSpace

KSU's K-Space MakerSpace is located in:

**Marietta Campus  
Engineering Technology Center, Building Q  
Room Q 308**

The K-Space page states that the room contains a camera that records activities in the MakerSpace.

Source:

- [KSU K-Space MakerSpace](https://campus.kennesaw.edu/colleges-departments/spceet/k-space-makerspace/)

This provides a current, location-specific example of video recording on the Marietta Campus.

---

## Electronic door access

KSU identifies **Salto** as its door-access and control system.

KSU states that Salto manages electronic locks on campus and in student housing.

Source:

- [KSU UITS — Software Downloads / Door Access Portal](https://campus.kennesaw.edu/offices-services/uits/technology-guides/software-downloads.php)

KSU construction standards identify Salto as the campus-standard electronic lock system.

The standards specify hardware including:

- Salto CU42EOUS network controllers
- Salto 4200 door controllers
- Salto WRDB0A4B readers
- Salto WRDB0A4BK keypad readers
- Salto WRDB0M4B mullion readers

Source:

- [KSU Design and Construction Standards](https://campus.kennesaw.edu/offices-services/planning-construction/docs/d-c-standards-and-appendix-combined.pdf)

These are KSU-wide installation standards.

They should not be read as proof that every listed model is installed in every Marietta Campus building.

---

## Howell Hall

KSU reported in August 2021 that the renovated **Howell Hall on the Marietta Campus** contained more than **170 SALTO electronic locks**.

KSU described Howell Hall as its first **100 percent electronic access building**.

Source:

- [KSU — Renovated Howell Hall](https://www.kennesaw.edu/news/stories/2021/ksu-renovated-howell-hall-residence.php)

The 170-plus figure describes the 2021 renovation.

---

## Door-access audit trails

KSU allows authorized audits of electronic door-access activity.

KSU describes an audit request as:

> a detailed report of all access activity of a person or location

The university says the report shows card activity for security, compliance, and troubleshooting.

Documented request paths include:

- Public Safety investigations
- Housing and Residence Life matters
- Student Conduct and Academic Integrity matters
- Human Resources matters

Source:

- [KSU Door Access — Audit Request](https://campus.kennesaw.edu/offices-services/door-access/audit-trail.php)

The current public page does not give the retention period for door-access records.

---

## Mobile Talon Card

KSU uses the **Mobile Talon Card** as an official university credential.

KSU states that it can be used at campus readers for locations including:

- residence halls
- student spaces
- classes
- libraries
- dining facilities

Mobile credentials can be provisioned to supported phones and watches.

KSU requires the credential on each provisioned device to be refreshed at a campus HotSpot every seven days.

Source:

- [KSU Mobile Talon Card](https://campus.kennesaw.edu/offices-services/talon-one/mobile-credential.php)

The public documentation does not establish which device-specific fields, if any, appear in a door-access audit.

---

## Parking license plate recognition

KSU Parking separately uses **License Plate Recognition**.

KSU states that a vehicle's license plate serves as its virtual parking permit.

KSU also uses **Retrieval of Vehicle Registration**, or **ROVR**, to identify registered owners of vehicles that have not purchased a permit or have not registered the vehicle in the Parking Portal.

Source:

- [KSU Parking — Student Permits](https://campus.kennesaw.edu/offices-services/parking/parking-information/student-permits.php)

KSU's current parking page links its Parking Portal through a `kennesaw.t2hosted.com` address.

The parking LPR system should be treated separately from the KSU Police Flock network unless an integration record establishes a connection.

The current public material reviewed here does not identify the parking LPR camera manufacturer or model.

---

## City of Marietta ALPR project

The City of Marietta has a separate ALPR project.

Georgia's Governor's Office of Planning and Budget lists a **$411,180** award for:

**Automated License Plate Reading Camera Network Project**

Recipient:

**City of Marietta**

Source:

- [Georgia OPB — Public Safety and Community Violence Reduction Grant](https://opb.georgia.gov/public-safety-and-community-violence-reduction-grant-0)

This award is separate from the **$642,213 KSU Flock-Raven Safety System** award.

The two projects should not be combined.

The April 9, 2026 Marietta Flock report nevertheless documents network sharing between Marietta Police and KSU.

---

## Funding + relationships

### KSU Flock-Raven project

**Georgia Governor's Office of Planning and Budget**

funded

**Kennesaw State University Research and Service Foundation**

for the

**KSU Flock-Raven Safety System**

Documented award:

**$642,213**

Sources:

- [Georgia OPB grant awards](https://opb.georgia.gov/public-safety-and-community-violence-reduction-grant-0)
- [KSU Research and Service Foundation](https://campus.kennesaw.edu/offices-services/research/about/research-service-foundation/index.php)

### Atlanta relationship

**Kennesaw State University**

shares Flock networks with

**Atlanta Police Department**

Source:

- [KSU Flock sharing report — January 22, 2026](https://raw.githubusercontent.com/ksualprs/flock-sharing-data/main/reports/kennesaw-state-university-ga-pd/2026-01-22.csv)

### Marietta relationship

**Kennesaw State University**

shares Flock networks with

**Marietta Police Department**

Sources:

- [KSU Flock sharing report — January 22, 2026](https://raw.githubusercontent.com/ksualprs/flock-sharing-data/main/reports/kennesaw-state-university-ga-pd/2026-01-22.csv)
- [Marietta Police Flock sharing report — April 9, 2026](https://raw.githubusercontent.com/ksualprs/flock-sharing-data/main/reports/marietta-ga-pd/2026-04-09.csv)

### Cobb County relationship

**Kennesaw State University**

shares its KSU and KSU Raven Flock networks with

**Cobb County Police Department**

Source:

- [KSU Flock sharing report — January 22, 2026](https://raw.githubusercontent.com/ksualprs/flock-sharing-data/main/reports/kennesaw-state-university-ga-pd/2026-01-22.csv)

---

## Boundaries

KSU, Atlanta Police, Marietta Police, and Cobb County Police are separate operators.

The **49 Flock ALPR figure is KSU-wide** and should not be described as 49 cameras on the Marietta Campus.

The total number of Raven units remains unresolved.

A Flock network-sharing entry establishes a configured sharing relationship. It does not establish:

- that an outside agency searched a KSU record
- how often searches occurred
- which individual conducted a search
- which KSU camera supplied a particular result
- which license plate was searched

A Flock-sharing relationship also does not establish outside access to KSU's:

- Video Management System
- Salto door-access records
- Talon Card records
- parking LPR records
- other university databases

The records reviewed here do not establish a direct KSU integration with:

- Axon Fusus
- Connect Atlanta
- Operation Shield
- APD's Genetec environment

The appearance of an Atlanta Flock network labeled **Atlanta GA PD - Genetec** is not sufficient evidence of such an integration.

No Georgia Bureau of Investigation sharing entry was found in the January 22, 2026 KSU Flock export. GBI is therefore not listed as a documented KSU sharing relationship on this page.

See:

- [Boundaries](Boundaries)

---

## Open leads

- Complete KSU and KSURSF contracts with Flock Safety
- Flock quotes, order forms, purchase orders, invoices, amendments, and renewals
- Full $642,213 Flock-Raven grant application and project budget
- Grant equipment schedule and reimbursement records
- Complete Marietta Campus ALPR inventory
- Allocation of the 49 KSU ALPRs between the Kennesaw and Marietta campuses
- Total Raven quantity
- Raven quantity and locations by campus
- KSU Flock sharing export newer than January 22, 2026
- KSU Network Audit logs involving Atlanta Police
- KSU Network Audit logs involving Marietta Police
- Corresponding Atlanta Police records showing searches of KSU networks
- Corresponding Marietta Police records showing searches of KSU networks
- Current Marietta Campus VMS camera inventory
- Current KSU VMS vendor
- VMS camera manufacturers and models
- Door-access audit retention period
- Door-access audit field definitions
- Parking LPR manufacturer and model
- Parking LPR retention period
- Any documented integration between parking LPR and KSU Police
- Any documented KSU connection to Axon Fusus, Connect Atlanta, Operation Shield, or APD Genetec

See:

- [Open Leads](Open-Leads)
- [Sources of Interest](Sources-of-Interest)

---

## Records

KSU states that the Georgia Open Records Act applies to university departments and individuals.

KSU designates the General Counsel as its Open Records Officer.

Open-records requests are directed to:

**asklegal@kennesaw.edu**

Source:

- [KSU Open Records Requests](https://www.kennesaw.edu/legal-affairs/open-record-requests.php)

KSU states that an initial response is required within three business days.

---

## Related pages

- [Atlanta Police Department](Atlanta-Police-Department)
- [Flock Safety and LPR](Flock-Safety-and-LPR)
- [Metro Atlanta Surveillance Integration](Metro-Atlanta-Surveillance-Integration)
- [Federal and Regional Integration](Federal-and-Regional-Integration)
- [Relationships](Relationships)
- [Open Leads](Open-Leads)
- [Sources of Interest](Sources-of-Interest)
- [Boundaries](Boundaries)