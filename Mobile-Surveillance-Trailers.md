# Mobile Surveillance Trailers

* **Operator:** [[Atlanta Police Department]]
* **Program partner:** [[Atlanta Police Foundation]]
* **Integrator / manufacturer:** [[Compass Security Solutions]]
* **Known hardware vendors:** [[Axis Communications]], [[Genetec]], Axon/Fusus
* **Known functions:** Mobile video surveillance, LPR, network audio, temporary coverage, Fusus/VIC integration

Atlanta Police Department uses mobile surveillance trailers to extend camera coverage into locations not covered by permanent cameras.

The trailers combine:

* video cameras
* license plate recognition
* network audio
* wireless communications
* solar/battery power
* Fusus integration

They can be moved between neighborhoods, events, temporary police operations, and other locations.

---

# Original deployment

The Atlanta Police Foundation commissioned Compass Security Solutions to build the original documented mobile surveillance trailer deployment.

Axis identifies:

**four mobile surveillance trailers**

in the initial project.

The trailers were intended to supplement permanently installed Operation Shield cameras with rapidly deployable temporary coverage.

## Original hardware

Each original trailer included:

| Vendor                     | Hardware                       | Model / family            | Status     |
| -------------------------- | ------------------------------ | ------------------------- | ---------- |
| Axis Communications        | PTZ network camera             | Exact model not stated    | CONFIRMED  |
| Genetec                    | Automatic license plate reader | AutoVu SharpV             | CONFIRMED  |
| Axis Communications        | Outdoor network speaker        | Exact model not stated    | CONFIRMED  |
| Compass Security Solutions | Mobile trailer platform        | Exact model not stated    | CONFIRMED  |
| Unknown                    | Network equipment              | Exact hardware not stated | UNVERIFIED |
| Unknown                    | Local video storage            | Exact hardware not stated | UNVERIFIED |

Each trailer used a:

**21-foot mast**

and was powered primarily by:

* solar panels
* onboard batteries

Axis said the original system could operate for up to approximately five days without sunlight.

---

# Genetec AutoVu SharpV

The original trailer's LPR is specifically identified as:

**Genetec AutoVu SharpV**

This is an exact model-level identification.

The SharpV operates separately from Atlanta's fixed Flock LPR deployment.

See:

* [[Genetec]]
* [[License Plate Readers]]

Current trailer records do not establish whether every later Compass trailer still uses SharpV.

---

# Video Integration Center

Original trailer video was transmitted to Atlanta's [[Video Integration Center]].

Axis says operators could:

* view the video live
* respond to incidents
* use recorded footage for investigation

The trailer therefore extends Operation Shield into areas where fixed cameras are absent.

---

# Local recording

Axis says the original trailers could also store video locally.

That means the original documented architecture supported both:

**remote live monitoring**

and:

**local recording**

Exact:

* recorder manufacturer
* storage capacity
* retention period
* encryption
* overwrite schedule

remain unresolved.

---

# Later trailer generation

Axis published a later Atlanta case study documenting a more developed Compass trailer design.

The later configuration includes at least:

* two Axis network cameras
* Axis network horn speaker
* license plate reader
* 21-foot mast
* Fusus core
* radio transmitter
* solar power
* larger battery capacity

Compass continued modifying the trailers based on APD field feedback.

---

# Later Axis camera families

Axis identifies later Atlanta trailer camera families as:

* **AXIS Q61 Camera Series**
* **AXIS Q61 PTZ Camera Series**
* **AXIS P37 Series Panoramic Cameras**

Axis says APD wanted a combination of wide-area and zoomed views.

The later trailers use different panoramic configurations depending on expected lighting conditions.

Exact submodels remain unresolved.

---

# Camera configuration

Axis says each later trailer carries at least:

**two Axis network cameras**

mounted on the 21-foot mast.

The documented approach combines:

### Multidirectional / panoramic coverage

Used to maintain a wider view of the surrounding area.

### PTZ coverage

Used to zoom in or follow activity while wider cameras retain contextual coverage.

This allows one trailer to provide multiple simultaneous viewing angles.

---

# Network audio

The trailers include Axis network horn speakers.

Operators can use them for:

* live announcements
* remote verbal warnings
* prerecorded messages

Axis says messages can also be configured to play automatically.

See: [[Audio and Gunshot Detection]]

---

# Fusus integration

Later Compass trailers are integrated with Atlanta's Fusus ecosystem.

Axis says Compass installs:

* a **Fusus core**
* a **radio transmitter**

on every Atlanta trailer for streaming video into the network.

The documented path is:

**Axis cameras / LPR**

↓

**Compass trailer**

↓

**Fusus core + radio transmitter**

↓

**Fusus**

↓

**APD / VIC / authorized users**

See:

* [[Fusus]]
* [[Axon Fusus]]
* [[Connect Atlanta]]

---

