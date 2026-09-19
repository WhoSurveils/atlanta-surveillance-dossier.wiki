# GDOT NaviGAtor

* **Operator:** [[Georgia Department of Transportation]]
* **Primary monitoring center:** GDOT Transportation Management Center(TMC)
* **Type:** Statewide Intelligent Transportation System(ITS)
* **Known systems:** CCTV, video detection, radar, traffic sensors, Georgia 511, dynamic message signs, HERO, connected-vehicle infrastructure

## Overview

NaviGAtor is GDOT's traffic monitoring and management network.

The system is controlled through GDOT's Transportation Management Center in Atlanta.

NaviGAtor collects roadway information from cameras, sensors, traffic systems, and incident reports and sends information back out through:

* Georgia 511
* dynamic message signs
* traffic-management centers
* HERO
* emergency response
* regional traffic systems

ARC describes NaviGAtor as using:

* video detection
* radar detectors
* more than **450 CCTV cameras**

to monitor Atlanta and the surrounding region. ([atlantaregional.org](https://atlantaregional.org/what-we-do/transportation-planning/transportation-technology/transportation-systems-management-operations/))

## Transportation Management Center

The GDOT Transportation Management Center is in Atlanta.

GDOT currently says the TMC monitors roadways and intersections using:

* CCTV
* aerial drone imagery
* roadway sensors
* traffic information
* incident information

The TMC operates throughout the year and expands its role during major emergencies.

Information from the TMC also supports:

* Georgia 511
* dynamic message signs
* HERO
* CHAMP
* emergency traffic routing

During major hazards, GDOT says the TMC can serve as backup to the State Operations Center. ([dot.ga.gov](https://www.dot.ga.gov/GDOT/Pages/Resiliency.aspx))

## CCTV

CCTV cameras give TMC operators live roadway video.

Historical GDOT documentation describes the cameras as full-color PTZ systems capable of:

* pan
* tilt
* zoom
* real-time video transmission

Operators use the video to:

* confirm crashes
* identify congestion
* verify roadway conditions
* dispatch HERO
* request emergency resources

Historical GDOT material described CCTV placement at roughly one-mile intervals along many major Metro Atlanta interstates.

That spacing is historical and should not be treated as the current camera layout. ([dot.ga.gov](https://www.dot.ga.gov/PartnerSmart/Public/Documents/publications/FactBook/GeorgiaDOT-FactBook.pdf))

## Current camera data

GDOT currently publishes a GIS service specifically for **CCTV Camera** locations.

The layer includes point locations and device names for GDOT traffic cameras.

This provides a current machine-readable source for tracking the camera network.

* https://enterprisegis.dot.ga.gov/hosting/rest/services/web_trafficcameras/MapServer/layers

See: [[Cameras]]

## Video Detection Systems

Video Detection Systems(VDS) are separate from operator-viewed CCTV.

VDS cameras are used to collect traffic information such as:

* speed
* volume
* congestion
* travel time

Historical GDOT documentation described VDS cameras at roughly one-third-mile intervals along many major Metro Atlanta interstates.

That deployment pattern is historical.

## Traffic images

The current [[Atlanta Regional ITS]] architecture documents **traffic images** flowing from GDOT field equipment into the GDOT TMC.

The same architecture documents GDOT TMC sending **video surveillance control** back to GDOT field equipment. ([itsarchitecture.atlantaregional.org](https://itsarchitecture.atlantaregional.org/spinstance.htm?id=TM03-01))

The documented flow is:

**GDOT field camera → traffic image → GDOT TMC**

and:

**GDOT TMC → video surveillance control → GDOT field camera**

## Municipal cameras

The current ITS architecture also includes municipal field equipment.

It shows planned flows for:

**municipal field equipment → traffic images → GDOT TMC**

and:

**GDOT TMC → video surveillance control → municipal field equipment**

The architecture distinguishes planned and existing connections.

A planned flow should not be treated as a current live connection. ([itsarchitecture.atlantaregional.org](https://itsarchitecture.atlantaregional.org/spinstance.htm?id=TM03-01))

## Regional video sharing

NaviGAtor is connected to traffic-management centers throughout Metro Atlanta.

The current Regional Traffic Management architecture includes:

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
* Cherokee TCC
* Cobb TCC
* DeKalb TCC
* Douglas TCC
* Fayette TCC
* Forsyth TCC
* Fulton TCC
* Gwinnett TCC
* Henry TCC
* Paulding TCC
* Rockdale TCC

The architecture documents exchanges including:

* traffic images
* incident information
* road-network conditions
* device data
* device status
* device-control requests

The architecture notes that most counties and municipalities are on **RNET or NaviGAtor**, but the exact connections vary. ([itsarchitecture.atlantaregional.org](https://itsarchitecture.atlantaregional.org/mppdfs/mp_38.pdf))

See: [[Metro Atlanta Surveillance Integration]]

## Atlanta Traffic Control Center

The City of Atlanta has its own Traffic Control Center(Atlanta TCC).

The regional ITS architecture includes Atlanta TCC in the regional traffic-management environment with GDOT TMC.

Traffic images are among the information types exchanged through the regional architecture.

This is a transportation-monitoring relationship.

It should not automatically be treated as an [[Operation Shield]] connection.

## Georgia 511

Georgia 511 is the public-facing information system connected to NaviGAtor.

The current regional architecture documents GDOT TMC sending:

* incident information
* road-network conditions
* traffic images

to the **GDOT 511 System**. ([itsarchitecture.atlantaregional.org](https://itsarchitecture.atlantaregional.org/spinstance.htm?id=TI01-01))

The system makes traffic information available to drivers through web, phone, and other traveler-information services.

## HERO

NaviGAtor video supports GDOT's Highway Emergency Response Operators(HERO).

HERO operates in Metro Atlanta.

GDOT currently reports:

* **32 monitored routes**
* **382 patrol miles**
* **82 active operators**

for FY2025.

CCTV allows TMC operators to verify incidents and dispatch roadway assistance. ([dot.ga.gov](https://www.dot.ga.gov/GDOT/Pages/HERO.aspx))

## Road weather sensors

NaviGAtor also connects with GDOT's wider roadway-monitoring infrastructure.

GDOT currently documents a Road Weather Information System(RWIS) with sensors used to monitor:

* temperature
* precipitation
* wind
* ice

GDOT also says additional NaviGAtor cameras are used during winter-weather operations. ([dot.ga.gov](https://www.dot.ga.gov/GDOT/pages/WinterWeather.aspx))

## Drone imagery

Fixed cameras are not the only visual source used by the TMC.

GDOT currently says the TMC monitors roads and intersections using **aerial drone imagery** in addition to CCTV.

The drone system should be tracked separately from NaviGAtor's fixed CCTV inventory.

## Federal requirements

NaviGAtor operates inside the federal ITS framework.

Qualifying federally funded ITS projects are subject to **23 CFR Part 940**, including regional architecture and systems-engineering requirements.

Federal regulations also require real-time traffic information programs under **23 CFR Part 511**.

Those rules do not require CCTV as the only monitoring technology.

Federal transportation funding also does not automatically give DHS access to NaviGAtor video.

See:

* [[Atlanta Regional ITS]]
* [[Federal and Regional Integration]]

## History

NaviGAtor was developed in preparation for the **1996 Atlanta Olympics**.

The Atlanta TMC opened for operation in 1996.

The system has expanded from a Metro Atlanta ITS network into a wider statewide traffic-management platform.

Historical device counts should remain dated.

For example, GDOT's FY2003 report listed:

* 1,223 VDS cameras
* 522 CCTV cameras
* 100 changeable message signs
* five ramp meters
* 48 weather stations

Those figures describe the system at that time and are not the current inventory. ([dot.ga.gov](https://www.dot.ga.gov/PartnerSmart/Public/Documents/publications/Annual%20Report/annualreport2003_FINAL.pdf))

## Relationships

### Georgia Department of Transportation

Owner and operator.

### Atlanta Regional Commission

Maintains the regional ITS architecture and coordinates regional transportation planning.

### City of Atlanta

Atlanta TCC participates in the regional traffic-management architecture with GDOT.

### County + municipal TCCs

Exchange traffic images, incident information, road conditions, and device information through the regional architecture.

### Georgia 511

Receives traffic images and traveler information from GDOT TMC.

### HERO

Uses TMC information and camera verification for incident response in Metro Atlanta.

### Georgia State Patrol

Appears in the broader regional ITS architecture as a public-safety interface with GDOT systems.

### GEMA

Appears as a regional emergency-management interface with the GDOT TMC.

## Sources

### ARC - Transportation Systems Management & Operations

Current ARC description of NaviGAtor.

Documents more than 450 CCTV cameras, video detection, radar, and regional traffic-management functions.

* https://atlantaregional.org/what-we-do/transportation-planning/transportation-technology/transportation-systems-management-operations/

### GDOT - Resiliency / Transportation Management Center

Current GDOT description of TMC monitoring through CCTV and aerial drone imagery.

* https://www.dot.ga.gov/GDOT/Pages/Resiliency.aspx

### Atlanta Regional ITS - GDOT Traffic Signal Control

Documents existing GDOT traffic-image flows and video-surveillance control.

* https://itsarchitecture.atlantaregional.org/spinstance.htm?id=TM03-01

### Atlanta Regional ITS - Regional Traffic Management

Documents regional TCC connections, traffic-image exchange, road conditions, incident information, and device-control requests.

* https://itsarchitecture.atlantaregional.org/mppdfs/mp_38.pdf

### Atlanta Regional ITS - GDOT 511

Documents traffic images, incidents, and road conditions flowing from GDOT TMC to Georgia 511.

* https://itsarchitecture.atlantaregional.org/spinstance.htm?id=TI01-01

### GDOT - CCTV GIS

Current GDOT CCTV camera GIS layer.

* https://enterprisegis.dot.ga.gov/hosting/rest/services/web_trafficcameras/MapServer/layers

### GDOT Fact Book

Historical technical description of the TMC, NaviGAtor, CCTV, VDS, ramp meters, and traveler-information systems.

* https://www.dot.ga.gov/PartnerSmart/Public/Documents/publications/FactBook/GeorgiaDOT-FactBook.pdf

### GDOT - FY2003 Annual Report

Historical NaviGAtor inventory.

* https://www.dot.ga.gov/PartnerSmart/Public/Documents/publications/Annual%20Report/annualreport2003_FINAL.pdf

### GDOT - HERO

Current HERO routes, operators, patrol mileage, mission, and funding.

* https://www.dot.ga.gov/GDOT/Pages/HERO.aspx

### GDOT - Winter Weather

Current NaviGAtor winter-weather monitoring and Road Weather Information System documentation.

* https://www.dot.ga.gov/GDOT/pages/WinterWeather.aspx

See: [[Sources of Interest]]

## Open leads

* Current total CCTV count
* Current Metro Atlanta CCTV count
* Current VDS count
* Exact current camera models
* Camera manufacturer inventory
* Current NaviGAtor ATMS vendor
* Current video retention
* Current camera access logs
* Current agency access list
* Atlanta TCC current camera-sharing permissions
* County TCC current camera-sharing permissions
* Current RNET architecture
* Current municipal camera-control permissions
* Current GDOT drone fleet
* Drone video retention
* Current 511 camera publication rules
* Current private traffic-data-provider integrations
* Current cybersecurity controls
* Current federal funding by NaviGAtor project
