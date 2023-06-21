# Setup First Usage in Google Cloud
First go to your project in Google Cloud. Then in the left tab, select "API und Dienste". There select the subentry "Anmeldedaten". If no "OAuth 2.0-Client-IDs" account exists yet, you can create one by clicking the "+Anmeldedaten erstellen" button at the top, select "OAuth-Client-ID" and then choose your preferred client type. 
When a client exists, click on its name.
 
![gdrive_setup](https://github.com/amosproj/amos2023ss03-qachat/assets/84241137/0edb64e8-6df2-4cfb-8867-0d05433dee7c)

On the new page you will find a button that will download a .json file next to the "Clientschlüssel" entry. Click on it and you will download the client_secrets.json file. 

![GDriveSetup2](https://github.com/amosproj/amos2023ss03-qachat/assets/84241137/93b2744b-24db-4884-ad60-2a4517b722a6)

This file then should be put into the Data Processing subdirectory of our project. The file will be used for the first usage where the user has to manually allow QAChat to access GDrive. Afterwards, this will be handled using credentials.json automatically.

