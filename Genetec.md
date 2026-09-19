# Genetec

* **Role:** Video-management, access-control, and automatic license plate recognition vendor
* **Known Atlanta-area deployments:** Operation Shield, APD mobile surveillance trailers, MARTA
* **Known Atlanta products:** Federation, Stratocast, Security Center, AutoVu SharpV
* **Known integration partners:** Axis Communications, Compass Security Solutions, Signet Electronic Systems

## Overview

Genetec has been part of Atlanta's surveillance infrastructure since at least the earlier [[Operation Shield]] era.

Documented Atlanta-area uses include:

* APD public/private camera integration
* cloud video management
* mobile surveillance trailer LPR
* MARTA CCTV management
* MARTA Real-Time Crime Center support

Genetec's role differs by deployment.

In some systems it provides the video-management platform.

In others it provides specific hardware such as AutoVu license plate readers.

## Operation Shield

Axis's historical Operation Shield case study documents Atlanta moving to a Genetec-based public/private camera architecture in **2016**.

The City/APF team adopted a **Community Connect** framework built on:

**Genetec Federation**

Federation linked independent video systems back to APD.

This allowed participating outside camera systems to remain separate while making selected video available to police.

## Genetec Federation

Genetec Federation is used to connect independent security systems into a larger monitoring environment.

In Atlanta's documented 2016 deployment, Federation was used to link outside video systems to APD.

Axis describes the approach as allowing APD to integrate private camera systems without requiring every participant to use one centrally owned camera network.

## Stratocast

The same Axis case study says most participating cameras were later streaming directly to the cloud using Genetec's **Stratocast** video-surveillance-as-a-service platform.

Axis said this reduced the need to route every video stream directly through the [[Video Integration Center]].

The vendor case study also says authorized video could be shared toward:

* precincts
* responder command posts
* other authorized destinations

This is a historical vendor description of the 2016-era architecture.

Current Atlanta camera integration now centers on [[Axon Fusus]].

## Private-camera permissions

Axis's historical case study provides useful detail about Atlanta's earlier sharing model.

It says APD generally had permission to:

* view private video live

but generally did **not** have permission to:

* record private feeds
* manipulate private cameras

Exceptions could be granted by the camera owner.

Axis documents one example where APD had prior permission to remotely reposition a private PTZ camera.

That illustrates configurable permissions rather than blanket access.

## Transition to Fusus

Atlanta later moved public/private camera integration toward Fusus.

Genetec therefore represents an important earlier layer in the Operation Shield architecture rather than the current primary Connect Atlanta integration platform.

The rough technology progression is:

**Operation Shield**

→ **Genetec Federation / Stratocast**

→ **Fusus**

→ **Connect Atlanta**

This does not mean all Genetec systems disappeared.

Genetec remains documented in other Atlanta-area deployments.

## Mobile surveillance trailers

Genetec equipment is installed on APF/APD mobile surveillance trailers.

Axis identifies the LPR as:

**Genetec AutoVu SharpV**

The trailer configuration included:

* Axis PTZ camera
* Genetec AutoVu SharpV
* Axis network speaker
* 21-foot mast
* solar power
* battery storage
* network connectivity

See: [[Mobile Surveillance Trailers]]

## AutoVu SharpV

AutoVu SharpV is Genetec's fixed automatic license plate recognition camera.

Genetec currently describes SharpV as combining:

* dedicated ALPR camera
* color context camera
* onboard processing
* illumination
* vehicle analytics
* optional LTE connectivity
* satellite positioning

Current specifications include onboard analytics for attributes such as:

* vehicle type
* vehicle color
* speed estimation
* travel direction
* plate origin

These are current product capabilities.

They do not establish which capabilities are enabled on Atlanta's trailer units.

## LTE-capable SharpV

Current SharpV hardware can include embedded cellular connectivity.

Genetec offers models with:

* 4G/LTE
* GPS/GNSS
* onboard processing

This is relevant to the Atlanta trailer design because mobile surveillance trailers require remote network connectivity.

The Atlanta source confirms AutoVu SharpV on the trailer.

