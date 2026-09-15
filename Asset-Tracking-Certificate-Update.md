# Asset Tracking Certificate Update

The Certificate required for Asset Tracking will no longer work starting November 1st, 2024. All Asset Tracking customer users must add the new root certificate to avoid an asset tracking outage. \
**BOTH certificates (DigiCert Global Root CA and DigiCert Global Root G2)** must be installed to ensure a clean transition occurs on November 1st, 2024.

### Download New Certificate for Asset Tracking

Meridian Asset Tracking will require DigiCert Global Root G2** **starting November 2024 which can be downloaded from [https://www.digicert.com/kb/digicert-root-certificates.htm](https://www.digicert.com/kb/digicert-root-certificates.htm) or at [this direct download link](https://cacerts.digicert.com/DigiCertGlobalRootG2.crt.pem?_gl=1*z34d54*_gcl_au*MTQzOTE4NTE2OC4xNzIxMzM2ODM5).

![](assets/25144916952471.png)

Once you have downloaded the new cert, DigiCertGlobalRootG2.crt.pem please follow the directions below to add the certificate to your system.

[AOS 10](#h_01J3K7GMXEPJ3KRSEA6FAW3HPN)

[AOS 8](#01J3K7H20N4TDHWJNF6962XFJA)

[AOS 6](#01J3K975VKVAFJM7W1V67D697F)

[HPE Networking Instant](#01J3K8M6R1PET04SRQNM2QKHA2)

### **AOS 10 How To Add & Enable Certificate**

#### **Add Certificate:**

Go to Global \>\> Organization \>\> Certificates \>\> + to add your certificate. The certificate type is CA.

![](assets/25312370055063.png)

When adding the certificate please ensure the Type is CA and the format is PEM.\
![](assets/24404281624983.png)

#### **Enable Certificate:**

After the certificate is uploaded,  it must be specified for usage in HPE Aruba Networking Central when the IoT profile authenticates with the Meridian Server.

Go to \>\> Group \>\> Config \>\> Security tab \>\> Certificate Usage \>\> IoT CA Cert then select **both** certificates (DigiCertGlobalRootCA, and DigiCertGlobalRootG2) then save the settings.

![certusage2.gif](assets/24190917009047.gif) 

**NOTE - Do not remove the old Certificate**. The old certificate is still required until November 2024 when the swap to the new certificate occurs so both DigiCert Global Root CA and DigiCert Global Root G2 should be installed.

### **AOS 8 How To Add & Enable Certificate**

#### **Add Certificate:**

To add the new certificate select Configuration \>\> System \>\> Certificates \>\> + or "Import Certificates"

**![](assets/25144916955927.png)**

Please name the certificate and ensure the format is PEM and the type is TrustedCA. Then click Submit \>\> Pending Changes \>\> Deploy Changes.

**![](assets/25144916957719.png)**

####  

**Note - Do not** remove the old Certificate. The old certificate is still required until November 2024 when the swap to the new certificate occurs so both DigiCert Global Root CA and DigiCert Global Root G2 should be installed.

### **AOS 6 How To Add Certificate**

To add the certificate to the Mobility Controller, navigate to  ***Configuration \> System \> Certificates \> Import Certificates, ***and click on the "+" button:

- Enter the Certificate name (no spaces)

- Upload the Certificate

- Select  **PEM **as the certificate format

- Select **TrustedCA** as the certificate type.

- Click **Upload**

![Screen_Shot_2020-06-12_at_9.58.45_PM.png](assets/25145114660503.png)

**Note** - **Do not** remove the old Certificate. The old certificate is still required until November 2024 when the swap to the new certificate occurs so both DigiCert Global Root CA and DigiCert Global Root G2 should be installed.

### **HPE Networking Instant 8.7+ How To Add Certificate**

1.  Navigate to ***Maintenance \> Certificates ***and click on **Upload New Certificate.**
2.  Add the updated Root Certificate\
    - Browse for the certificate file and upload it
    - Certificate type: **CA**
    - Certificate format: **X509 (.pem .cer or .crt)**
    - Click **Upload Certificate**

**Note** - **Do not** remove the old Certificate. The old certificate is still required until November 2024 when the swap to the new certificate occurs so both DigiCert Global Root CA and DigiCert Global Root G2 should be installed.
