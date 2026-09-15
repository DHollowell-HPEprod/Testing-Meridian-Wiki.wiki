# Meridian Deployment Prerequisites

There are many different ways to configure an HPE Aruba network for use with Meridian. Use this document to identify your HPE Aruba network configuration’s prerequisites and follow the links to more detailed configuration steps.

**This article presumes that you are using HPE Aruba BLE Beacons hardware in your deployment.**

### Prerequisites for All Configurations

The following are the prerequisites for a Meridian Beacon deployment.

- A Meridian Editor account.
- HPE Aruba Beacons (Battery, USB, or Access Point Beacons).
- [Meridian Manager app](https://apps.apple.com/us/app/aruba-meridian-manager/id1597829326).

### Network Ports

While uncommon, if your network restricts outbound traffic, the following network ports must be allowed to enable connections to the Meridian services:

- 80/TCP (HTTP).  This port is used for internet traffic.
- 443/TCP (HTTPS).  This port is used for encrypted internet traffic.
- 50051/TCP (gRPC).  This port is used for Meridian streaming API traffic and also for visualizing tag location on Meridian map for Meridian Manager app

### Remote Beacons Management Prerequisites

The following are the prerequisites for enabling the Meridian Editor’s Remote Beacons Management feature. Versions represent minimum needed.

|                                            |                         |
|--------------------------------------------|-------------------------|
| Product                                    | Versions                |
| 7xxx HPE Aruba Controllers                 | AOS 6.4.4.x             |
| USB Beacons plugged into AP 210/220 series | AOS / InstantOS 6.4.4.x |
| 300 series APs with built in BLE beacon    | AOS / InstantOS 6.4.4.x |
| 500 series APs with built in BLE beacon    | AOS / InstantOS 8.5.x   |

[Go here for information on how to enable Beacons Management in the Meridian Editor](Remote-Beacons-Management-360039669014).

### Asset Tracking Prerequisites

The following are the prerequisites for using BLE Tags for asset tracking.

- BLE Tags.
- [Meridian Manager app](https://apps.apple.com/us/app/aruba-meridian-manager/id1597829326).
- HPE Aruba NetworkingAccess Points (APs).
- HPE Aruba Networking controller / Any [HPE Aruba Networking AP Management platform](Supported-Access-Points-AP-Management-Solutions-for-configuring-Meridian-10218051832983).

[Go here for information on how to deploy BLE Tags with the Meridian Manager app](Tag-Management-with-the-Meridian-Manager-App-iOS-7219223179159).

[Go here for information on how to configure a HPE Aruba Network for asset tracking](https://docs.meridianapps.com/hc/en-us/sections/360006480194-Configure-Aruba-Hardware).

[Go here for information on how to manage BLE Tags in the Meridian Editor](Manage-Tags-in-the-Editor-360039668834).

#### Detailed Prerequisite Information

[TABLE]

> These versions are derived from [Aruba's End of Life dates](https://www.arubanetworks.com/support-services/end-of-life)
