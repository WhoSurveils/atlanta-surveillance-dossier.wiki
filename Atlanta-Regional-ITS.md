# Atlanta Regional ITS

* **Role:** Regional transportation-system integration architecture
* **Maintained by:** Atlanta Regional Commission(ARC)
* **Primary participants:** GDOT, local governments, transit agencies, traffic-management centers, public-safety agencies
* **Known data:** Traffic images, detector data, road conditions, incidents, device status, device-control requests
* **Important boundary:** An architecture interface does not by itself prove a current live connection or unrestricted camera access

## Overview

The Atlanta Regional Intelligent Transportation Systems(ITS) Architecture maps how transportation technology across Metro Atlanta is intended to work together.

It covers systems operated by:

* [[Georgia Department of Transportation]]
* City of Atlanta
* county governments
* municipal governments
* MARTA
* other transit agencies
* emergency-management organizations
* public-safety agencies
* traveler-information systems

The architecture documents both **existing** and **planned** connections.

Those categories must remain separate.

## Purpose

The architecture identifies:

* participating agencies
* system responsibilities
* technical interfaces
* information exchanges
* ITS standards
* regional projects
* existing connections
* planned connections

Its purpose is interoperability.

It is not itself one central surveillance database.

## Current architecture

ARC completed its previous major TSMO Plan and Regional ITS Architecture update in **2020**.

ARC began another update process in 2026.

In February 2026, ARC issued a procurement for a new:

**Regional Transportation Systems Management and Operations Plan and Regional ITS Architecture Update**

covering work during 2026-2027.

The public architecture should therefore be treated as the currently published architecture while a newer update is being developed.

## Transportation monitoring

ARC says Atlanta's regional ITS environment includes:

* CCTV
* video detection
* radar
* traffic signals
* traffic sensors
* traveler information
* traffic-management centers
* communications networks

ARC currently describes [[GDOT NaviGAtor]] as using more than **450 CCTV cameras** in Atlanta and the surrounding region.

## Regional camera inventory

ARC's regional ITS inventory work specifically collected information on:

* CCTV cameras
* traffic signals
* ITS equipment cabinets
* fiber-optic cable

This shows that camera locations and communications infrastructure are treated as core regional ITS assets.

The inventory is transportation-focused.

It should not be combined with APD's [[Operation Shield]] camera inventory.

## GDOT Transportation Management Center

The GDOT Transportation Management Center(TMC) is one of the central elements in the architecture.

The TMC receives information from field systems and exchanges information with traffic-management centers throughout Metro Atlanta.

Documented flows include:

* traffic images
* incident information
* road-network conditions
* detector information
* device status
* device data
* device-control requests

See: [[GDOT NaviGAtor]]

## Regional Traffic Management

The current Regional Traffic Management architecture maps GDOT TMC connections with traffic-control centers including:

* Atlanta TCC
* Alpharetta TCC
* Brookhaven TCC
* Douglasville TCC
* Dunwoody TCC
* Johns Creek TCC
* Marietta TCC
* Peachtree Corners TCC
* Roswell TCC
* Sandy Springs TCC
* Smyrna TCC
* Cherokee County
* Cobb County
* DeKalb County
* Douglas County
* Fayette County
* Forsyth County
* Fulton County
* Gwinnett County
* Henry County
* Paulding County
* Rockdale County

The architecture notes that most counties and municipalities use **RNET or NaviGAtor**, but exact connections vary.

## Existing vs. planned

Architecture diagrams use different line types for different connection status.

A connection may be:

* existing
* planned
* user-defined

For example, a diagram may show an existing exchange of device status while showing traffic-image exchange as planned.

Those are different facts.

A planned flow should never be described as a current live feed.

## Traffic images

Traffic images are a specific data type in the architecture.

Documented regional flows can include:

**Traffic Management Center → traffic images → another Traffic Management Center**

The same regional architecture can also include:

**local field equipment → traffic images → traffic center**

Traffic images can therefore move beyond the traffic center that owns the originating camera when the relevant interface is implemented.

The exact permissions and technical connection should be checked for each agency.

## Camera control

The architecture also includes **video surveillance control** and other device-control functions.

