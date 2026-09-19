# Georgia Department of Transportation

* **Role:** Operator / access holder
* **Known systems:** [[GDOT NaviGAtor]], Transportation Management Center(TMC), Georgia 511, roadway CCTV, video detection, traffic sensors, drone imagery
* **Primary area:** Georgia state highways and interstates, including Metro Atlanta

## Transportation Management Center

GDOT operates the state Transportation Management Center(TMC) in Atlanta.

The TMC monitors roadways and intersections using:

* CCTV
* traffic cameras
* video detection
* radar and roadway sensors
* road weather sensors
* aerial drone imagery
* traffic and incident data

GDOT says the TMC monitors roadways throughout the year and expands its role during emergencies.

The TMC also supports:

* Georgia 511
* dynamic message signs
* HERO
* CHAMP
* incident response
* emergency traffic routing

During major hazards, the TMC can serve as backup to the One Georgia Call Center / State Operations Center.

See: [[GDOT NaviGAtor]]

## NaviGAtor

[[GDOT NaviGAtor]] is GDOT's statewide Intelligent Transportation System(ITS) and traffic-management network.

The system was developed around the 1996 Atlanta Olympics and is operated through the TMC.

NaviGAtor collects traffic information from field equipment and sends that information back to operators and traveler-information systems.

Documented equipment includes:

* CCTV cameras
* video detection systems
* radar detectors
* ramp meters
* dynamic message signs
* traffic detectors
* road weather sensors
* connected-vehicle infrastructure

ARC currently describes NaviGAtor as using **more than 450 CCTV cameras** to monitor traffic in Atlanta and the surrounding region.

## CCTV

CCTV is one of the main visual monitoring systems used by GDOT.

GDOT's historical ITS documentation describes full-color CCTV cameras with:

* pan
* tilt
* zoom
* real-time video transmission to the TMC

The cameras are used to:

* verify incidents
* monitor traffic
* dispatch HERO units
* request emergency resources
* support traffic management

Historical GDOT documentation described CCTV cameras positioned roughly every mile along major Metro Atlanta interstates.

That spacing is historical and should not be treated as the current camera layout.

See: [[Cameras]]

## Video detection

GDOT also uses Video Detection Systems(VDS).

VDS cameras are used primarily for traffic measurements rather than the same role as operator-viewed CCTV.

Documented uses include:

* vehicle speed
* traffic volume
* travel time calculations
* congestion monitoring

Historical GDOT documentation described VDS cameras roughly every one-third mile along many major Atlanta-area interstates.

See: [[Hardware Inventory]]

## Drone imagery

GDOT currently says its TMC monitors roadways and intersections using both CCTV and **aerial drone imagery**.

GDOT has also documented drone use in traffic incident management.

Drone operations should be tracked separately from the fixed NaviGAtor camera network.

See: [[Cameras]]

## Regional connections

GDOT's TMC is one of the main hubs in the [[Atlanta Regional ITS]] architecture.

The current architecture lists the GDOT TMC as an **existing** system.

Documented interfaces include:

* Atlanta TCC
* Atlanta field equipment
* Fulton TCC
* DeKalb TCC
* Cobb TCC
* Gwinnett TCC
* county E911 centers
* municipal 911 centers
* Georgia State Patrol dispatch
* GEMA
* MARTA bus dispatch
* MARTA rail control
* MARTA parking operations
* Hartsfield-Jackson parking equipment
* county and municipal traffic systems
* GDOT 511
* GDOT field equipment

The architecture also documents regional exchanges involving:

* traffic images
* traffic detector data
* incident information
* road network conditions
* device status
* device-control requests

Some architecture connections are marked existing and others planned.

A listed interface does not automatically mean every connected organization has unrestricted access to every GDOT camera.

See:

* [[Atlanta Regional ITS]]
* [[Metro Atlanta Surveillance Integration]]

## Atlanta traffic systems

The Atlanta Regional ITS Architecture separately identifies a City of Atlanta Traffic Control Center(Atlanta TCC).

Regional traffic-management diagrams document exchanges involving GDOT TMC, Atlanta TCC, and other regional traffic centers.

The architecture includes traffic images as one of the information types exchanged through regional traffic-management systems.

This is transportation-system integration and should be kept separate from [[Operation Shield]] unless a record documents a direct connection.

## Field equipment control

The regional ITS architecture documents GDOT TMC control over GDOT field equipment.

Documented functions include:

* traffic detector control
* signal control
* roadway warning control
* video surveillance control
* dynamic signage
* traffic monitoring

The architecture also documents some GDOT interaction with municipal field equipment.

## Georgia 511

GDOT operates Georgia 511 as the public traveler-information side of the network.

511 receives information from NaviGAtor and regional traffic systems, including:

* incidents
* road conditions
* travel times
* traffic images
* construction information

GDOT also exposes roadway camera information through public-facing systems.

