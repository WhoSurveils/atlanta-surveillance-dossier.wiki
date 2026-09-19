# Network and Cellular Hardware

* **Scope:** Communications infrastructure used to move surveillance, sensor, and public-safety data in Atlanta
* **Documented technologies:** Fiber, wireless mesh, 4G/cellular, radio, satellite, IP networking
* **Known equipment families:** Motorola XTS/APX radios, FususCORE, unidentified mobile-surveillance radio transmitters
* **Important boundary:** A vendor partnership or supported communications method does not prove that a particular modem, carrier, frequency, or router is deployed in Atlanta

Atlanta's surveillance systems depend on communications networks connecting cameras and sensors to monitoring centers and field users.

Documented transport methods include:

* fiber
* wireless mesh
* cellular
* conventional/public-safety radio
* IP networks
* satellite
* direct wired connectivity

The exact communications hardware is often less well documented than the cameras and sensors attached to it.

---

# Operation Shield

Historical [[Operation Shield]] documentation provides one of the clearest descriptions of Atlanta's early camera backhaul.

Axis states that participating video reached Atlanta's surveillance environment using a combination of:

* wireless mesh
* fiber
* 4G connections

Video was then streamed into secure cloud storage and made available through the integrated surveillance environment.

## Historical architecture

A simplified historical path was:

**camera**

→ **fiber / wireless mesh / 4G**

→ **cloud or integrated video environment**

→ **Video Integration Center**

This architecture allowed Atlanta to integrate cameras from many organizations without requiring every camera to use one physical City network.

See:

* [[Operation Shield]]
* [[Video Integration Center]]

---

# 2018 network separation

Atlanta's 2018 cyberattack caused APD to reconsider how surveillance systems connected to the municipal network.

Axis reports that APD disconnected systems feeding the City network and VIC after the attack.

Atlanta subsequently moved the public/private camera environment toward cloud-based Fusus architecture.

This is an important distinction between:

**older direct/network integration**

and:

**later cloud-mediated Fusus integration**

---

# Connect Atlanta

[[Connect Atlanta]] uses Axon Fusus to integrate cameras without requiring all participating systems to connect directly to Atlanta's municipal network.

The Fusus architecture can place an appliance at the participating camera site and move selected video into the cloud platform.

See:

* [[Fusus]]
* [[Axon Fusus]]

---

# FususCORE

FususCORE is the principal documented edge-integration appliance used by Connect Atlanta.

It connects compatible existing camera systems to the Fusus environment.

Documented Atlanta deployments include:

* private Connect Atlanta integrations
* APD mobile surveillance trailers

The exact Atlanta inventory remains unresolved.

Open questions include:

* hardware revision
* Ethernet interfaces
* local storage
* processor
* radio interfaces
* WAN configuration
* quantities deployed

---

# Cellular-connected Axis cameras

Axis's 2023 Atlanta case study specifically says the City could scale Axis cameras because the cameras performed effectively over:

**cellular networks**

Axis attributes this partly to its Zipstream compression technology reducing video bandwidth requirements.

That establishes cellular transport as part of Atlanta's modern fixed-camera environment.

It does **not** establish:

* which carrier
* which modem
* which router
* which LTE bands
* which APN
* whether every camera uses cellular service

---

# Mobile Surveillance Trailers

Atlanta's [[Mobile Surveillance Trailers]] require wireless connectivity because they are intended to operate in temporary locations without permanent network infrastructure.

Axis documents later Compass-built trailers containing:

* FususCORE
* a radio transmitter

for streaming video into Atlanta's surveillance network.

## Documented path

**Axis cameras / LPR**

↓

**FususCORE**

↓

**radio transmitter**

↓

**remote network**

↓

**Fusus**

↓

**APD / VIC**

The existence of the radio transmitter is confirmed.

Its exact hardware remains unknown.

---

# Trailer radio hardware

Currently unresolved:

* transmitter manufacturer
* transmitter model
* cellular modem
* cellular router
* carrier
* SIM/eSIM
* LTE bands
* 5G capability
* antenna system
* Wi-Fi capability
* public-safety-band radio capability
* encryption configuration

Do not infer those from Compass's general vendor partnerships.

---

# Compass connectivity ecosystem

[[Compass Security Solutions]] currently lists technology partners including:

* Cradlepoint
* Verizon
* T-Mobile
* FirstNet
* Dejero
* Antaira
* Semtech
* Axon / Fusus
* Axis Communications

Compass also identifies its Atlanta mobile surveillance trailers as a law-enforcement use case.

These relationships establish technologies Compass can integrate.

They do **not** prove that an APD trailer contains:

* a Cradlepoint router
* a FirstNet SIM
* a Verizon modem
* a T-Mobile modem
* a Dejero bonding system