It does not specify the exact SharpV hardware revision or prove that Atlanta's unit contains the current LTE configuration.

See: [[Network and Cellular Hardware]]

## Compass Security Solutions

[[Compass Security Solutions]] built the Atlanta mobile surveillance trailers.

Axis identifies both:

* Genetec
* Compass Security Solutions

as partners on the project.

The documented architecture is approximately:

**Axis camera + Genetec AutoVu SharpV**

→ **Compass trailer platform**

→ **wireless/network link**

→ **APD monitoring environment**

Later trailers also use FususCORE.

## MARTA

Genetec remains actively used by MARTA.

MARTA's May 2025 Board materials describe the **Genetec Security System** as providing MARTA Police with:

* live video monitoring
* video playback
* management of camera feeds
* centralized monitoring of remote sites

MARTA also says Genetec supports the [[MARTA Surveillance Network|MARTA Police Real-Time Crime Center]].

This establishes Genetec as a current MARTA video-management platform, separate from MARTA's newer Axon Fusus deployment.

## MARTA Genetec + Fusus

MARTA now has both:

* Genetec
* Axon Fusus

in its surveillance environment.

The available records indicate different functions.

### Genetec

Provides CCTV video management, playback, camera-feed management, and centralized monitoring.

### Fusus

Provides Real-Time Crime Center video/data integration across multiple sources.

The two systems can coexist.

Current records reviewed so far do not establish the exact technical interface between MARTA Genetec and Fusus.

## 2025 MARTA contract

MARTA issued IFB **B50578A** for:

**Software Maintenance and Support for Genetec Closed Circuit Television Camera System and License**

The contract was awarded to:

**Signet Electronic Systems, LLC**

Amount:

**$474,958.65**

MARTA's Board authorized the award in June 2025.

This is current evidence that Genetec remains an operational MARTA CCTV platform.

## Signet Electronic Systems

Signet is the documented support contractor for MARTA's current Genetec CCTV system.

The procurement covers:

* software maintenance
* system support
* Genetec CCTV licensing

Signet should be treated as the support/integration contractor rather than the manufacturer.

## Historical MARTA use

MARTA's relationship with Genetec predates the 2025 contract.

A FY2012 MARTOC report lists:

* **Vendor:** Genetec, Inc.
* **Purpose:** Technical Training
* **Amount:** $10,000
* **Funding:** Federal

The report says the training supported CCTV system users and understanding of system functions and capabilities.

This establishes Genetec in MARTA's CCTV environment by at least FY2012.

## 2017 MARTA record

MARTA's 2017 MARTOC records also list:

**Convergint Technologies LLC — Genetec Software**

with approximately:

**$103,850**

reported.

That provides another historical procurement point between the earlier direct Genetec training and the current Signet maintenance agreement.

## Security Center

Genetec's current unified platform is **Security Center**.

Security Center combines products including:

* Omnicast video management
* Synergis access control
* AutoVu ALPR
* communications
* intrusion-management integrations

MARTA's public records refer broadly to the **Genetec Security System**.

The exact current MARTA Security Center modules and versions still need to be documented.

## Omnicast

Omnicast is Genetec's IP video-management system inside Security Center.

Genetec describes it as handling:

* live video
* recorded video
* camera management

MARTA's current description of its Genetec system is consistent with VMS functions, but the available MARTA record reviewed here does not explicitly identify the current module as Omnicast.

Do not label MARTA's current deployment Omnicast without a MARTA contract, license, or configuration record confirming it.

## AutoVu vs. Flock

Genetec AutoVu and [[Flock Safety]] are separate ALPR platforms.

### Genetec AutoVu

Confirmed in Atlanta on APF/APD mobile surveillance trailers.

### Flock Safety

Confirmed as a broader APD Operation Shield LPR deployment and separately in Fulton County.

An agency using both products does not mean the databases are automatically connected.

## Genetec vs. Axis

Genetec and [[Axis Communications]] frequently appear in the same Atlanta systems.

### Axis

Primarily provides:

* cameras
* speakers
* radar
* intercom hardware

### Genetec

Primarily provides:

