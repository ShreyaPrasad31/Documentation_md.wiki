SmartThings is the open developer platform for the Internet of Things.
It allows developers to create applications with communicate with the Smart Devices present on the hub. 

SmartThings ecosystem consists of three major components: The hubs, the smartthings cloud backend, and the smartphone companion app. 

Once logged into Smart Things, you can view your apps listed on the MySmartApps tab. The data that we want to extract can be viewed through clicking on My Locations and then clicking on events. There is no trivial way to download or access this data outside of the Smart Things Hub. 
The following scripts are used to extract the data generated on the SmartThings Hub to an external database;

_(Note that Smart Things only stores data for 7 days)_ 

* ST_to_googleSheets -> Extracts information from SmartThings and puts it on google sheets. The google sheets runs another script which gets the data from smarts things and updates it every 4 mins.To run the additional script on the google sheet, the code edited on the script editor needs to be deployed as an app. The URL for the app needs to be pasted on the Smart Things companion app on the mobile device. 

* ST_to_googleS_to_firebase -> Sends the data from the above mentioned google sheets to a firebase app's database on the 
ubilab's firebase account ([Firebase App](https://console.firebase.google.com/project/smart-things-logger/overview)) (Apps name is smart-things-logger) 

* ST_to_firebase -> Directly sends data from Smart Things to firebase. 

To understand the basics of how Smart Apps communicate with Smart Devices on the hub refer to: [DevDocumentation ](https://docs.smartthings.com/en/latest/getting-started/first-smartapp.html)