without an Atlanta-specific record.

---

# FirstNet

FirstNet appears in Compass's current technology-partner ecosystem.

Current reviewed records do not establish an APD mobile-surveillance trailer using FirstNet.

Status:

**VENDOR RELATIONSHIP CONFIRMED / ATLANTA DEVICE USE UNVERIFIED**

---

# Cradlepoint

Compass also identifies Cradlepoint as a technology partner.

Cradlepoint equipment is commonly used for cellular WAN connectivity, but current reviewed Atlanta sources do not identify a Cradlepoint model on an APD trailer.

Status:

**POSSIBLE INTEGRATION / ATLANTA MODEL UNVERIFIED**

---

# Verizon + T-Mobile

Compass identifies both:

* Verizon
* T-Mobile

as technology partners.

No reviewed Atlanta-specific trailer source establishes which carrier currently provides APD trailer connectivity.

Do not select one based solely on Compass's vendor list.

---

# Connect Radio

Atlanta's [[Connect Radio]] network is a separate communications system connecting:

* private security
* Atlanta 911
* APD patrol personnel

The Atlanta Police Foundation administratively manages the system.

Connect Radio dates to **1990** and was formerly known as COMNET ATL.

It is a communications network, not a camera network.

---

# Connect Radio hardware

APF currently identifies several compatible radio families.

## Preferred radio

APF says its preferred radio, and the unit it sells directly, is:

**Motorola XTS 5000 Model 2**

## Other documented compatible radios

APF specifically identifies:

* Motorola XTS 1500
* Motorola APX 900
* Motorola APX 1000

It also says many digital radios from:

* Motorola
* EF Johnson
* Harris

can be compatible with the network.

This is one of the clearest exact communications-hardware inventories in the Atlanta dossier.

---

# Connect Radio programming

A radio cannot simply be tuned to the network and used.

APF states that participating radios must be physically programmed by a technician at the Atlanta 911 center.

Connect is generally programmed to:

**Channel 1**

unless the user's existing radio configuration requires otherwise.

The system should therefore be understood as a managed public-safety communications environment rather than an open radio channel.

---

# P25 identifiers

Connect Radio documentation specifically refers to a:

**P25 identification number**

associated with each subscriber radio.

APF says each subscriber also has:

* radio serial number
* call sign
* alias
* identification number

When a Connect user transmits, the Atlanta 911 system can display identifying information associated with that radio to the dispatcher.

This confirms P25-based identity management within the Connect environment.

---

# Connect Radio + Atlanta 911

Connect Radio is patched into Atlanta's 911 environment.

APF says a dispatcher monitors the Connect network.

A participating private-security user can therefore communicate directly into the APD/911 communications workflow.

The documented path is:

**private security radio**

↓

**Connect Radio**

↓

**Atlanta 911 dispatcher**

↓

**APD**

This is a public/private integration mechanism separate from camera sharing.

---

# Connect Radio and major events

Connect Radio also supports major-event information sharing.

APF says the Connect frequency can be used by APD and Atlanta's Ambassador Force to send public-safety information to the subscriber network during major events.

For some planned events, an Atlanta Downtown Improvement District representative can be embedded in an APD Joint Operations Center and relay information to Connect subscribers.

This is another example of temporary/event-specific public-private integration.

---

# MARTA Mobile Command Vehicle

MARTA Police operates a mobile command vehicle with unusually well-documented communications capabilities.

MARTA describes the **45-foot Mobile Command Vehicle** as capable of operating through:

* satellite
* cellular
* direct connectivity

The vehicle also includes:

* MARTA CCTV access
* VoIP
* external camera views
* 40-foot mast
* 24-hour generator

The vehicle cost approximately:

**$1.2 million**

and entered service in 2017.

See: [[MARTA Surveillance Network]]

---

# MARTA connectivity model

The Mobile Command Vehicle can therefore act as a remotely deployed extension of MARTA's command infrastructure.

A simplified path can be:

**MARTA cameras / systems**

↓

**satellite / cellular / direct network**

↓

**Mobile Command Vehicle**

↓

**MARTA Police / Emergency Management**

MARTA also describes the vehicle as capable of serving as a backup police communications center.

---

# MARTA exact communications hardware

Current reviewed records do not identify:

* satellite terminal manufacturer
* satellite service provider
* cellular modem
* cellular carrier
* router
* antennas
* radio system
* network-switch models

Status:

**CONNECTIVITY METHODS CONFIRMED / HARDWARE UNVERIFIED**

---

# GDOT NaviGAtor

[[GDOT NaviGAtor]] depends heavily on fixed communications infrastructure connecting field ITS devices with GDOT's Transportation Management Center.