# Radio transmitter

Axis explicitly identifies a **radio transmitter** as part of the later Atlanta trailer architecture.

The exact:

* manufacturer
* model
* frequency
* cellular modem
* carrier
* antenna
* backhaul method

are not identified in the current public source.

Do not assume the transmitter is:

* Cradlepoint
* FirstNet
* Verizon
* T-Mobile

solely because Compass lists those companies as technology partners.

See: [[Network and Cellular Hardware]]

---

# Power

The trailers are designed for operation where fixed electrical service may not exist.

Later documented power improvements include:

* adjustable solar panels
* larger backup batteries
* generator option on larger units

Axis says the generator option was added for larger trailers that may support more cameras.

Exact:

* battery chemistry
* battery capacity
* solar wattage
* charge controller
* generator model

on Atlanta's deployed units remain unresolved.

---

# APD design input

Axis documents APD personnel providing field feedback that Compass used to modify the trailer platform.

Changes included:

* relocating controls to the driver's side
* improving solar-panel positioning
* increasing backup battery capacity
* adding generator capability to larger units

This establishes APD as more than simply an end purchaser.

The deployment influenced later Compass trailer design.

---

# Compass current products

Compass currently markets two mobile surveillance trailer families:

* **CMS-700**
* **CMS-1000**

Current Compass specifications list:

### CMS-700

* more than 700 watts of solar power
* powered mast
* rough-terrain design
* Axon Fusus built in

### CMS-1000

* more than 1,000 watts of solar power
* powered mast
* rough-terrain design
* Axon Fusus built in
* generator support

These are current Compass products.

Current evidence reviewed so far does **not** establish whether APD's present trailers are officially designated CMS-700, CMS-1000, or earlier Compass models.

---

# Deployment model

APD moves the trailers in response to changing operational needs.

Axis documents use in:

* neighborhoods
* temporary crime hot spots
* large public events
* illegal street-racing response
* major demonstrations
* construction-site security
* other locations lacking fixed camera coverage

APD describes using weekly crime-statistics meetings to identify places where trailers may be deployed.

Exact current trailer locations change and should not be represented as permanent installations.

---

# Atlanta Public Safety Training Center construction

Axis documents APD deploying solar-powered trailers around the 85-acre Atlanta Public Safety Training Center construction site because permanent power infrastructure was not available.

This is a documented example of the trailer fleet being used as temporary site surveillance.

The permanent Training Center now has a separate fixed Axis/Fusus security network.

See: [[Axis Communications]]

---

# Event use

The trailers can also be used for major-event surveillance.

Axis describes deployment for large-scale events and crowd monitoring.

The trailer platform is therefore both:

* a temporary neighborhood surveillance system
* an event surveillance system

Exact deployment at a particular event should be documented separately rather than inferred from general capability.

---

# Crowd data

Axis says APD has used trailer-camera data to examine:

* event attendance
* crowd behavior

for planning future events.

This is a vendor case-study statement attributed to Axis/APD.

The source does not establish:

* exact analytics software
* automated person counting
* facial recognition
* identity tracking

Do not add those capabilities without additional evidence.

---

# Private rental trailers

Compass also rents surveillance trailers to:

* businesses
* other private parties

Axis says Compass includes a Fusus core in those rental trailers.

According to the vendor, this can allow police to access trailer camera feeds if an incident occurs nearby.

This creates another public/private integration path.

It is different from ordinary Connect Atlanta registration.

## Access boundary

The source supports the existence of a technical sharing mechanism.

It does **not** establish:

* permanent APD access to every Compass rental trailer
* automatic access whenever a trailer is deployed
* the exact approval process
* retention rules
* which private Atlanta customers participate

Those remain open questions.

---

# Mobile vs. fixed surveillance

The trailers fill a different role from Atlanta's fixed cameras.

## Fixed cameras

Typically:

* remain at one location
* form permanent Operation Shield coverage
* use established power/network infrastructure

## Mobile trailers

Can:

* move between locations
* run from solar/battery power
* use wireless connectivity
* add temporary camera coverage
* add LPR
* add network audio

The two systems connect through the same wider APD surveillance environment.

---

# Trailer count

Confirmed:

**four original trailers**

Later Axis material says APD invested in **several** Compass trailers.

The current total fleet size is not established in the reviewed public documentation.

Do not treat four as the current total.

---

# Ownership

The documented roles are:

### Atlanta Police Foundation

Commissioned and funded the original project.

### Compass Security Solutions

Designed and manufactured the trailer platform.

### Axis Communications

Provides video and network-audio hardware.

### Genetec

Provides documented AutoVu SharpV LPR hardware in the original configuration.

### Axon / Fusus

Provides the current integration layer.

### Atlanta Police Department

Deploys and uses the trailers and receives the surveillance feeds.

Compass and the hardware vendors enable the surveillance.

APD is the documented operator/access holder.

