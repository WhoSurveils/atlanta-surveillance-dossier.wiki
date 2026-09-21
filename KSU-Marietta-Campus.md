# Kennesaw State University — Marietta Campus

> Regional surveillance connection involving Kennesaw State University, the Marietta Campus, Flock Safety, and Atlanta-area public-safety agencies.

## Research credit

This sub-dossier was inspired by the investigation published by [KSUALPRs](https://ksualprs.com/).

KSUALPRs has documented Kennesaw State University's Flock Safety deployment, mapped known ALPR and Raven devices, obtained KSU public records, and published Flock network-sharing data.

Their investigation provided several of the records and leads used here. Where possible, those records are checked against KSU, Georgia government, federal law, EFF, or the underlying Flock-derived data.

Key KSUALPRs resources:

- [KSUALPRs](https://ksualprs.com/)
- [KSU ALPR and Raven map](https://ksualprs.com/map/)
- [KSU Open Records responses](https://ksualprs.com/blog/10-29-2025-ksu-foia/)
- [Flock sharing data repository](https://github.com/ksualprs/flock-sharing-data)
- [KSU Flock sharing report — January 22, 2026](https://raw.githubusercontent.com/ksualprs/flock-sharing-data/main/reports/kennesaw-state-university-ga-pd/2026-01-22.csv)

KSUALPRs has published KSU Open Records response sets dated:

- October 20, 2025
- February 24, 2026

The October release includes a combined searchable PDF and the original files. The February release includes the original files.

---

## Scope

Kennesaw State University is separate from the City of Atlanta and Atlanta Police Department.

The Marietta Campus appears in this dossier because KSU operates surveillance and access-control systems there and because KSU's Flock environment has documented sharing relationships with Atlanta Police, Marietta Police, Cobb County Police, state agencies, and federal organizations.

KSU equipment should not be counted as Atlanta Police Department equipment.

The focus here is on documented operators, systems, funding, access relationships, and legal authorities.

---

## KSU Police + Public Safety

The [Kennesaw State University Department of Public Safety and University Police](https://campus.kennesaw.edu/offices-services/public-safety-police/) provides law-enforcement and public-safety services across KSU.

KSU Public Safety manages the Video Management System predominantly used by the university for surveillance cameras.

KSU also assigns Public Safety responsibility for parts of the university's physical-security infrastructure.

Sources:

- [KSU Public Safety](https://campus.kennesaw.edu/offices-services/public-safety-police/)
- [KSU Public Safety Services](https://campus.kennesaw.edu/offices-services/public-safety-police/services/)
- [KSU VMS End User Guide](https://campus.kennesaw.edu/offices-services/public-safety-police/services/docs/video-management-user-guide.pdf)

KSU Police maintains a Marietta Campus presence in Norton Hall.

---

## Flock Safety ALPR network

KSU Police operates a Flock Safety automated license plate reader network.

The [EFF Atlas of Surveillance](https://www.atlasofsurveillance.org/a/GA0331200ALPR) lists **49 Flock Safety ALPRs** operated by Kennesaw State University Police as of September 2025.

EFF traces the figure to a Flock shared-device list obtained through a public-records request to the Pittsboro Police Department in Indiana.

Sources:

- [EFF Atlas of Surveillance — Kennesaw State University Police](https://www.atlasofsurveillance.org/a/GA0331200ALPR)
- [Pittsboro Police Department Flock shared-device list](https://www.documentcloud.org/documents/26182924-pittsboro-police-department-flock-safety-shared-devices-list/)

The 49-camera figure is KSU-wide.

It is not a count of cameras on the Marietta Campus alone.

### Device mapping

[KSUALPRs](https://ksualprs.com/map/) has separately mapped known KSU ALPR and Raven installations.

Its current public map reports:

- **33 of 49 ALPR locations mapped**
- **26 Raven locations mapped**
- total Raven quantity unknown

The map distinguishes identified devices on the Kennesaw and Marietta campuses.

The KSUALPRs map is an investigative mapping project, not a KSU asset inventory.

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

The January 22, 2026 KSU Flock sharing report identifies a separate Flock network named:

**Kennesaw State University Raven**

Source:

- [KSU Flock sharing report — January 22, 2026](https://raw.githubusercontent.com/ksualprs/flock-sharing-data/main/reports/kennesaw-state-university-ga-pd/2026-01-22.csv)

The $642,213 figure is the documented award for the named Flock-Raven project.

The records located so far do not establish:

- total Raven quantity
- Raven quantity by campus
- exact equipment cost
- exact ALPR/Raven split
- installation labor
- licensing allocation
- network costs
- maintenance allocation

The underlying grant budget and equipment schedule remain open.

---

## Atlanta Police connection

The January 22, 2026 KSU Flock report contains an entry for **Atlanta GA PD**.

The report lists Atlanta-associated networks under:

**Networks Shared With Me**

including:

- Atlanta GA PD
- Atlanta GA PD Airport Division
- Atlanta GA PD - Genetec
- Atlanta GA PD Condor
- Atlanta GA PD Flex
- Atlanta GA PD LR
- Genetec Test Network

The same entry lists:

- Kennesaw State University
- Kennesaw State University Raven

under:

**Networks I'm Sharing**

Source:

- [KSU Flock sharing report — January 22, 2026](https://raw.githubusercontent.com/ksualprs/flock-sharing-data/main/reports/kennesaw-state-university-ga-pd/2026-01-22.csv)

This documents configured Flock sharing in both directions between KSU and Atlanta Police as of January 22, 2026.

It does not establish:

- that Atlanta Police searched a specific KSU record
- that KSU searched a specific Atlanta Police record
- how often either agency used the shared networks
- which user conducted a search
- which plate was searched
- which camera returned a result

The appearance of a Flock network named **Atlanta GA PD - Genetec** does not establish that KSU data is directly integrated into APD's Genetec environment.

See:

- [Atlanta Police Department](Atlanta-Police-Department)
- [Flock Safety and LPR](Flock-Safety-and-LPR)
- [Relationships](Relationships)

---

## Marietta Police connection

The January 22, 2026 KSU Flock report lists **Marietta GA PD**.

Networks visible to KSU in that entry include:

- Marietta GA PD - Falcon
- Marietta GA PD - Flex
- Marietta GA PD - Raven
- Marietta GA - FlockOS Live Video
- Marietta GA PD - Condor

The entry lists both:

- Kennesaw State University
- Kennesaw State University Raven

under KSU's shared networks.

Source:

- [KSU Flock sharing report — January 22, 2026](https://raw.githubusercontent.com/ksualprs/flock-sharing-data/main/reports/kennesaw-state-university-ga-pd/2026-01-22.csv)

KSUALPRs also preserves a separate **Marietta Police Flock sharing report dated April 9, 2026**.

That report provides a second public record of the KSU-Marietta Flock relationship.

Source:

- [Marietta Police Flock sharing report — April 9, 2026](https://github.com/ksualprs/flock-sharing-data/blob/main/reports/marietta-ga-pd/2026-04-09.csv)

---

## Other documented Flock relationships

The January 22, 2026 KSU export contains numerous additional organizations.

Selected relationships relevant to the Atlanta, Georgia, and federal surveillance environment include:

| Organization | KSU network shown under "Networks I'm Sharing" |
|---|---|
| Atlanta GA PD | Kennesaw State University; Kennesaw State University Raven |
| Marietta GA PD | Kennesaw State University; Kennesaw State University Raven |
| Cobb County GA PD | Kennesaw State University; Kennesaw State University Raven |
| Georgia Bureau of Investigation | Kennesaw State University; Kennesaw State University Raven |
| Georgia Attorney General's Office | Kennesaw State University; Kennesaw State University Raven |
| U.S. Postal Inspection Service | Kennesaw State University; Kennesaw State University Raven |
| Tennessee Valley Authority Police | Kennesaw State University; Kennesaw State University Raven |
| Wright-Patterson Air Force Base | Kennesaw State University |

Source:

- [KSU Flock sharing report — January 22, 2026](https://raw.githubusercontent.com/ksualprs/flock-sharing-data/main/reports/kennesaw-state-university-ga-pd/2026-01-22.csv)

These are configured network-sharing relationships.

They are not proof that every organization searched KSU data.

---

## Flock Network Audit records

A KSU Division of Legal Affairs response published by KSUALPRs provides additional information about records available from KSU's Flock environment.

The April 8, 2026 response concerned a request seeking records of searches by a Milwaukee Police Department user that may have queried KSU cameras.

KSU stated that responsive data would include **Network Audit logs** capable of showing whether and when someone from Milwaukee Police Department ran a search that queried KSU's network.

KSU stated that the data available to KSU would not show:

- the license plate searched
- specific KSU camera IDs searched
- the name of the individual Milwaukee Police Department user who conducted the search

KSU stated that those details would have to come from Milwaukee Police Department.

Source:

- [KSU Legal Affairs response — April 8, 2026](https://ksualprs.com/uploads/petition/asklegal-mail1.jpg)

This establishes that KSU can retrieve at least some network-level Flock audit information.

It also provides a model for future requests involving Atlanta Police, Marietta Police, Cobb County Police, GBI, or other sharing partners.

---

## Video Management System

KSU Public Safety manages the Video Management System predominantly used by the university for surveillance cameras.

KSU departments may request:

- installation of IP surveillance cameras
- access to existing cameras
- VMS client software

Sources:

- [KSU Public Safety Services](https://campus.kennesaw.edu/offices-services/public-safety-police/services/)
- [KSU VMS End User Guide](https://campus.kennesaw.edu/offices-services/public-safety-police/services/docs/video-management-user-guide.pdf)
- [KSU Video Monitoring Standard](https://campus.kennesaw.edu/offices-services/uits/docs/standards-procedures/video-monitoring-standard-09-2024.pdf)

The VMS guide states that DPS/UP approves camera installations and works with designated camera installation and maintenance vendors.

The public guide does not name the current VMS software vendor.

### VMS access

Authorized personnel may be given credentials to:

- live-view cameras
- view archived footage
- record or copy archived footage

VMS client software is limited to KSU-, University System of Georgia-, or Board of Regents-owned or managed devices.

Remote access outside normal VMS functions requires an approved VPN and a process approved by the university information-security office.

DPS/UP reviews identified VMS client installations annually.

Source:

- [KSU VMS End User Guide](https://campus.kennesaw.edu/offices-services/public-safety-police/services/docs/video-management-user-guide.pdf)

### Video retention

KSU's VMS guide gives the following default retention periods:

| Camera use | Default minimum retention |
|---|---:|
| Locations where cash handling, monetary transactions, or associated storage are a primary function | 30 days |
| All other cameras | 12 days |

After those periods, footage that has not been separately archived may be overwritten or deleted.

Departments may request longer retention when funding is available.

The guide also permits departments to use funded cloud storage instead of, or in addition to, KSU-maintained storage.

Source:

- [KSU VMS End User Guide](https://campus.kennesaw.edu/offices-services/public-safety-police/services/docs/video-management-user-guide.pdf)

These are VMS defaults.

They are separate from Flock ALPR retention.

---

## Audio-capable surveillance cameras

KSU's VMS guide addresses cameras with audio-recording capabilities.

The guide requires approval from the Department of Public Safety and University Police before a surveillance camera with audio-recording capability is placed or used.

If audio recording is used, the guide requires signage informing people that they may be subject to video and audio monitoring.

Source:

- [KSU VMS End User Guide](https://campus.kennesaw.edu/offices-services/public-safety-police/services/docs/video-management-user-guide.pdf)

This provision concerns KSU's VMS camera environment.

It does not establish that a particular Marietta Campus camera records audio.

It also does not establish the technical behavior of Flock Raven.

---

## Marietta Campus video surveillance

### Housing

KSU Housing states:

> All housing communities are protected by 24-hour video surveillance.

Source:

- [KSU Housing and Residence Life — Residential Living](https://campus.kennesaw.edu/offices-services/housing/life/)

The statement applies to KSU housing communities, including housing on the Marietta Campus.

The page does not provide:

- camera count
- camera locations
- vendor
- camera models
- housing-specific retention period

### K-Space MakerSpace

KSU's K-Space MakerSpace is located on the Marietta Campus in:

**Engineering Technology Center, Building Q  
Room Q 308**

KSU states that the MakerSpace contains a camera that records activity in the room.

Source:

- [KSU K-Space MakerSpace](https://campus.kennesaw.edu/colleges-departments/spceet/k-space-makerspace/)

This is a current, location-specific example of video recording on the Marietta Campus.

---

## Electronic door access

KSU uses electronic access control across campus.

University documentation identifies **Salto** as the campus-standard electronic lock and access-control environment.

Sources:

- [KSU Door Access](https://campus.kennesaw.edu/offices-services/door-access/)
- [KSU Door Access Information](https://campus.kennesaw.edu/offices-services/door-access/access-information.php)
- [KSU Design and Construction Standards](https://campus.kennesaw.edu/offices-services/planning-construction/docs/d-c-standards-and-appendix-combined.pdf)

KSU construction standards identify hardware including:

- Salto CU42EOUS network controllers
- Salto 4200 door controllers
- Salto WRDB0A4B readers
- Salto WRDB0A4BK keypad readers
- Salto WRDB0M4B mullion readers

These are KSU installation standards.

They do not establish that every listed model is installed in every Marietta Campus building.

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

KSU defines an audit request as a detailed report of access activity associated with a person or location.

The report shows card activity for:

- security
- compliance
- troubleshooting

KSU lists separate request paths for:

- Public Safety investigations
- Housing and Residence Life matters
- Student Conduct and Academic Integrity matters
- Human Resources matters

Source:

- [KSU Door Access — Audit Request](https://campus.kennesaw.edu/offices-services/door-access/audit-trail.php)

The public page does not state:

- door-access data retention period
- complete audit fields
- database architecture
- whether mobile-device identifiers appear in audit results

---

## Mobile Talon Card

KSU uses the **Mobile Talon Card** as an official university credential.

KSU states that supported phones and watches can be used at readers for:

- residence halls
- libraries
- classrooms
- dining facilities
- bookstores
- other campus spaces

KSU requires each provisioned Mobile Talon Card device to be refreshed at a campus HotSpot every seven days.

Source:

- [KSU Mobile Talon Card](https://campus.kennesaw.edu/offices-services/talon-one/mobile-credential.php)

KSU documentation confirms use of NFC-enabled phones and watches as credentials.

It does not establish which device-specific information is retained in KSU door-access audit logs.

---

## Parking license plate recognition

KSU Parking separately uses **License Plate Recognition**.

KSU states that the vehicle license plate serves as the virtual parking permit.

KSU also describes use of **Retrieval of Vehicle Registration**, or **ROVR**, to identify the registered owner of a vehicle that has not purchased a permit or has not been registered in the Parking Portal.

Sources:

- [KSU Student Permits](https://campus.kennesaw.edu/offices-services/parking/parking-information/student-permits.php)
- [KSU Parking Rules and Regulations](https://campus.kennesaw.edu/offices-services/parking/parking-information/rules-regulations.php)

The parking LPR environment should be treated separately from the KSU Police Flock system unless records establish integration.

The public material reviewed here does not identify:

- parking LPR camera manufacturer
- parking LPR model
- parking LPR retention period
- an integration with the KSU Police Flock environment

### T2 Systems

A KSU contract list published in 2026 identified:

| Field | Record |
|---|---|
| Vendor | T2 Systems Inc. |
| Contract | 25-00811 |
| Title | KSU T2 Systems Parking Software |
| Term shown through | June 30, 2026 |

Source:

- [KSU University Contracts](https://campus.kennesaw.edu/offices-services/fiscal-services/procurement-payment-services/procurement/docs/expanded-university-contracts.pdf)

The record establishes the historical contract through June 30, 2026.

A later renewal has not been established here.

---

## Police records management

KSU contract records published in 2026 identified **End2End Public Safety / ARMS** for support and maintenance of an **ARMS Enterprise Records Management System**.

The listed term ran through June 30, 2026.

Source:

- [KSU University Contracts](https://campus.kennesaw.edu/offices-services/fiscal-services/procurement-payment-services/procurement/docs/expanded-university-contracts.pdf)

The record establishes the historical relationship.

A later ARMS contract or replacement system has not been established here.

---

## City of Marietta ALPR project

The City of Marietta has a separate publicly funded ALPR project.

Georgia's Governor's Office of Planning and Budget lists a **$411,180** award for:

**Automated License Plate Reading Camera Network Project**

Recipient:

**City of Marietta**

Source:

- [Georgia OPB — Public Safety and Community Violence Reduction Grant](https://opb.georgia.gov/public-safety-and-community-violence-reduction-grant-0)

This is separate from KSU's **$642,213 KSU Flock-Raven Safety System** award.

The two projects should not be combined.

The documented Flock sharing relationship nevertheless connects the Marietta Police network and KSU network at the platform level.

---

## State + federal law

The following laws apply to parts of the KSU surveillance environment.

They do not prove that KSU uses a particular capability.

They establish legal rules governing documented systems, police authority, data access, disclosure, or record handling.

---

### Georgia automated license plate recognition law

**O.C.G.A. § 35-1-22** specifically regulates law-enforcement automated license plate recognition systems.

The statute defines a law-enforcement agency to include a:

- state agency
- federal agency
- local agency
- public-transit agency
- school agency
- college agency
- university agency

when responsible for specified enforcement functions.

That makes the statute directly relevant to KSU Police.

Source:

- [Georgia Code § 35-1-22](https://law.justia.com/codes/georgia/title-35/chapter-1/section-35-1-22/)

### Captured data

Georgia defines captured license-plate data to include:

- GPS coordinates
- date and time
- photograph
- license plate number
- other data captured by or derived from an ALPR system or other source

Law-enforcement agencies may collect the data.

The statute states that captured data may not be accessed except for a **law-enforcement purpose**.

The law defines that purpose as investigation of an offense or activity initiated by a law-enforcement agency.

### Sharing

Georgia law permits law-enforcement agencies to exchange or share captured license-plate data with other law-enforcement agencies for law-enforcement purposes.

That provision supplies the state-law framework in which KSU's documented Flock sharing with Atlanta Police, Marietta Police, Cobb County Police, GBI, and other law-enforcement organizations operates.

A configured Flock relationship does not establish that every query made through that relationship satisfied the statutory standard.

### Retention

Georgia law states that captured license-plate data must be destroyed no later than **30 months after collection**, unless the data is the subject of a toll violation or is retained for a law-enforcement purpose.

The statute does not establish KSU's actual configured Flock retention period.

The KSU retention setting remains unverified.

### Policy + training

A Georgia law-enforcement agency deploying an ALPR system must maintain policies governing use and operation of the system.

The statute specifically includes policies for officer training in use of captured plate data.

That makes the following KSU records particularly relevant:

- ALPR policy
- Flock operating policy
- access policy
- officer training materials
- supervisory procedures
- audit procedures
- misuse procedures

### Misuse

A person who knowingly requests, uses, obtains, or attempts to obtain law-enforcement ALPR data under false pretenses or for a purpose other than a law-enforcement purpose commits a **misdemeanor of a high and aggravated nature** for each offense.

The statute also permits an agency to contract with a private company to hold and maintain captured license-plate data.

The contractor remains subject to agency policy and the statute's misuse provision.

### Public disclosure

Captured license-plate data collected by a law-enforcement agency is expressly excluded from disclosure under the Georgia Open Records Act.

That exemption concerns the captured plate data.

It should not be treated as a blanket exemption covering every record related to an ALPR program.

Source:

- [Georgia Code § 35-1-22](https://law.justia.com/codes/georgia/title-35/chapter-1/section-35-1-22/)

### Legislative history

Georgia enacted § 35-1-22 in 2018 through **HB 79**.

The section was technically amended in 2025 through **SB 153**, effective July 1, 2025.

Source:

- [Georgia Code § 35-1-22](https://law.justia.com/codes/georgia/title-35/chapter-1/section-35-1-22/)

---

### Georgia Open Records Act

KSU is subject to Georgia's Open Records Act.

**O.C.G.A. §§ 50-18-70 through 50-18-78**

Georgia law generally requires public records to be available unless a statutory exemption applies.

Of particular relevance to vendor-hosted surveillance records, O.C.G.A. § 50-18-71 requires an agency custodian to retrieve public records prepared, maintained, or received by a private person or private entity while performing a service or function for the agency.

The statute also provides that an agency using a private vendor to collect or maintain public records must ensure that the arrangement does not limit public access otherwise required by law.

Source:

- [Georgia Code § 50-18-71](https://law.justia.com/codes/georgia/title-50/chapter-18/article-4/section-50-18-71/)

This is relevant to surveillance vendors including Flock.

It does not override the separate exemption in § 35-1-22 for captured license-plate data.

Potentially distinct administrative records include:

- contracts
- purchase orders
- invoices
- policies
- training records
- equipment records
- configuration records
- account-administration records
- correspondence
- vendor reports
- audit records not otherwise exempt

Whether a specific record or field is releasable depends on the record and applicable exemption.

Georgia law generally requires an agency to produce responsive records within three business days when possible or provide a response describing the records and expected production timeline.

KSU identifies the General Counsel as its Open Records Officer.

Sources:

- [Georgia Code § 50-18-71](https://law.justia.com/codes/georgia/title-50/chapter-18/article-4/section-50-18-71/)
- [KSU Open Records Requests](https://campus.kennesaw.edu/offices-services/legal-affairs/open-record-requests.php)

---

### Georgia campus police jurisdiction

**O.C.G.A. § 20-3-72** gives University System campus police and security personnel arrest authority for offenses committed:

- on property under the jurisdiction of the Board of Regents
- on public or private property within **500 yards** of Board of Regents property

Source:

- [Georgia Code § 20-3-72](https://law.justia.com/codes/georgia/title-20/chapter-3/article-2/part-2/section-20-3-72/)

This helps define KSU Police law-enforcement jurisdiction around the Marietta Campus.

The statute concerns arrest authority.

It does not establish where KSU may place surveillance equipment.

---

### Georgia privacy + electronic surveillance law

Georgia regulates certain forms of recording, eavesdropping, and surveillance through **O.C.G.A. § 16-11-62**.

The statute addresses:

- clandestine recording of private conversations
- observation or recording in private places
- interception of private communications

It also contains exceptions, including security, crime-prevention, and crime-detection surveillance by an owner or occupier of property in areas where there is no reasonable expectation of privacy.

Source:

- [Georgia Code § 16-11-62](https://law.justia.com/codes/georgia/title-16/chapter-11/article-3/part-1/section-16-11-62/)

Georgia separately addresses law-enforcement interception of wire and oral communications through **O.C.G.A. § 16-11-64**.

That statute provides procedures for investigative warrants involving covered electronic surveillance.

Source:

- [Georgia Code § 16-11-64](https://law.justia.com/codes/georgia/title-16/chapter-11/article-3/part-1/section-16-11-64/)

These statutes are relevant to the legal environment surrounding cameras and acoustic technology.

The records reviewed here do not establish that KSU's Raven devices record intelligible private conversations or operate as communications-interception devices.

Raven should therefore not be characterized as a wiretap without evidence establishing such use.

---

### FERPA

The federal **Family Educational Rights and Privacy Act** governs student education records.

Authority:

- **20 U.S.C. § 1232g**
- **34 C.F.R. Part 99**

FERPA contains a separate rule for campus law-enforcement-unit records.

The U.S. Department of Education states that a law-enforcement-unit record is a record:

1. created by a law-enforcement unit
2. created for a law-enforcement purpose
3. maintained by that law-enforcement unit

Qualifying law-enforcement-unit records are excluded from FERPA's definition of an education record.

Source:

- [U.S. Department of Education — Law Enforcement Unit Records](https://studentprivacy.ed.gov/faq/what-law-enforcement-unit-record)

This distinction is relevant to:

- KSU Police surveillance video
- police investigative records
- Flock records maintained for law-enforcement purposes

It does not mean every KSU surveillance-related record falls outside FERPA.

A copy of video or another record placed into a student's disciplinary or education record may be treated differently from the law-enforcement-unit copy.

---

### Jeanne Clery Campus Safety Act

KSU is subject to the federal campus-security reporting requirements in:

**20 U.S.C. § 1092(f)**

The statute requires covered institutions to publish an annual security report containing campus crime statistics and security-policy information.

Source:

- [20 U.S.C. § 1092](https://www.law.cornell.edu/uscode/text/20/1092)

The federal statute is now captioned the **Jeanne Clery Campus Safety Act**.

The Clery framework explains why KSU publishes annual security information used elsewhere in this dossier.

It does not require KSU to purchase:

- Flock ALPRs
- Raven devices
- Salto locks
- a particular VMS
- a particular surveillance vendor

---

### Driver's Privacy Protection Act

The federal **Driver's Privacy Protection Act** regulates personal information obtained from state motor-vehicle records.

Authority:

**18 U.S.C. § 2721**

The statute generally limits disclosure of personal information held by state motor-vehicle agencies while allowing specified uses.

One permitted use is by a government agency, including a law-enforcement agency, in carrying out its functions.

It also permits use by a private person or entity acting on behalf of a government agency in carrying out those functions.

Source:

- [18 U.S.C. § 2721](https://www.law.cornell.edu/uscode/text/18/2721)

This is relevant to the point at which a plate observation is connected to protected motor-vehicle registration information.

An ALPR camera observing a plate number and a later database lookup identifying a registered owner are separate steps.

The distinction is relevant to KSU Parking's documented ROVR owner-identification process.

The specific statutory and contractual mechanism used by KSU for ROVR queries has not been located.

---

### Federal Wiretap Act

Federal law regulates interception of wire, oral, and electronic communications through **18 U.S.C. Chapter 119**, including §§ 2510-2523.

Source:

- [18 U.S.C. Chapter 119](https://www.law.cornell.edu/uscode/text/18/part-I/chapter-119)

The federal statute establishes rules governing covered communications interception and procedures for authorized interception.

It is included here because it defines part of the legal boundary for acoustic or communications surveillance.

Nothing located for this dossier establishes that KSU Raven devices intercept protected communications within the meaning of the federal Wiretap Act.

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

### Atlanta Police

**Kennesaw State University**

shares Flock networks with

**Atlanta Police Department**

Source:

- [KSU Flock sharing report — January 22, 2026](https://raw.githubusercontent.com/ksualprs/flock-sharing-data/main/reports/kennesaw-state-university-ga-pd/2026-01-22.csv)

### Marietta Police

**Kennesaw State University**

shares Flock networks with

**Marietta Police Department**

Sources:

- [KSU Flock sharing report — January 22, 2026](https://raw.githubusercontent.com/ksualprs/flock-sharing-data/main/reports/kennesaw-state-university-ga-pd/2026-01-22.csv)
- [Marietta Police Flock sharing report — April 9, 2026](https://github.com/ksualprs/flock-sharing-data/blob/main/reports/marietta-ga-pd/2026-04-09.csv)

### Cobb County Police

**Kennesaw State University**

shares the KSU and KSU Raven Flock networks with

**Cobb County Police Department**

Source:

- [KSU Flock sharing report — January 22, 2026](https://raw.githubusercontent.com/ksualprs/flock-sharing-data/main/reports/kennesaw-state-university-ga-pd/2026-01-22.csv)

### Georgia Bureau of Investigation

**Kennesaw State University**

shares the KSU and KSU Raven Flock networks with

**Georgia Bureau of Investigation**

Source:

- [KSU Flock sharing report — January 22, 2026](https://raw.githubusercontent.com/ksualprs/flock-sharing-data/main/reports/kennesaw-state-university-ga-pd/2026-01-22.csv)

---

## Boundaries

Kennesaw State University, Atlanta Police, Marietta Police, Cobb County Police, and GBI are separate operators.

The **49 Flock ALPR figure is KSU-wide**.

It should not be described as 49 cameras on the Marietta Campus.

The total Raven quantity remains unresolved.

A Flock sharing entry establishes configured network access.

It does not establish:

- an actual search
- frequency of searches
- identity of the individual user
- plate searched
- camera producing a result
- investigative justification for a particular search

KSU's April 2026 Open Records response confirms that at least some cross-agency search activity can be examined through Flock Network Audit records, while also identifying limits in the information available to KSU.

A Flock sharing relationship does not establish outside access to KSU's:

- Video Management System
- Salto door-access records
- Mobile Talon Card records
- parking LPR records
- police RMS
- other university databases

The records reviewed here do not establish direct KSU integration with:

- Axon Fusus
- Connect Atlanta
- Operation Shield
- APD's Genetec environment

The appearance of a Flock network labeled **Atlanta GA PD - Genetec** is not sufficient evidence of a direct KSU-to-Genetec integration.

The City of Marietta's $411,180 ALPR grant and KSU's $642,213 Flock-Raven grant are separate awards and separate projects.

See:

- [Boundaries](Boundaries)

---

## Open leads

### Flock + Raven

- Complete KSU and KSURSF Flock contracts
- Flock quotes
- order forms
- purchase orders
- invoices
- amendments
- renewals
- full $642,213 Flock-Raven grant application
- project narrative
- detailed project budget
- equipment schedule
- reimbursement records
- complete KSU ALPR inventory
- allocation of the 49 ALPRs between Kennesaw and Marietta campuses
- total Raven quantity
- Raven quantity by campus
- Raven installation list
- current KSU Flock sharing export
- historical KSU sharing exports

### Flock audit + policy

- KSU ALPR operating policy required by O.C.G.A. § 35-1-22
- KSU Flock training materials
- Flock account and access policy
- supervisory audit procedures
- misuse-review procedures
- KSU's configured Flock retention period
- records showing how a law-enforcement purpose is documented for searches
- KSU Network Audit logs involving Atlanta Police
- KSU Network Audit logs involving Marietta Police
- KSU Network Audit logs involving Cobb County Police
- KSU Network Audit logs involving GBI
- corresponding outside-agency search records where KSU's logs do not identify the individual user or plate searched

### Video surveillance

- complete Marietta Campus VMS camera inventory
- current VMS vendor
- VMS software name
- camera manufacturers
- camera models
- camera counts by building
- current VMS users and roles
- departments using retention periods longer than the default
- departments using cloud video storage
- current audio-capable camera inventory

### Door access

- Salto reader inventory by Marietta Campus building
- door-access audit retention period
- audit-field definitions
- sample blank audit report
- Mobile Talon Card device fields retained in access logs
- current Salto backend/server architecture
- current access-control integrator

### Parking LPR

- current parking LPR camera manufacturer
- current parking LPR model
- parking LPR retention period
- current T2 contract or replacement
- ROVR agreement
- statutory/contractual basis for ROVR owner queries
- any integration between Parking LPR and KSU Police systems

### Regional integration

- written agreement governing KSU/APD Flock sharing
- written agreement governing KSU/Marietta Flock sharing
- written agreement governing KSU/Cobb Flock sharing
- written agreement governing KSU/GBI Flock sharing
- any documented KSU connection to Axon Fusus
- any documented KSU connection to Connect Atlanta
- any documented KSU connection to Operation Shield
- any documented direct KSU connection to APD Genetec

See:

- [Open Leads](Open-Leads)
- [Sources of Interest](Sources-of-Interest)

---

## Records

KSU states that the Georgia Open Records Act applies to university departments and individuals.

The university identifies the General Counsel as its Open Records Officer.

Requests are directed to:

**asklegal@kennesaw.edu**

Source:

- [KSU Open Records Requests](https://campus.kennesaw.edu/offices-services/legal-affairs/open-record-requests.php)

KSU states that an initial response is required within three business days.

For vendor-hosted records, Georgia law also requires public agencies to retrieve qualifying public records maintained by private entities performing services or functions for the agency, subject to applicable exemptions.

Captured license-plate data itself has a separate exemption under O.C.G.A. § 35-1-22.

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