Regional architecture records document information flows involving:

* traffic images
* traffic detector data
* signal status
* device configuration
* video-surveillance control

between field equipment and the GDOT TMC.

---

# Fiber infrastructure

Fiber is a major component of Metro Atlanta's ITS network.

ARC's project inventory repeatedly documents:

* underground fiber-optic communications
* network equipment
* IP-based CCTV cameras
* traffic-signal network connections

in regional ITS expansion projects.

This is transportation communications infrastructure rather than a police-camera system.

---

# Regional traffic network

The Atlanta Regional ITS Architecture documents regional traffic-management exchanges among GDOT and multiple traffic-control centers.

The architecture notes that many counties and municipalities are connected through:

* RNET
* NaviGAtor

although exact connections vary.

Documented exchanged information can include:

* traffic images
* incident information
* device status
* road-network conditions
* device-control requests

This describes transportation-system interoperability.

It does not prove that APD, DHS, or other law-enforcement agencies have standing access to those networks.

---

# GDOT 511

GDOT's regional architecture also documents traffic-image flows from the TMC into the:

**GDOT 511 System**

along with:

* incident information
* roadway conditions

This is another example of surveillance imagery being redistributed for a transportation purpose rather than a criminal-investigation purpose.

---

# Connected vehicle infrastructure

The regional ITS architecture also includes:

**GDOT Connected Vehicle RSE**

Roadside equipment can exchange data with:

* GDOT field equipment
* GDOT TMC
* vehicles

for applications such as queue warnings and traffic information.

This infrastructure should remain separate from police surveillance unless an independent source establishes a law-enforcement connection.

---

# Fiber vs. cellular

Atlanta's surveillance systems use both fixed and wireless networking.

## Fiber

Useful for:

* permanent camera networks
* traffic systems
* high-bandwidth fixed infrastructure

## Cellular

Useful for:

* mobile trailers
* cameras without nearby City fiber
* rapidly deployable devices
* field access

## Satellite

Documented particularly on:

* MARTA Mobile Command Vehicle

## Radio

Documented particularly on:

* Connect Radio
* mobile surveillance trailer transmitter

Each has a different role.

---

# Cloud networking

Atlanta's move to Fusus shifted some surveillance-networking functions away from direct City-network integration.

The current architecture can include:

**camera/site**

→ **local network**

→ **FususCORE**

→ **Internet/WAN**

→ **Fusus cloud**

→ **authorized user**

Axis describes this as a major architectural change following Atlanta's 2018 cyberattack.

---

# Field access

Axis says authorized APD users can access Fusus video from:

* desktops
* patrol cars
* laptops
* mobile phones

This means the network edge is not limited to the VIC.

The source does not identify:

* cellular carrier used by APD devices
* VPN architecture
* MDM platform
* authentication method
* encryption keys
* network segmentation

Those remain open.

---

# Network-security boundaries

Public documentation reviewed so far does not establish enough information to map Atlanta's internal network topology.

The dossier should not infer:

* internal IP ranges
* VPN endpoints
* firewall vendors
* credentials
* APNs
* authentication secrets
* private radio keys
* encryption keys

without an appropriate public source and a clear public-interest reason.

The useful research goal is identifying:

* vendor
* equipment type
* ownership
* system relationships
* communications method
* procurement
* interoperability

rather than exposing operational security details.

---

# Confirmed hardware + communications

| System                       | Hardware / transport      | Vendor                   | Status                  |
| ---------------------------- | ------------------------- | ------------------------ | ----------------------- |
| Operation Shield             | Wireless mesh             | Multiple/unknown         | HISTORICALLY CONFIRMED  |
| Operation Shield             | Fiber                     | Multiple/unknown         | CONFIRMED               |
| Operation Shield             | 4G                        | Carrier/hardware unknown | HISTORICALLY CONFIRMED  |
| Connect Atlanta              | Cellular camera transport | Carrier/hardware unknown | CONFIRMED               |
| Connect Atlanta              | FususCORE                 | Axon/Fusus               | CONFIRMED               |
| Mobile trailers              | FususCORE                 | Axon/Fusus               | CONFIRMED               |
| Mobile trailers              | Radio transmitter         | Unknown                  | CONFIRMED TYPE          |
| Connect Radio                | XTS 5000 Model 2          | Motorola                 | CONFIRMED               |
| Connect Radio                | XTS 1500                  | Motorola                 | COMPATIBLE / DOCUMENTED |
| Connect Radio                | APX 900                   | Motorola                 | COMPATIBLE / DOCUMENTED |
| Connect Radio                | APX 1000                  | Motorola                 | COMPATIBLE / DOCUMENTED |
| MARTA Mobile Command Vehicle | Cellular                  | Hardware unknown         | CONFIRMED               |
| MARTA Mobile Command Vehicle | Satellite                 | Hardware unknown         | CONFIRMED               |
| MARTA Mobile Command Vehicle | Direct connection         | Hardware unknown         | CONFIRMED               |
| GDOT / regional ITS          | Fiber                     | Various                  | CONFIRMED               |
| GDOT / regional ITS          | IP network equipment      | Various                  | CONFIRMED               |