* video-management software
* system federation
* ALPR hardware/software

The mobile surveillance trailers contain products from both vendors.

## Genetec vs. Fusus

Genetec historically served as a major integration layer for Operation Shield.

Fusus later became the primary integration platform behind Connect Atlanta.

MARTA currently has both Genetec and Fusus.

Those facts should not be simplified into one vendor replacing the other everywhere.

## Relationships

### Atlanta Police Department

Historical Genetec Federation / Stratocast user through Operation Shield and current AutoVu SharpV user on mobile surveillance trailers.

### Atlanta Police Foundation

Operation Shield partner and commissioner of mobile surveillance trailers containing Genetec AutoVu.

### MARTA Police Department

Current Genetec CCTV system user.

### Axis Communications

Technology partner in Operation Shield and mobile surveillance trailer deployments.

### Compass Security Solutions

Trailer integrator using Genetec AutoVu SharpV.

### Signet Electronic Systems

Current MARTA Genetec software-maintenance/support contractor.

### Convergint Technologies

Historical MARTA Genetec software contractor.

## Sources

### Axis - Operation Shield

Documents Atlanta's 2016 migration to a Community Connect framework built on Genetec Federation and use of Genetec Stratocast.

Also documents historical public/private camera permissions.

* https://www.axis.com/dam/public/b5/fd/51/usa%3A-city-of-atlanta--operation-shield-atlanta-police-foundationatlanta-police-department-en-US-113238.pdf

### Axis - Mobile Surveillance Trailers

Documents Genetec AutoVu SharpV on APF/APD mobile surveillance trailers and identifies Genetec as a project partner.

* https://www.axis.com/dam/public/6d/04/0c/usa%3A-atlanta-police-foundation-en-US-118177.pdf

### MARTA - May 2025 Genetec Security System

Documents the Genetec system providing:

* live monitoring

* playback

* camera-feed management

* remote-site monitoring

* RTCC support

* https://itsmarta.com/uploadedFiles/More/Board_of_Directors/Summary%20OPSS%2005222025.pdf

### MARTA - June 2025 Genetec Contract

Documents IFB B50578A and the **$474,958.65** Signet Electronic Systems award for Genetec CCTV software maintenance, support, and licensing.

* https://itsmarta.com/uploadedFiles/More/Board_of_Directors/Summary%20Board%2006122025.pdf

### MARTA - FY2012 MARTOC

Documents Genetec technical training supporting MARTA CCTV system users.

* https://itsmarta.com/pdfs/2012%20MARTOC%20Report%28web%29.pdf

### MARTA - 2017 MARTOC

Historical procurement record documenting Convergint Technologies / Genetec Software.

* https://itsmarta.com/uploadedfiles/More/About_MARTA/2017-MARTOC-Encrypted-Report.pdf

### Genetec - Security Center

Current manufacturer documentation for Genetec's unified physical-security platform.

* https://www.genetec.com/products/unified-security/security-center

### Genetec - AutoVu

Current manufacturer information for the AutoVu ALPR platform.

* https://www.genetec.com/products/unified-security/autovu

### Genetec - AutoVu SharpV Datasheet

Current SharpV hardware specifications and analytics.

* https://resources.genetec.com/i/911011-autovu-sharpv

See: [[Sources of Interest]]

## Open leads

* Current MARTA Genetec system architecture
* Current Security Center version
* Current MARTA Genetec license count
* Current MARTA camera count managed by Genetec
* Current Genetec/Fusus interface at MARTA
* Current Genetec server architecture
* Current Genetec storage architecture
* Current video retention
* Current user/account permissions
* Current Signet support contract term
* Historical APD Genetec contract
* Historical Stratocast pricing
* Historical Federation licensing
* Date Atlanta fully migrated public/private integration from Genetec to Fusus
* Whether any APD fixed cameras still use Genetec
* Exact AutoVu SharpV revisions on Atlanta trailers
* AutoVu SharpV serial/FCC identifiers
* Exact LTE modem/carrier used on Atlanta trailer ALPR
* Current AutoVu data retention
* Current AutoVu integration with Fusus
