## QR Codes in Uniform Templates 
<br>

**^QR,** - This is to be placed at the beginning of the QR coding statement in your Uniform Template  <br><br>
**120;** - this is placed at the end of the QR statement, and determines the size of the QR code that will be outputted in the document template [you can try different sizes] <br><br>

## PA Case URL & QR Codes

The URL will differ from authority to authority - the number at the end of the code determines the size of the QR code in the template

^QR,https://<i></i>planning.edgehill.gov.uk/online-applications/applicationDetails.do?activeTab=summary&keyVal=<b>^ND,KEYVAL.DCAPPL;</b>120;

Or the URL might be like this:

^QR,https://<i></i>publicaccess.edgehill.gov.uk/online-applications/applicationDetails.do?keyVal=**^ND,KEYVAL.DCAPPL;**&activeTab=summary;120; <br><br>


**NOTE: ^ND,KEYVAL.DCAPPL;** will draw the actual case from Uniform into the PA URL for the QR code  <br>

**For example:**  <br>
https://<i></i>planning.lichfielddc.gov.uk/online-applications/applicationDetails.do?keyVal=_**<u>SKZRL28JE05C00</u>**_&activeTab=summary  <br>

**Would become:**  <br>
https://<i></i>planning.lichfielddc.gov.uk/online-applications/applicationDetails.do?keyVal=_**<u>^ND,KEYVAL.DCAPPL;</u>**_&activeTab=summary  <br><br>



## Site Customisation & QR Codes

You can use site customisation that has a website in one of the details fields using a conditional statement to pick up the correct field

^QR,**^RS,SCSITEDTLS;^CS,SCSDTLTYPE.SCSITEDTLS,E,DCAPIN;^ND,DETAILS.SCSITEDTLS;^ES;^ES;** 120;

![image](https://github.com/user-attachments/assets/27661b87-fd82-498d-a261-1178b3f2f575)

Give it a go...test the QR code!

![image](https://github.com/user-attachments/assets/89128f67-1e8c-4d38-bba7-f3cea31a363d)