---

# What is confirmed

Current evidence establishes:

* Operation Shield historically used wireless mesh, fiber, and 4G
* Connect Atlanta includes cameras operating over cellular networks
* Atlanta mobile surveillance trailers contain FususCORE and a radio transmitter
* Compass partners with Cradlepoint, FirstNet, Verizon, T-Mobile, Dejero, and other communications vendors
* Compass's partner list does not identify APD's exact hardware
* Connect Radio uses P25-associated managed subscriber radios
* Motorola XTS 5000 Model 2 is APF's preferred Connect Radio
* XTS 1500, APX 900, and APX 1000 are also specifically documented
* Connect radios are programmed through Atlanta 911
* MARTA's Mobile Command Vehicle supports satellite, cellular, and direct connectivity
* regional ITS relies heavily on fiber and IP networking
* GDOT exchanges traffic images and device-control information across the regional transportation architecture

---

# What is not established

Current evidence does **not** establish:

* current APD cellular carrier
* exact APD camera modems
* APD camera SIM providers
* mobile-trailer modem/router model
* mobile-trailer carrier
* exact trailer radio transmitter
* FirstNet use on a specific APD trailer
* Cradlepoint use on a specific APD trailer
* current Atlanta 5G surveillance deployment
* LTE/5G bands used by specific cameras
* current wireless-mesh vendor
* exact MARTA MCV cellular hardware
* exact MARTA satellite hardware
* exact GDOT CCTV network-equipment inventory
* law-enforcement access to GDOT's internal ITS network

---

# Sources

## Axis - Operation Shield

Historical source documenting wireless mesh, fiber, and 4G camera connectivity.

## Axis - Connect Atlanta / Fusus

Documents cellular camera performance, cloud migration, Fusus, and field/mobile access.

## Axis - Mobile Surveillance Trailers

Documents FususCORE and radio transmitters on Compass-built Atlanta trailers.

## Compass - Law Enforcement / Government

Documents current technology partners including Cradlepoint, T-Mobile, Verizon, FirstNet, Dejero, Antaira, Axon, and Fusus.

## Compass - Company

Additional current Compass technology-partner documentation.

## Atlanta Police Foundation - Connect Radio

Documents the private-security / Atlanta 911 / APD communications network.

## Atlanta Police Foundation - Connect Radio FAQ

Documents current compatible radio manufacturers/models, APF's preferred XTS 5000 Model 2, pricing, and 911-center programming.

## Atlanta Police Foundation - Connect Radio Basic Training

Documents subscriber identifiers, P25 IDs, channel configuration, 911 display information, and major-event communications.

## MARTA - Mobile Command Vehicle

Documents satellite, cellular, and direct connectivity, MARTA CCTV, VoIP, mast, generator, and mobile command capability.

## MARTA - Special Operations Unit

Documents the Mobile Command Vehicle's emergency, command, intelligence, and backup communications-center roles.

## Atlanta Regional ITS Architecture

Documents GDOT TMC / field-equipment image, detector, configuration, and surveillance-control exchanges.

## Atlanta Regional ITS Project Inventory

Documents fiber-optic communications, IP CCTV, and regional ITS-network expansion.

## Regional Traffic Management Architecture

Documents regional traffic-center exchanges and RNET/NaviGAtor relationships.

See: [[Sources of Interest]]

---

# Open leads

* APD fixed-camera cellular carrier
* APD camera modem manufacturer
* APD camera router manufacturer
* APD camera SIM provider
* APD 4G → LTE → 5G migration history
* Mobile-trailer transmitter manufacturer
* Mobile-trailer transmitter model
* Mobile-trailer router
* Mobile-trailer modem
* Mobile-trailer carrier
* Mobile-trailer antennas
* Mobile-trailer FirstNet use
* Mobile-trailer Cradlepoint use
* FususCORE revisions
* FususCORE interface specifications
* Current Atlanta wireless-mesh vendor
* Historical Operation Shield mesh equipment
* Connect Radio infrastructure vendor
* Connect Radio repeater/site architecture
* Connect Radio current subscriber count
* MARTA MCV modem/router
* MARTA MCV satellite terminal
* MARTA MCV service providers
* GDOT field-network equipment
* GDOT CCTV routers/switches
* regional RNET network architecture