---

# Confirmed hardware

| Component              | Vendor                     | Model/family                    | Confidence                     |
| ---------------------- | -------------------------- | ------------------------------- | ------------------------------ |
| Mobile trailer         | Compass Security Solutions | Exact APD model unresolved      | CONFIRMED                      |
| PTZ camera             | Axis                       | Original exact model unresolved | CONFIRMED                      |
| LPR                    | Genetec                    | AutoVu SharpV                   | CONFIRMED                      |
| Network speaker        | Axis                       | Exact model unresolved          | CONFIRMED                      |
| Mast                   | Compass platform           | 21-foot                         | CONFIRMED                      |
| Later camera           | Axis                       | Q61 Camera Series               | FAMILY CONFIRMED               |
| Later PTZ              | Axis                       | Q61 PTZ Series                  | FAMILY CONFIRMED               |
| Later panoramic camera | Axis                       | P37 Series                      | FAMILY CONFIRMED               |
| Integration appliance  | Fusus/Axon                 | Fusus core                      | CONFIRMED                      |
| Communications         | Unknown                    | Radio transmitter               | CONFIRMED TYPE / MODEL UNKNOWN |
| Solar power            | Compass platform           | Exact components unknown        | CONFIRMED                      |
| Battery backup         | Compass platform           | Exact components unknown        | CONFIRMED                      |
| Generator              | Unknown                    | Larger trailer option           | CONFIRMED OPTION               |

---

# What is confirmed

Current evidence establishes:

* APF commissioned four original trailers
* Compass designed/manufactured them
* APD deploys the system
* original trailers used Axis PTZ cameras
* original trailers used Genetec AutoVu SharpV
* original trailers used Axis network audio
* trailer feeds could be viewed in the VIC
* trailers have local recording capability
* later trailers use at least two Axis cameras
* later trailers use Q61 and P37 families
* later trailers contain Fusus core
* later trailers contain a radio transmitter
* private rental trailers can also be Fusus-enabled
* the trailers use solar and battery power
* larger later units can support a generator

---

# What is not established

Current evidence does **not** establish:

* exact current APD trailer count
* exact current trailer model
* CMS-700 vs. CMS-1000 APD use
* every current camera submodel
* every current LPR model
* exact radio transmitter
* exact modem/router
* current cellular carrier
* radio frequencies
* antenna models
* battery capacity
* battery chemistry
* exact solar wattage on APD units
* generator model
* local storage model/capacity
* video-retention period
* exact private rental customers
* exact access rules for private rental trailers

---

# Sources

## Axis - Original Atlanta Mobile Surveillance Trailer Case Study

Primary original deployment source.

Documents:

* four trailers

* Compass construction

* Axis PTZ

* Genetec AutoVu SharpV

* Axis outdoor speaker

* 21-foot mast

* solar/battery operation

* local storage

* VIC transmission

* https://www.axis.com/dam/public/6d/04/0c/usa%3A-atlanta-police-foundation-en-US-118177.pdf

## Axis - Mobile Trailer Award

Documents the APF / Compass / Axis / Genetec partnership and original four-trailer deployment.

* https://newsroom.axis.com/en-us/news/axis-communications-project-with-atlanta-police-foundation-wins-bronze-globee-award

## Axis - Have Eyes, Will Travel

Later Atlanta deployment.

Documents:

* at least two Axis cameras per trailer

* Q61 family

* P37 family

* network horn speaker

* 21-foot mast

* APD design feedback

* battery/solar improvements

* generator option

* VIC streaming

* Fusus core

* radio transmitter

* private rental trailer integration

* changing deployment locations

* https://www.axis.com/customer-story/atlanta-mobile-trailers-fusus

## Compass - Products

Current Compass product reference for CMS-700 and CMS-1000.

* https://www.compasssecuritysolutions.com/products-1

## Compass - Law Enforcement / Government

Current mobile surveillance trailer use cases and Compass platform description.

* https://www.compasssecuritysolutions.com/law-enforcementgovernment-1

See: [[Sources of Interest]]

---

# Open leads

* Current trailer count
* Current fleet inventory
* Current APD trailer model numbers
* CMS-700 deployment status
* CMS-1000 deployment status
* Compass serial numbers
* Exact Q61 models
* Exact P37 models
* Current AutoVu models
* Current LPR vendor mix
* Fusus-core hardware revisions
* Radio transmitter manufacturer/model
* Cellular router
* Cellular modem
* Cellular carrier
* FirstNet use
* Verizon use
* T-Mobile use
* External antennas
* Local NVR/storage
* Storage capacity
* Retention period
* Battery manufacturer
* Battery chemistry
* Battery capacity
* Solar-array wattage
* Charge controller
* Generator manufacturer/model
* Trailer purchase prices
* Current maintenance contracts
* Private rental trailer sharing agreements
* Current deployment locations
