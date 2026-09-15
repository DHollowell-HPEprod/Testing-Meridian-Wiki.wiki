# Get Started with Asset Tracking

This article covers the broad steps you’ll need to take to get started with BLE Tags and asset tracking.

### Asset Tracking Prerequisites

- A Meridian Tags subscription. (Go here to read more about [asset tracking with Meridian and BLE Tags](Asset-Tracking-360040164433).)
- A Meridian Maps subscription. (Go here to read more about [Meridian Maps](Maps-360040164493).) *Recommended*.
- A Meridian floor with a map. (Go here to read more about [Meridian maps](Maps-360040164493).) *Optional*.
- A Meridian Editor account. (Email <customers@meridianapps.com> if you’re having trouble accessing the Meridian Editor.)
- BLE Tags hardware. (Go here to read more about [BLE Tags hardware](https://www.arubanetworks.com/products/location-services/aruba-tags/).) *Required*.
- HPE Aruba Networking controller and access point (AP) hardware. *Required*. (Go here to read more about [networking hardware](https://www.arubanetworks.com/products/networking/).)

If you’re lacking one of the prerequisites, [please contact Meridian for help](mailto:customers@meridianapps.com).

### 1. Review Your Map in the Meridian Editor

![mceclip0.png](assets/10074272776215.png)

> Please note that assets can be tracked without maps.

Once the Meridian maps team has created one or more of the maps for your location, make sure to review it in the Editor and set the map’s Anchor Points to ensure accurate asset tracking.

Read about how to [Set the Map’s Scale and Orientation](https://docs.meridianapps.com/article/678-set-the-maps-scale-and-orientation).

### 2. Configure Your HPE Aruba Networking Hardware for Asset Tracking

In order to track assets with Meridian and BLE Tags, you’ll need to configure your HPE Aruba networking hardware.

- Go here to [find out how to configure your specific HPE Aruba networking hardware for asset tracking](https://docs.meridianapps.com/hc/en-us/sections/360006480194).

### 3. Identify the Types of Assets You’d Like to Track

Before you start applying BLE Tags to assets, it’s worth taking some time to think about the types of assets you’d like to track in your location.

### 4. Create Labels for Your Assets

Tag Labels are used to group and search for assets in your location. Labels are especially useful when you’re tracking large numbers of assets.

Before creating Labels for your assets, it’s worth thinking about how and why assets will be tracked within your location.

- Go here to read about [Tag Labels](Tag-Labels-360039668914).

### 5. Tag Assets with the Meridian Manager App

Once you’ve identified assets you’d like to track and added some Tag Labels, you’re ready to apply BLE Tags hardware to your tracked assets.

> Unlike Beacons, Tags don’t need to be deployed to a location, but you will need to identify a specific BLE Tag before attaching it to an asset so that you can add relevant metadata to the Tag.

- Go here to read about how to [Tag Assets with the Meridian Manager App](https://docs.meridianapps.com/hc/en-us/articles/360039668874-Tag-Assets-with-the-Tags-App). 

### 6. Use Control Tags to Improve Location Accuracy

Control Tags are used to improve the location accuracy of tracked assets. Control Tags are unmoving Tags with known locations that the Meridian Editor uses to calibrate the accuracy of moving assets.

- Go here to read about how [Control Tags Improve Asset Tracking Accuracy](Deploying-BLE-Tags-and-Control-Tags-360039668794).

> Contact [Meridian](mailto:customers@meridianapps.com) for help with Control Tags.

### 7. Use the Meridian Web SDK to Track Assets

The Meridian Web SDK is a tool you can use to track assets on a web page.

- Go here to read about [The Meridian Web SDK](The-Meridian-Web-SDK-360039669774).
- Go here to see some [Web SDK Demos](Web-SDK-Demos-360039669754).