For GDOT-owned field equipment, the architecture documents the TMC sending surveillance-control commands to field cameras.

That can include functions such as camera positioning on compatible equipment.

Regional device-control interfaces also appear between participating traffic centers.

A listed device-control interface does not prove one jurisdiction currently controls another jurisdiction's cameras.

## Atlanta Traffic Control Center

The City of Atlanta operates its own transportation-control systems.

The Atlanta TCC appears in the regional traffic-management architecture as an interface with GDOT TMC.

Atlanta transportation systems include:

* traffic signals
* cameras
* traffic detectors
* communications equipment

The architecture supports regional coordination between Atlanta and GDOT.

This is separate from APD's [[Video Integration Center]].

## County + municipal systems

Counties and municipalities operate their own traffic cameras and ITS infrastructure.

The regional architecture provides a framework for those local systems to exchange information with GDOT and neighboring jurisdictions.

This creates a regional transportation-video environment without requiring every camera to belong to GDOT.

## Gwinnett County

The regional ITS project inventory includes several Gwinnett camera projects.

One project called for upgrading approximately **180 CCTV cameras** to:

* Ethernet-capable
* high-definition
* IP-based

camera systems.

Other Gwinnett projects document:

* expanded camera coverage
* additional fiber
* CCTV at major intersections
* traffic-signal communications

These are transportation ITS cameras.

## MARTA

MARTA systems also appear in the broader regional ITS architecture.

Transit-related integrations can involve:

* transit operations
* traveler information
* parking information
* traffic-management coordination
* emergency information

MARTA's police surveillance network is separately documented at [[MARTA Surveillance Network]].

An ITS interface involving MARTA should not automatically be treated as MARTA Police camera access.

## Hartsfield-Jackson

The architecture includes airport transportation systems.

One documented architecture flow connects:

* airport parking systems
* parking information
* GDOT TMC
* traveler-information systems

This is separate from the airport's biometric systems documented at [[Hartsfield-Jackson Biometrics]].

## Georgia 511

Georgia 511 is part of the regional traveler-information environment.

The architecture documents GDOT TMC providing:

* traffic images
* incidents
* road conditions

to the 511 system.

This creates a public-facing output from parts of the traffic-monitoring network.

## Public safety

Federal rules specifically contemplate public-safety agency participation in regional ITS architecture development.

Atlanta's architecture includes public-safety relationships involving transportation incidents, emergency information, and roadway operations.

That can include organizations such as:

* police
* fire
* emergency management
* transportation incident responders

This does not mean every public-safety agency automatically receives direct live camera access.

## Emergency management

Traffic-management systems are also designed to support emergency operations.

GDOT's TMC interfaces with broader emergency-management functions, and the regional architecture includes information sharing for:

* incidents
* emergencies
* road closures
* evacuation
* roadway conditions

See: [[Federal and Regional Integration]]

## Federal requirement

The Atlanta Regional ITS Architecture is not simply an optional regional diagram.

Federal ITS regulations require regional architecture for regions implementing covered ITS projects.

**23 CFR 940.9** requires a regional ITS architecture to identify:

* participating agencies
* roles and responsibilities
* operational agreements
* functional requirements
* planned and existing interfaces
* information exchanges
* interoperability standards
* project sequencing

The rule specifically says participation should include, where appropriate:

* highway agencies
* public-safety agencies
* transit operators
* state motor-carrier agencies
* other operating agencies

## Federally funded ITS projects

**23 CFR 940.11** applies additional requirements to ITS projects funded with Highway Trust Fund money.

Those projects must use systems-engineering analysis.

Their final design must accommodate applicable:

* interface requirements
* information exchanges

identified in the regional ITS architecture.

This is why federal transportation funding can drive interoperability between regional transportation systems.

## What federal requirements do not say

The federal rules do **not** say:

* cities must install surveillance cameras beside every federally funded highway
* CCTV is required as the only way to monitor highways
* DHS must receive Atlanta traffic-camera video
* federal funding gives federal agencies unrestricted camera access
* police must receive access to every traffic camera

The regulations require architecture, systems engineering, and interoperability for covered ITS projects.

Actual devices and access rules depend on the individual project.

## Historical federal integration effect

