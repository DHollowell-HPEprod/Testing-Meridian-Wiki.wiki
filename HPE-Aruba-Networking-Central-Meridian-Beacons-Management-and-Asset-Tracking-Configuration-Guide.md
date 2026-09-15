# HPE Aruba Networking Central Meridian Beacons Management and Asset Tracking Configuration Guide

## Overview

This guide describes the setup and configurations required for supporting Meridian Beacons Management and Asset Tracking on HPE Aruba Networking Central

### Contacting Support

Table 1:  *Contact Support*

|  |  |
|----|----|
| Main Site | [meridianapps.com](https://meridianapps.com/ "https://meridianapps.com/") |
| Meridian Support | [networkingsupport.hpe.com](https://networkingsupport.hpe.com) |
| Airheads Social Forum and Knowledge Base | [community.arubanetworks.com](https://community.arubanetworks.com/ "https://community.arubanetworks.com/") |

### Assumptions

This article assumes that the user has admin rights to configure their infrastructure using HPE Aruba Networking Central and Instant Access Points (IAPs).  The user must also have admin access to an active Meridian Editor account and the required Meridian SKU are enabled for beacons management and/or asset tracking.

## Meridian Editor Assets

The following Meridian assets are required to complete the configurations for Central to communicate with Meridian servers for Beacons Management and Asset Tracking.

### Access Token

The Access Token is used by Central to securely communicate with Meridian Servers.  Initially, is not available and it must be generated in the Beacons Management menu.  This needs to only be done one time because the same Access Token can be used for both Beacons Management and Asset Tracking.

If the access token has not been generated yet, follow the steps below to generate a new access token in Editor:

- In your Meridian Editor cloud account, navigate to ***Beacons** \> **Beacons Management** *

- Click **Generate your access token to get started**

![Screen_Shot_2020-06-13_at_10.58.45_AM.png](assets/16481464512791.png) 

After the access token is generated, it will be displayed in the **ACCESS TOKEN** window.  To the right of the window is a copy button that can be used to copy the value onto your clipboard for copy and paste operations.

![Screen_Shot_2020-06-13_at_11.15.12_AM.png](assets/16481464517271.png)

### Meridian Server URL

Meridian has a Standard Server for the general users and an EU Server specifically for the European Union.  When configuring the Meridian configuration profiles, it is critical that you use the correct server URL.  To find out which server URL to use, look at the webpage URL that you use for accessing your Meridian Editor account.

For example:

- If you access your Editor account by using [https://edit.meridianapps.com](https://edit.meridianapps.com/ "https://edit.meridianapps.com"), then you are using the Standard Server

- If you access your Editor account by using [https://edit-eu.meridianapps.com](https://edit-eu.meridianapps.com/ "https://edit-eu.meridianapps.com"), then you are using the EU Server.

It is important that you know which instance of Meridian Server your Meridian Editor account is set up in so that you can enter the correct Meridian Server URL when configuring  or tyour devices to communicate with Meridian servers.  

#### Beacons Management Server URL

- Standard Server: [https://edit.meridianapps.com/api/beacons/manage](https://edit.meridianapps.com/api/beacons/manage "https://meridianapps.com/api/beacons/manage")

- EU Server: [https://edit-eu.meridianapps.com/api/beacons/manage](https://edit-eu.meridianapps.com/api/beacons/manage "https://edit-eu.meridianapps.com/api/beacons/manage")

#### Asset Tracking Server URL

- Standard Server: [https://tags.meridianapps.com/api/v1beta1/streams/ingestion.start](https://tags.meridianapps.com/api/v1beta1/streams/ingestion.start "https://tags.meridianapps.com/api/v1beta1/streams/ingestion.start")

- EU Server: [https://tags-eu.meridianapps.com/api/v1beta1/streams/ingestion.start](https://tags-eu.meridianapps.com/api/v1beta1/streams/ingestion.start "https://tags-eu.meridianapps.com/api/v1beta1/streams/ingestion.start") 

### Location ID

The Location ID is required when configuring your IoT profile. It can be found in the Meridian Editor settings page or in the URL of your account. 

![Screen_Shot_2020-06-13_at_10.56.45_AM.png](assets/16481464518423.png)

Or you can get it from the webpage URL after you log into your Edit account.  The syntax for the Meridian Editor URL will look like this:

`https://edit.meridianapps.com/apps/<Location ID>`

![Screen_Shot_2020-06-13_at_11.07.56_AM.png](assets/16481464520855.png)

##  

## HPE Aruba Networking Central Configurations

Support for enabling the APB and configuring the IoT profiles for Beacons Management and Asset Tracking has been evolving in Central so please pay close attention to the firmware you are using as it will affect the way in which you configure your infrastructure to work with Meridian.

###  

### Enabling the Internal Access Point Beacons

Before you start, the AP Beacons (APB) must be enabled so that it can be provisioned for use with Meridian. If the APB is not enabled, the APB will not be broadcasting the beacon ID and Meridian tools will not be able to configure the beacon for use.

To enable the internal BLE radio in HPE Aruba Networking Central UI, do the following:

**Step 1**:

Navigate to the **Group** where you want to have the BLE configurations enabled, then click on **Devices.** Click on the Configure icon on top right hand corner of the page, then click on **Show Advanced**.

![step1.gif](assets/6973857117335.gif)

**Step 2:**

Navigate to **IoT** tab, scroll down the page to see **IoT Radio Profiles**. Click **+** to add a new profile.\
Enter the profile name, set **Radio Mode** to **BLE**, **Radio** will be **Internal**, **BLE operation mode** should be set to **Both** (Beaconing & Scanning). Leave all other parameters as is. Save the profile.

![step2.gif](assets/6974020812951.gif)

**Step 3**:

By default the profile is disabled. Enable the profile by clicking the WiFi button on the right side.

![enableradioprofile.gif](assets/6974631366167.gif)

### Add Required Certificate for Beacon Management

Before we configure the IoT Transport profile for Beacons Management, the following certificate needs to be uploaded to HPE Aruba Networking Central for Beacons Management.

1.  Root CA: **GTS Root R1**

This certificate is available from [https://pki.goog/repository/](https://pki.goog/repository/).  Find the proper certificates, download the Certificate (PEM) format and add it to your Certificates library in HPE Aruba Networking Central.

Go to \>\>Organization \>\> Certificates \>\> + to add your certificates. All certificate types are CA.

![mceclip1.png](assets/6975060255767.png)

**After the certificates are uploaded, they must be specified for usage in HPE Aruba Networking Central when IoT profile authenticates with Meridian Server.**

Go to \>\> Group \>\> Config \>\> Security tab \>\> Certificate Usage \>\> IoT CA Cert and select the certificates and save the setting.

![certusage1.gif](assets/7131144197911.gif)

###  

### Configuring IoT Transport Profile for Beacons Management

**Step 1:**

Navigate to the **Group** where you want to have the BLE configurations enabled, then click on **Devices.** Click on the Configure icon on top right hand corner of the page, then click on **Show Advanced**.

![step1.gif](assets/6973857117335.gif)

**Step 2:**

Navigate to **IoT tab**, scroll down the page to see **IoT Transport Streams**. Click **+** to add a new profile.\
Enter the profile **name**, set the required **Server URL**, (URLs given at the beginning of this guide).\
Set **Server type** to **Meridian Beacon Management**. **Device Class** is **Aruba Beacons**. **Reporting interval** can be set to 60 seconds.\
If you are using Proxy Server, enter the details else ignore. Under **Authentication** enter the **Access Token** (taken from Meridian Editor). Save the Settings.

![step22.gif](assets/6974205828247.gif)

**Step 3**:

By default the profile is disabled. Enable the profile by clicking the WiFi button on the right side.

![enable_ble_profile.gif](assets/6974614723095.gif)

**Step 4:**

Wait 15-30 minutes to establish the connection to Meridian Beacon management server. The Beacon Management connection status in Editor will update when a connection is made.

![Step_3.\_Connection_to_Meridian.png](assets/360095674053.png)

###  

### Add Required Certificates for Asset Tracking

Before we configure the IoT Transport profile for Asset Tracking, the following certificate needs to be uploaded to HPE Aruba Networking Central for Asset Tracking.

Meridian Asset Tracking requires **DigiCert Global Root CA** which can be downloaded from [https://www.digicert.com/kb/digicert-root-certificates.htm](https://www.digicert.com/kb/digicert-root-certificates.htm)

Go to \>\>Organization \>\> Certificates \>\> + to add your certificate. The certificate type is CA.

![mceclip2.png](assets/6975130271767.png)

After the certificate is uploaded,  it must be specified for usage in HPE Aruba Networking Central when the IoT profile authenticates with the Meridian Server.

Go to \>\> Group \>\> Config \>\> Security tab \>\> Certificate Usage \>\> IoT CA Cert select the certificate and save the setting.

![certusage2.gif](assets/7131145998359.gif) 

Note - As a recommended approach, it's advisable to implement as many control tags as possible before initiating asset tracking to assess the precision of the environment

### **Configure IoT Transport Profile for Asset Tracking**

Configuring the IoT Transport Profile for Beacon Management is required prior to configuring the IoT Transport Profile for Asset Tracking. If you haven’t done it yet, please complete the section on **Configuring Beacons Management IoT Profile **before starting with this section. 

**Step 1**:

Navigate to the **Group** where you want to have the BLE configurations enabled, then click on **Devices.** Click on the Configure icon on the top right-hand corner of the page, then click on **Show Advanced**.

#### ![step1.gif](assets/6973857117335.gif)

**Step 2**:

Navigate to **IoT tab**, scroll down the page to see **IoT Transport Streams**. Click **+** to add a new profile.\
Enter the profile **name**, and set the required **Server URL**, (URLs given at the beginning of this guide).\
Set **Server type** to **Meridian Asset Management**. **Device Class** is **Aruba Tags**. **Reporting interval** will be set to 5 seconds.\
If you are using a Proxy Server, enter the details else ignore them. Under **Authentication** enter the **Access Token** (taken from Meridian Editor). **Client ID** is the **Location ID** taken from Meridian Editor.

Save the Settings.

![assetprofile.gif](assets/6974507823255.gif)

**Step 3**:

By default the profile is disabled. Enable the profile by clicking the WiFi button on the right side.

![enableassetprofile.gif](assets/6974638419223.gif)

**Step 4**.

Add a tag to be tracked using the Meridian Manager mobile app.  Wait about 15-30 minutes for the tag to be reported to Meridian server, then check the tag status in Editor. 

![Step_3.\_\_Check_tag_status_in_Editor..png](assets/360093424814.png)

##  

## Summary

This configuration guide provides the fundamental components necessary to configure the infrastructure to enable the APB and communicate with Meridian Servers for Beacons Management and Asset Tracking. If the system does not work as expected after completing all the steps described above, you may contact[ https://networkingsupport.hpe.com](https://networkingsupport.hpe.com).
