# Muaavin Redeployment Manual
Muaavin project has the following divisions:

* Muaavin client app. (Android app.)
* Muaavin Admin app. (Android app.)
* Muaavin backend services (Java)
* Database (MySQL)

All source code for mobile apps. , services and database schema is available on the following GitHub URL - 
[Muaavin-Repo](https://github.com/codeforpakistan/muavin)

In the above mentioned GitHub repo, following folders contain:

* **Muaavin-Android** contains code for Muaavin client app.
* **Muaavin-AndroidAdminModule** contains code for Muaavin Admin app.
* **Muaavin-Web-master** contains code for services, also having Muaavin database.sql database schema.

## Environment Setup

* Android Studio
* Eclipse J2EE
* Apache Tomcat
* MySQL

## Deployment Procedure

### Backend Database and services

* Use the Muaavin database.sql file inside Muaavin-Web-master folder to restore database in MySQL.
* Now run the code for backend services in eclipse. Export it and generate .war file.
* Publish the services using Apache Tomcat.

### Muaavin Admin app.

* Get the IP and Port of the services hosted in the above step.
* Import code for Muaavin admin app. inside android studio.
* Open  com.cfp.muaavin.BusinessLogic.Admin.java and replace baseURL with the IP and Port of your hosted services IP and port.
* Build and run the project.

### Muaavin Android app.
* Import code for Muaavin client app. inside android studio.
* _**For services:**_
1. Open  com.cfp.muaavin.ui.MenuActivity.java and replace baseURL with the IP and Port of your hosted services IP and port.
* _**For Facebook api integration:**_
1. Create a new application on [Facebook Developer console](https://developers.facebook.com/).
1. Get App ID of application from Dashboard.
1. Open strings.xml and replace facebook_app_id with App ID and fb_login_protocol_scheme with fb<App ID>
1. Open AndroidManifest.xml and replace the App ID mentioned in provider with your App ID.
* _**For Twitter: **_
1. Create a new application in [twitter](https://apps.twitter.com/app/new).  
1. Get Consumer Key and Consumer Secret.
1. Open  com.cfp.muaavin.ui.MenuActivity.java and replace TWITTER_KEY with the Consumer Key and TWITTER_SECRET with Consumer Secret.
* _**For Fabric api key:**_
1. Login to Fabric account & open [link](https://fabric.io/kits/android/crashlytics/install)
1. Find the meta-data code block in AndroidManifest.xml
1. Find your fabric api Key pre filled in the code.
1. Open AndroidManifest.xml and replace the fabric api key mentioned in meta-data tag with your fabric api key.
* _**For Page Posting:**_
1. Create a facebook page.
1. Get its Page Id and generate a non-expiry Page Token for the page.
1. Open com.cfp.muaavin.ui.MenuActivity.java and replace pageId and pageToken with your Page Id and Page Token.
* Build and run the project.

## FaceBook Application creation:

* Login to your facebook account
* Open [Facebook Developer console](https://developers.facebook.com/)
* Click on My Apps on top right corner, then select Add a New App.
* Mention the name for your app.
* Applcation is created and you are redirected to Dashboard.
* Select Settings from left panel
* Select Add platform, then select Android.
* Add Google Play Package Name, Class Name and key hash.
* For key hash, use the following steps:
Download openssl.
1. Extract it. Create a folder- OpenSSL in C:/ and copy the extracted code here.
1. Detect debug.keystore file path. 
1. Detect your keytool.exe path and go to that directory in command prompt and run this command: 
_**keytool -exportcert -alias <RELEASE_KEY_ALIAS> -keystore <RELEASE_KEY_PATH> | openssl sha1 -binary | openssl base64**_
1. Add this key in settings of facebook application.
* On Dashboard you can find the Application ID.