Federal ITS requirements help explain why systems operated by different agencies are designed around compatible information exchanges.

That can include:

**camera → local traffic center → regional traffic center**

or:

**incident system → GDOT TMC → traveler information**

The architecture establishes how those integrations should work.

It does not prove that each interface is currently active.

## Relationship to surveillance research

For WhoSurveils, the architecture is useful because it identifies:

* agencies operating cameras
* agencies receiving traffic images
* system-to-system connections
* traffic-control centers
* field surveillance equipment
* communications infrastructure
* planned integrations

It provides leads that can then be verified against:

* contracts
* procurement records
* technical documentation
* agency policies
* current system records

## Relationships

### Atlanta Regional Commission

Maintains the regional ITS planning framework and architecture.

### Georgia Department of Transportation

Operates NaviGAtor and the GDOT Transportation Management Center.

### City of Atlanta

Operates Atlanta transportation-control infrastructure and participates in regional traffic management.

### Counties + municipalities

Operate local TCCs, traffic cameras, sensors, signals, and communications networks.

### MARTA

Participates in regional transportation and traveler-information systems.

### Federal Highway Administration

Establishes federal ITS architecture and systems-engineering requirements.

## Sources

### Atlanta Regional ITS Architecture

Primary regional architecture.

* https://itsarchitecture.atlantaregional.org/

### Architecture Interfaces

Explains that the architecture identifies integration opportunities and interfaces between ITS elements.

* https://itsarchitecture.atlantaregional.org/interfaces.htm

### Regional Traffic Management

Maps GDOT TMC relationships with regional traffic centers and identifies:

* traffic images

* incidents

* road conditions

* device status

* device data

* device-control requests

* https://itsarchitecture.atlantaregional.org/mppdfs/mp_48.pdf

### Operational Concepts

Documents agency roles and distinguishes existing from planned ITS functions.

* https://itsarchitecture.atlantaregional.org/rptpdfs/rptOpsCon_RAD_IT.pdf

### ITS Projects

Regional project inventory including local CCTV expansion and upgrade projects.

* https://itsarchitecture.atlantaregional.org/rptpdfs/rptProjectsListReport_RAD_IT.pdf

### ARC - Transportation Systems Management & Operations

Documents NaviGAtor, 450+ CCTV cameras, video detection, radar, the 2020 architecture update, and regional TSMO planning.

* https://atlantaregional.org/what-we-do/transportation-planning/transportation-technology/transportation-systems-management-operations/

### ARC - Regional ITS Inventory Summary

Documents collection of regional:

* CCTV

* traffic signals

* cabinets

* fiber

* https://cdn.atlantaregional.org/wp-content/uploads/arc-tsmo-regional-inventory-summary.pdf

### ARC - 2026-2027 TSMO / ITS Architecture Update

Documents ARC's current process to update the regional TSMO Plan and ITS Architecture.

* https://procurement.atlantaregional.org/opportunities/atlanta-regional-transportation-systems-management-and-operations-tsmo-plan-and-regional-its-architecture-update/

### 23 CFR 940.9

Federal requirements for regional ITS architectures.

* https://www.law.cornell.edu/cfr/text/23/940.9

### 23 CFR 940.11

Federal systems-engineering and interface requirements for Highway Trust Fund-funded ITS projects.

* https://www.law.cornell.edu/cfr/text/23/940.11

See: [[Sources of Interest]]

## Open leads

* Current 2026-2027 architecture update
* Current Atlanta TCC system inventory
* Atlanta TCC camera count
* Atlanta TCC camera locations
* Atlanta TCC camera models
* Current Atlanta ↔ GDOT image-sharing interface
* Current Atlanta ↔ GDOT camera-control permissions
* Current county camera-sharing permissions
* Current RNET architecture
* Current NaviGAtor account permissions
* Current law-enforcement NaviGAtor access
* Current fire/EMS NaviGAtor access
* Current GEMA interfaces
* Current MARTA ITS interfaces
* Current airport ITS interfaces
* Current regional CCTV inventory
* Current fiber topology
* Current device-control agreements
* Current regional ITS MOUs
* Current cybersecurity requirements
* Current federal funding for regional ITS projects
