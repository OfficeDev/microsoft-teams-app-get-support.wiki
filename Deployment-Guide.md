## Deployment instructions

**Prerequisites**

To begin you will need:
- Power Apps Studio
- Power Automate
- A valid SharePoint Online license and permission to create lists and store data
- A copy of the Emergency Button App zip [package](https://github.com/JackLauricourt/CallHandlerApp/archive/main.zip)

## Package Contents
Table below lists the zip packages under /Deployment folder required during application set up:

| Component | Filename | Description |
|--|--|--|
| SharePoint List creation flow | Name.zip | Creates the list necessary to hold the data in the app. |
| Emergency Button Application | Name.zip | Allows users to request emergency assistance from supervisors. |

## Step 1: Create SharePoint site


* Sign in to https://www.office.com/, and then select SharePoint on the left navigation bar. 

* After navigating to SharePoint, select **Create site.**

[blob/main/Images/1EmergencyButton1.png]
![test](https://github.com/OfficeDev/microsoft-teams-apps-emergency-button-app/blob/main/Images/1EmergencyButton1.png)

* Select **Team site.**

<img src="/Images/1EmergencyButton2.png">

* Enter name and description for your site.
* Set Privacy settings to Public so that everyone in the company can get the necessary information.


<img src="Images/1EmergencyButton3.png">

* Select Next.
* Add additional owners for the site (optional).
* Select Finish.

## Step 2: Create SharePoint list


The app uses a list to store its data. You can use the **DeploySharePointlist** Power Automate, available from the downloaded package inside Flows folder, to automatically create the list. The Power Automate creates the required list and fields.

### Import the SharePoint List deployment flow

* Go to https://flow.microsoft.com.
* Select My flows from the left navigation pane.
* Select Import on the command bar.
* Upload **DeploySharePointList.zip** package.

<img src="/Images/2EmergencyButton1.png">

* Under Related resources, add a SharePoint connection by selecting the Select during import link

<img src="/Images/2EmergencyButton2.png">

* If you need to create a new SharePoint connection, select **+ Create new** in the **Import setup** pane.
 
 `note: a new tab/window will open to allow creating new connection keeping the existing tab open. Please do not close the existing tab.`
* Select **New connection** on the command bar.

<img src="/Images/2EmergencyButton3.png">

* Search for the SharePoint connector and click on +.
* Choose "Connect directly (cloud-services)"to connect to SharePoint online.
* Return to the tab where flow is imported, hit Refresh List, and select the connection you just created.

<img src="/Images/2EmergencyButton4.png">

* Select Save, this will close the flyout menu.  
* Select Import.

### Edit the SharePoint List deployment flow

* After the import is done, go to My flows and refresh the list of flows.
* Select the newly imported flow, Deploy SharePoint Lists.
* Select Edit on the command bar.
* Open the 'Variable - Target Site for Lists' step card.
* Under Value, change the URL with your SharePoint site (e.g. https://contoso.sharepoint.com/sites/EmergencyButton).


  <img src="/Images/2EmergencyButton5.png">

* Select Save.

### Run the SharePoint List deployment flow

* Click the back arrow to return to the detail screen for the Deploy SharePoint Lists flow.
* Turn on the flow in the command bar.
* Select Run on the command bar.
* Select Continue, and then select Run flow

***Note:*** 
*You might receive an error stating that location services are required. If this occurs, allow location services to access Power Automate and refresh the page before trying again.*

* Run usually takes 30 seconds. Refresh the page until the run status changes from running to Succeeded.

* Navigate to your SharePoint site and verify below SharePoint list is created by clicking on the gear icon in the top right > Site Contents. Please check if there is 1 SharePoint List created (as shown in below screenshot).

<img src="/Images/2EmergencyButton6.png">

<img src="/Images/2EmergencyButton7.png">

### SharePoint Security
SharePoint Lists should be configured using principal of least privilege. This is to ensure that the users are only given privileges that they require for seamlessly using the Apps in an intended way.


***Note***

- Currently SharePoint site has been configured as Public. This means all users in your organization are members of the site.

- Admins should be configured as owners of the site.


Steps below show how to set up permissions for the Requests list. Follow the steps below:

* Navigate to the SharePoint site.

* Click on the gear icon on top right and then click Site contents.

<img src="/Images/2EmergencyButton8.png">
  
* Click on the Request list.

<img src="/Images/2EmergencyButton9.png">
 
* Click on the gear icon on top right and then click List settings.

<img src="/Images/2EmergencyButton10.png">

* Click on Advanced Settings.

<img src="/Images/2EmergencyButton11.png">

* Change the Read access to Read items that were created by the user.
* Change the Create and Edit access to Create items and edit items that were created by the user.
* Scroll down and select OK.

<img src="/Images/2EmergencyButton12.png">


## Step 3: Import and set up the Emergency Button App

After all SharePoint Lists have been created, you can import the app and connect it to your new data sources.

#### Import the app

* Sign in to [Power Apps](https://make.powerapps.com/).

* Select Apps from the left navigation pane.
* Select 'Import canvas app' on the command bar.
* Upload the EmergencyButtonApp.zip file.


<img src="/Images/3EmergencyButton1.png">


* Complete the import setup for SharePoint Connection, Microsoft Teams Connection and Office 365 Users Connection by selecting the appropriate connections by using the Select during import hyperlink. You might have to create a [new connection](https://docs.microsoft.com/en-us/powerapps/maker/canvas-apps/add-data-connection) for Office 365 users, Microsoft Teams and SharePoint, if it doesn\'t already exist.
`note: a new tab/window will open to allow creating new connection keeping the existing tab open. Please do not close the existing tab.`


<img src="/Images/3EmergencyButton2.png">


* Return to the existing tab, click on select during importan and make the necessary connection. Now select Import.

<img src="/Images/3EmergencyButton3.png">

#### Update the Emergency Button Power Automate flow
This flow is called from within the Emergency Button app. This creates the emergency request in the SharePoint List. The flow passes the context information back to the Emergency Button app.

* Go to https://flow.microsoft.com.
* Select My Flows from the left navigation pane.
* Select More commands(...) for Emergency Button Flow, and then select Edit.


<img src="/Images/3EmergencyButton4.png">

* Open the Teams ID step card.
* For Value, follow the below steps: 
* Open [Teams on the web](https://teams.microsoft.com/) and select the Team you want to use for emergency requests.
* Click on the three ellipsis(...) next to the team name you'd like to send requests to. 
* Select Get link to team.


<img src="/Images/3EmergencyButton5.png">


* Select Copy.
* Paste the link in the Teams ID step value. 
* Remove all parts of the link except for the characters between groupId= & &tenantId. Example in the table below, do not click the hyperlink. 


| Original Link | Value | 
|--|--|
| https://teams.microsoft.com/l/team/19%3a61f89707427d42cb98e9cb06d9e6d717%40thread.tacv2/conversations?groupId=4f16e745-b27e-4684-9fff-629efc7feef1&tenantId=4cb1a860-c140-4899-9766-a121f56688ae | 4f16e745-b27e-4684-9fff-629efc7feef1 |


Your value should now look like this, but instead have a unique set of characters that relate to your chosen Teams site. 

<img src="/Images/3EmergencyButton6.png">

* Select Save. 


* Open the Channel ID step card.
* For Value, follow the below steps: 
* Open [Teams on the web](https://teams.microsoft.com/) and select the Team you want to use for emergency requests.
* Click on the three ellipsis(...) next to the channel name you'd like to send requests to. 
* Select Get link to channel.
* Select Copy.
* Paste the link in the Teams Channel step value. 
* Remove all parts of the link except for the characters between channel/ & /%. Example in the table below, do not click the hyperlink. 


| Original Link | Value | 
|--|--|
| https://teams.microsoft.com/l/channel/19%3ac1cf04ea2a0c4710b77e0d95e25813c7%40thread.tacv2/Emergency%2520Requests%2520%25E2%259D%2597?groupId=4f16e745-b27e-4684-9fff-629efc7feef1&tenantId=4cb1a860-c140-4899-9766-a121f56688ae | 19%3ac1cf04ea2a0c4710b77e0d95e25813c7%40thread.tacv2 |


Your value should now look like this, but instead have a unique set of characters that relate to your chosen Teams site. 

<img src="/Images/3EmergencyButton7.png">

* Select Save.


* Open the SharePoint URL step card.
* For Value paste your SharePoint URL.


<img src="/Images/3EmergencyButton8.png">


* Select Save.


* Open the SharePoint List ID step card.
* For Value, follow the below steps:
* Go to your SharePoint Request List. Click the gear icon on top right and then click List settings.


<img src="/Images/3EmergencyButton9.png">


* In the browsers URL bar copy and paste the characters between %7B & %7D. Example in the table below, do not click the hyperlink.

| Original Link | Value | 
|--|--|
| https://m365x619933.sharepoint.com/sites/EmergencyButton/_layouts/15/listedit.aspx?List=%7Bf176ffc3-1fb1-41df-b208-4d2723fbb8ab%7D | f176ffc3-1fb1-41df-b208-4d2723fbb8ab |


<img src="/Images/3EmergencyButton10.png">


Your value should now look like this but instead have a unique set of characters that relate to your Request list.


<img src="/Images/EmergencyButton1.png">


* Select Save.
* Click the back arrow to return to the detail screen for the Emergency Button Flow.
* Turn on the flow in the command bar.


## Step 4: Placing the Emergency Button App in Microsoft Teams

#### Sharing Power Apps

You need to share your Power Apps with relevant users in order to make the apps available to use. For guidance on sharing a canvas app, refer to this [article.](https://docs.microsoft.com/en-us/powerapps/maker/canvas-apps/share-app)

It is important that you share the apps with right users. As an example,

* Emergency Button App can be shared with all users in your organisation who are could be required to request access.


#### Deploying Emergency Button App to Microsoft Teams

Deploying the Emergency Button App to Microsoft Teams is an easy way to promote adoption, minimize distractions, and amplify immediate action across the organization. Microsoft Teams Admins, as well as end-users, can add this app to Microsoft Teams, albeit with slightly different steps. Once you have downloaded the app following the written or video instructions above, the steps below walk through the process to deploy it to Microsoft Teams.

#### Download the Emergency Button App from Power Apps Homepage

* Navigate to <https://make.powerapps.com>

* The Emergency Button app should appear under "My Apps".

* Click the "..." to the right of the app name, then select the "Add to Teams" option.


<img src="/Images/4EmergencyButton1.png">

* Click Download app.

<img src="/Images/4EmergencyButton2.png">


### Add app to your Microsoft Teams app store


* Once the app has been downloaded from your Power Apps homepage as a zip file, open Microsoft Teams and navigate to the app store.

* Use the "Upload a custom app" function at the bottom-left. If you don't see Upload a custom app option it may mean that this option is disabled for your organisation. Contact you team's administrator to further support you. 


<img src="/Images/4EmergencyButton3.png">


* Click Upload for \[Organisation Name\].
* Upload the zip file you downloaded from Power Apps in the prior step.


<img src="/Images/4EmergencyButton4.png">


* Once uploaded, the app appears in the app store.


<img src="/Images/4EmergencyButton5.png">


#### Pin the app to your personal Microsoft Teams app bar (any Microsoft Teams user)


Even if your Teams Admin has not taken steps to add this app to the Microsoft Teams app bar for your tenant, any user can add this app their personal app bar.


* Click the app from the app store.


<img src="/Images/4EmergencyButton6.png">


* Click Add to add app to your app bar.


<img src="/Images/4EmergencyButton7.png">


* Once the app icon appears on your app bar, right click the icon and select "pin". The app icon will remain on your app bar to provide you easy access, even after you navigate away from the app.

<img src="/Images/4EmergencyButton8.png">
