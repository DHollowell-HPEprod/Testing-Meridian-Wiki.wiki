# Deploying Beacons using Meridian Manager App (iOS)

Beacons can be deployed using the HPE Meridian Manager App.\
Download [iOS HPE Meridian Manager](https://apps.apple.com/us/app/hpe-meridian-manager/id6739507239) or [Android HPE Meridian Manager](https://play.google.com/store/apps/details?id=com.hpe.meridian.manager&hl=en_US)

### Adding Beacons (Location Type)

Location Beacons are used for Indoor Wayfinding.\
Complete these steps to deploy & configure a Beacon as Location Beacon.

1.  If the Beacon has a battery strip, it means the Beacon is turned off. Pull out the battery strip to turn on the Beacon. The Beacon will begin broadcasting a default UUID and Major/Minor pairs of 0/0.
2.  Open the Meridian Manager App and select Beacons mode from top of the screen.
3.  Tap on the **+** sign near the search window in the Search/List Panel. Select Bluetooth Scan. When the beacon is found, tap Select Beacon.
4.  Tap on the Beacon and then drag the beacon to the proper location on the map, then tap on Continue.
5.  Select type Location, enter the name for the Beacon and then tap Deploy.

![addbeacon.gif](assets/27174807810455.gif)

###  

### Adding Beacons (Proximity Type)

Proximity Beacons are deployed to get trigger notifications when a Bluetooth enabled device comes in the proximity of it. Complete these steps to deploy & configure a Beacon as Proximity Beacon.

1.  Tap on the **+** sign near the search window in the Search/List Panel. When the Beacon is found, tap Select Beacon.
2.  Tap on the Beacon and then drag it to the proper location on map, then tap on Continue.
3.  Select Proximity, enter the name for the beacon, and select High power, then tap on Deploy.
4.  After the beacon is deployed, open the beacon details and verify that the Power setting is set properly.

![Proximity.gif](assets/7107423253143.gif)

### Deleting/Replacing Beacons

Follow the steps below to delete/replace a Beacon:

1.  Select the required Beacon from the floor-plan or search for it from Search/List panel.
2.  On the Beacon details page, click on "Delete" to delete a Beacon. Click on "Replace" to replace a Beacon hardware.
