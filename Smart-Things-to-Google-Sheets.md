## ST_to_googleSheets

Send data from the Smart Things hub to google sheets _**ubilab.smarthome@gmail.com**_


The Smart Things apps are written in groovy. 
This app has already been added to the following accounts ; 
* ubilab.smarthome01@gmail.com 
* ubilab.smarthome@gmail.com

The following google sheets store the information about the respective hubs;
* [5-Rittenhouse](https://docs.google.com/spreadsheets/d/1sG4bOfyYjIslupIDXfTqWCed6ntuYSGlOfx7ukXqU2U/edit#gid=0)
* [622 Burning Bush ](https://docs.google.com/spreadsheets/d/1Kt7QaXFF76IQ02Fox8MWKfO57KDvRuRCjgAJIyqGiBA/edit#gid=0)


###  To add this app to another SmartThings account follow these steps:

 **1**. Login into your Smart Things account, and go to My Smart Apps. Click on New SmartApp.

 **2.** Fill in the name, author and description. Click on the From Code tab, which is right next to the From Form tab.

 **3.** Copy and paste the ST.groovy file into the From Code tab and click on Create. (Any errors in the App will be shown on the web page)

  **4.** To publish the app, click on the Publish button towards the right corner of the string. 

   **5.** Click on the App settings and scroll down to OAuth and enable OAuth authentication. A client ID and client Secret is generated. If you want the App to make HTTP requests, then add the endpoint URI in the redirect URI option under the OAuth option.
 
**6.** Click on update. You can view your app under the My Smart Apps option, the status of the app should be published. The app should also be listed on the companion mobile app under My Smart Apps.
In order for the Smart App to work, you need to authorize which smart devices the Smart App can access from the mobile app.

### To access this data on google sheets follow these steps: 
**1.** Open a new google sheets, from the tools option click on script editor.

**2.** Copy and paste code.gs in the script editor, save and click on publish. Further click on Deploy as web app. 

**3.** Copy the current web url, you will need to paste this url on the mobile app. Authorize the script by giving it permissions. 

### To make the Smart App Communicate with the Smart Devices follow these steps: 
**1.** Open the Smart Things app on you mobile. Login in with the same email as used on the Smart Things web portal. 

**2.** Click on My Smart Apps and add the Event Logger App.

**3.** Select the Smart Devices you want to app to access. The state information of all theses devices will be accessible by the Smart App and shared on the google sheets. 
This activates the Smart 