GDOT maintains a GIS layer specifically identified as **CCTV Camera**.
<img width="465" height="512" alt="image" src="https://github.com/user-attachments/assets/d779ca89-c592-49e0-bb89-bd2d548660cc" />

## Road weather sensors

GDOT operates a Road Weather Information System(RWIS).

Current GDOT winter-weather material lists **57 sensor locations statewide**.

The sensors collect information used to monitor and predict roadway conditions such as:

* temperature
* precipitation
* wind
* ice

These sensors are part of GDOT's wider roadway-monitoring system but are not cameras.

## Federal ITS requirements

GDOT's ITS network operates within federal transportation requirements.

**23 CFR Part 940** applies systems-engineering and regional ITS architecture requirements to qualifying federally funded ITS projects.

The [[Atlanta Regional ITS]] architecture states that it was developed to conform with FHWA Rule 940.

**23 CFR Part 511** separately requires states to maintain real-time traffic and travel information programs.

Neither rule requires CCTV as the only way to meet those requirements.

Federal ITS funding or interoperability requirements also do not by themselves establish DHS access to GDOT camera feeds.

See: [[Federal and Regional Integration]]

## Relationships

### Atlanta Regional Commission

ARC maintains the regional ITS architecture and documents NaviGAtor's role in Metro Atlanta traffic management.

### City of Atlanta

Atlanta's Traffic Control Center and field equipment appear in the regional ITS architecture with interfaces to GDOT systems.

### Georgia State Patrol

The regional architecture documents interfaces between GDOT traffic-management systems and Georgia State Patrol dispatch.

### GEMA

The regional architecture documents GEMA as an interface to the GDOT TMC.

### MARTA

The regional architecture includes MARTA bus, rail, paratransit, and parking systems among GDOT TMC interfaces.

### County + municipal agencies

GDOT's regional architecture includes traffic control centers, E911 centers, and public-safety systems across Metro Atlanta.

## Sources

### GDOT - Resiliency / Traffic Management Center

Current GDOT description of the TMC.

Documents roadway and intersection monitoring through CCTV and aerial drone imagery, emergency operations, 511, HERO, CHAMP, and the TMC's backup role for the State Operations Center.

* https://www.dot.ga.gov/GDOT/Pages/Resiliency.aspx

### ARC - Transportation Systems Management & Operations

Current ARC description of NaviGAtor.

Documents video detection, radar, regional traffic management, and more than 450 CCTV cameras.

* https://atlantaregional.org/what-we-do/transportation-planning/transportation-technology/transportation-systems-management-operations/

### Atlanta Regional ITS Architecture - GDOT TMC

Current architecture entry for the GDOT Transportation Management Center.

Identifies the system as existing and lists regional interfaces.

* https://itsarchitecture.atlantaregional.org/element.htm?id=1

### Atlanta Regional ITS Architecture

Regional ITS system architecture.

* https://itsarchitecture.atlantaregional.org/

### Atlanta Regional ITS - Regional Traffic Management

Documents regional exchanges including traffic images, road-network conditions, incident information, device status, and device-control requests.

* https://itsarchitecture.atlantaregional.org/mppdfs/mp_84.pdf

### Atlanta Regional ITS - GDOT Traffic Signal Control

Documents traffic images flowing from field equipment to GDOT TMC and GDOT video-surveillance control of field equipment.

* https://itsarchitecture.atlantaregional.org/spinstance.htm?id=TM03-01

### GDOT - Georgia DOT Fact Book

Historical ITS description.

Documents NaviGAtor, the Atlanta TMC, CCTV, VDS, ramp meters, dynamic message signs, and the different roles of CCTV and video detection.

* https://www.dot.ga.gov/PartnerSmart/Public/Documents/publications/FactBook/GeorgiaDOT-FactBook.pdf

### GDOT - NaviGAtor research

Historical technical documentation for NaviGAtor.

Documents PTZ surveillance cameras, machine-vision cameras, traffic monitoring, and historical system counts.

* https://www.dot.ga.gov/BuildSmart/ResearchDocuments/10-03.pdf

### GDOT - CCTV GIS layer

GDOT enterprise GIS service exposing the statewide CCTV camera layer.

* https://enterprisegis.dot.ga.gov/hosting/rest/services/web_trafficcameras/MapServer/layers

## Open leads

* Current statewide CCTV count
* Current Metro Atlanta CCTV count
* Current CCTV manufacturer / model inventory
* Exact current camera locations
* Current VDS count
* Current drone fleet and operating policy
* Drone video retention
* Current NaviGAtor software / ATMS vendor
* Current video retention policy
* Which agencies currently receive live GDOT video
* Which agencies can control GDOT or municipal cameras
* Atlanta TCC / GDOT TMC current sharing agreement
* GDOT / GEMA current video-sharing rules
* GDOT / Georgia State Patrol current video-sharing rules
* Current federal grant funding for Atlanta-area ITS
* Current cybersecurity / access-control documentation
* Current ALPR use, if any, within GDOT systems
