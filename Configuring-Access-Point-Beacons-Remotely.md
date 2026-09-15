# Configuring Access Point Beacons Remotely

APB Auto-Deploy will automatically configure AP Beacons when Beacons Management is enabled for a location. APB Auto-Deploy can configure Beacons Locations.

> When Beacons Management is enabled for a location, **ALL** undeployed AP Beacons in that location will be configured for that location and available to be placed on a map.

The high-level tasks to complete are;\
\
1a. Obtain list of APs and their respective Wired/BLE MAC addresses.\
1b. Obtain mapping of physical location of AP beacons to configure (AirWave is the preferred platform to obtain physical AP locations)\
2. Configure Beacons Management\
3. Place AP beacons on Meridian map

### APB Auto-Deploy Supported Hardware

|  |  |
|----|----|
| Model | Name |
| LS-BT1-USB | USB Beacon (Installed in Aruba 210 and 220 Series Access Points) |
| BT-AP203 | Aruba 203 Series Access Points |
| BT-AP300 | Aruba 300 Series Access Points |
| BT-AP303 | Aruba 303 Series Access Points |
| BT-AP303H | Aruba 303H Access Point |
| BT-AP310 | Aruba 310 Series Access Points |
| BT-AP318 | Aruba 318 Series Access Points |
| BT-AP320 | Aruba 320 Series Access Points |
| BT-AP330 | Aruba 330 Series Access Points |
| BT-AP340 | Aruba 340 Series Access Points |
| BT-AP360 | Aruba 360 Series Access Points |
| BT-AP370 | Aruba 370 Series Access Points |
| BT-AP510 | Aruba 510 Series Access Points |
| BT-AP530 | Aruba 530 Series Access Points |
| BT-AP550 | Aruba 550 Series Access Points |

> APB Auto-Deploy will only deploy and configure AP Beacons. Battery-powered Beacons cannot be Auto-Deployed.

### Beacons Management Requirement

To enable APB Auto-Deploy, Beacons Management needs to be enabled for your location.

Please go to [Configure Beacon Management and Asset Tracking](https://docs.meridianapps.com/hc/en-us/sections/360006480194) for more information on how to do this for your particular Instant/AOS rev.

After Beacons Management is configured, the infrastructure will send Meridian the list of known AP Beacons to Meridian, and will populate the Beacons list.\
\
**This can take up-to 30 minutes to fully populate**

###
