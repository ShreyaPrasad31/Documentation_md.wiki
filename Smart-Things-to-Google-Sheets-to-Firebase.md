ST_to_googleS_to_firebase -> Sends the data from google sheets to a firebase database. 

Follow the same steps as ST_to_googleSheets to get the data from Smart Things hub on google sheets. We now want to push all of this data to a firebase database. 

Follow these steps: 

**1.** Open the google sheet where the Smart Things data is being collected. Click on File and new to add an additional script that will send the data to firebase. 

**2.** Copy and paste sendToFB.gs into the newly opened google apps file. We will add the secret variable at the top of the file later, after creating our database. 

**3.** Now we need to create an event trigger which will read changes in the google sheet and send the data to the firbase database based on the time interval we decided. It can be done programatically by un-commenting the last few lines under event trigger, or by clicking on the clock icon next to the run button at the top. For the second approach, click on the clock icon and select the function you want to set the trigger on. You can also select the time at which the trigger should be set off. Save the File 

### Creating a database on Firebase

**1.** Go to the firebase console. Click on create a add project. Give your project a name.

**2.** From you firbase dashboard click on database. Choose the Realtime Database. Start your database in locked mode. (Unless you are not going to put sensitive information on the database) Enable the database. Copy the app url and paste it in the getFirebaseURL function inside the sentToFB.gs script 

**3.** Now we need the database secret key to put on the google apps script to send the data to our database. Click on the settings icon next to the Project Overview button. Click on Service Accounts -> Database Secrets and copy the secret. Paste the secret key on the first line of the sendToFB app. 