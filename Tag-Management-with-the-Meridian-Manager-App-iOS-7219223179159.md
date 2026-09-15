# Tag Management with the Meridian Manager App (iOS)

The Meridian Manager App is used to deploy and manage BLE Tags. BLE Tags are used to track assets on a map.

### Asset Tags Overview

Asset Tags are used for asset tracking as part of a real-time location system (RTLS).\
Once an Asset Tag has been deployed using the App, the tagged asset can be tracked on a map using the Meridian Manager App, the Meridian Editor, and the Meridian SDK.

![Untitled2.png](assets/7217492323223.png)

In order to disambiguate BLE Tags and their assets, names, external IDs, and labels can be assigned to each Asset Tag. Photos or images can also be assigned to Asset Tags.

### Adding Tags using Meridian Manager App

To add BLE tags for tracking, make sure the bluetooth device on the mobile device is enabled.\
The Meridian Manager app uses the bluetooth signal from the BLE tag to identify the tag you are adding to the location. The BLE Tag ships turned off by default, it must be turned on for the Tags to start broadcasting and allow the mobile app to find it. To turn on the tag, flip the tag to the backside and rotate the dial clockwise from O to l.  

![mceclip2.png](assets/7217595194519.png)      ![mceclip3.png](assets/7217694907671.png)

After the tag is turned on, follow the steps to add it to your location using the App.

1.  Open the Meridian Manager App and select Tags mode from top of the screen.
2.  Tap on the **+** sign near the search window in the Search/List Panel. Select Bluetooth Scan. The App will scan for the tag and when the tag is found click confirm.
3.  Name the tag.
4.  Click Deploy Tag.

The tag will now show up in the Deployed List in the List Panel.

![addtag.gif](assets/7218496036375.gif)

You can also add tags using the following options:

1.  Nearby List - Nearby tags that are auto detected by the app.
2.  QR Code Scan - Add tag by scanning its QR code using device camera.
3.  Box Barcode Scan - Add tags by scanning barcode on box.

### Tag Labels

Labels are text that you can add to an BLE Tag to search for BLE Tags added to specific types of assets. You can group different type of assets by adding a label type for each asset tag.

**Adding Labels to Tags:**

You can add labels to tags while you add them using app, but labels must be created already for this.\
To add labels to deployed tags:

1.  Search for the tag from deployed tags list
2.  Select the required tag and open its details page
3.  Click on 'Labels', select the required label from the label list. OR
4.  Select 'Add' and enter the new label name. Click 'Done', your new label will be available in list.

### Tracking/Viewing Tags on Meridian Manager App

After the tag has been added, wait 10-15 minutes before trying to view the location of the tag on the map.  When enough data has been sent to the Meridian Tags server, the location of the tag can be viewed in either the app or in Meridian Editor.

To view the location of tag using Meridian Manager App:

1.  Open the Meridian Manager App and select Tags Mode from top of the screen.
2.  Select the required tag from the Search/List Panel
3.  From the tag details page, at the bottom you will see the tag on the map. Click on the tag and  select "View on Floor Plan" option.

The tag's location will be viewed on the floor plan.

![viewtag.gif](assets/7366355377559.gif)

### Deleting Tags using Meridian Manager App

Follow the steps below to delete tags.

1.  Open the Meridian Manager App and select Tags mode from top of the screen.
2.  From the Deployed Tags List view in the List Panel, select the tag by clicking on it.
3.  The tags details will be displayed, at the bottom click on "Delete".
4.  Confirm the action by clicking on "Remove".

The tag will be removed from that location and will no longer be tracked.

![deletetag.gif](assets/7219229606807.gif)

###  

### Replacing Tags using Meridian Manager App

You can replace existing tags hardware on the Meridian Manager app. After the tag is replaced it will retain the tag metadata like Name, Label, Tag photo etc.

Follow the steps below to replace a tag using the App.

1.  Open the Meridian Manager App and select Tags mode from top of the screen.
2.  From the Tags List view, select the tag that needs to be replaced. You can also search for a tag using mac address or name.
3.  After the tag is selected, the tag details page includes "Replace" button at the bottom.
4.  Click on "Replace" button and select the required mode to search for new tag.
5.  Once the new tag is discovered, select it and click confirm.

The old tag will be replaced with the new tag hardware.

![replacetag.gif](assets/7218625442327.gif)

### Adding Control Tags using Meridian Manager App

Control Tags are ordinary BLE Tags that are deployed at known/specific locations on a floor plan.\
They are used as a tool to quantify the difference between a tag's physical location and the tag's observed location as reported by the APs.

Refer this [document](Deploying-BLE-Tags-and-Control-Tags-360039668794) for more info regarding Control Tags.

Follow below steps for adding Control Tag:

1.  From deployed tags list, select the tag you want to deploy as control tag.
2.  Use the '**Is Control Tag'** toggle button to make the tag a control tag.
3.  Place the control tag at the required location on floor plan, click save.

![Controltag.gif](assets/7288053218583.gif)
