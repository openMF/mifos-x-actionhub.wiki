## Credentials Generation Guide
In our project, we're using different services and platforms to sign and distribute our app to users. To that end, we need different credentials and keys. Below, we've mentioned their use cases and how we're using them.

## Required Github Secrets

To automate the build and deployment process, you need to configure the following secrets in your GitHub repository settings:

| Platform          | Key Name                           | Description                                | Encoding/Format | Required |
|-------------------|------------------------------------|--------------------------------------------|-----------------|----------|
| Android           | `ORIGINAL_KEYSTORE_FILE`           | Base64 encoded release keystore            | Base64          | Yes      |
| Android           | `ORIGINAL_KEYSTORE_FILE_PASSWORD`  | Keystore password                          | String          | Yes      |
| Android           | `ORIGINAL_KEYSTORE_ALIAS`          | Keystore alias                             | String          | Yes      |
| Android           | `ORIGINAL_KEYSTORE_ALIAS_PASSWORD` | Keystore alias password                    | String          | Yes      |
|                   |                                    |                                            |                 |          |
| Android           | `UPLOAD_KEYSTORE_FILE`             | Base64 encoded release keystore for upload | Base64          | Yes      |
| Android           | `UPLOAD_KEYSTORE_FILE_PASSWORD`    | Upload keystore password                   | String          | Yes      |
| Android           | `UPLOAD_KEYSTORE_ALIAS`            | Upload keystore alias                      | String          | Yes      |
| Android           | `UPLOAD_KEYSTORE_ALIAS_PASSWORD`   | Upload keystore alias password             | String          | Yes      |
|                   |                                    |                                            |                 |          |
| Google Services   | `GOOGLESERVICES`                   | Google Services JSON content               | Base64          | Yes      |
| Play Console      | `PLAYSTORECREDS`                   | Play Store service account credentials     | Base64          | Yes      |
| Firebase          | `FIREBASECREDS`                    | Firebase App Distribution credentials      | Base64          | Yes      |
|                   |                                    |                                            |                 |          |
| iOS               | `NOTARIZATION_APPLE_ID`            | Apple ID for app notarization              | String          | Yes      |
| iOS               | `NOTARIZATION_PASSWORD`            | Password for notarization process          | String          | Yes      |
| iOS               | `NOTARIZATION_TEAM_ID`             | Apple Developer Team ID                    | String          | Yes      |
|                   |                                    |                                            |                 |          |
| Desktop (Windows) | `WINDOWS_SIGNING_KEY`              | Signing key for Windows application        | String          | No       |
| Desktop (Windows) | `WINDOWS_SIGNING_PASSWORD`         | Password for Windows signing key           | String          | No       |
| Desktop (Windows) | `WINDOWS_SIGNING_CERTIFICATE`      | Certificate for Windows app signing        | String          | No       |
|                   |                                    |                                            |                 |          |
| Desktop (MacOS)   | `MACOS_SIGNING_KEY`                | Signing key for MacOS application          | String          | No       |
| Desktop (MacOS)   | `MACOS_SIGNING_PASSWORD`           | Password for MacOS signing key             | String          | No       |
| Desktop (MacOS)   | `MACOS_SIGNING_CERTIFICATE`        | Certificate for MacOS app signing          | String          | No       |
|                   |                                    |                                            |                 |          |
| Desktop (Linux)   | `LINUX_SIGNING_KEY`                | Signing key for Linux application          | String          | No       |
| Desktop (Linux)   | `LINUX_SIGNING_PASSWORD`           | Password for Linux signing key             | String          | No       |
| Desktop (Linux)   | `LINUX_SIGNING_CERTIFICATE`        | Certificate for Linux app signing          | String          | No       |

---

## Firebase Setup
To use Firebase app distribution and other firebase products we need to create a firebase project and register our app, in our project we're using Firebase Analytics & Firebase App Distribution for Internal/Beta Testing, The Below guides will help to setup your project in firebase.


### Step 1: Create a Firebase project
Before you can add Firebase to your Android app, you need to create a Firebase project to connect to your Android app. Visit [Understand Firebase Projects](https://firebase.google.com/docs/projects/learn-more) to learn more about Firebase projects.

#### Create a Firebase project

- In the [Firebase console](https://console.firebase.google.com/), click Add project.

- To add Firebase resources to an existing Google Cloud project, enter its project name or select it from the dropdown menu.

- To create a new project, enter the desired project name. You can also optionally edit the project ID displayed below the project name.

- Click Continue.

Firebase automatically provisions resources for your Firebase project. When the process is complete, you'll be taken to the overview page for your Firebase project in the Firebase console.

### Step 2: Register your app with Firebase
To use Firebase in your Android app, you need to register your app with your Firebase project. Registering your app is often called "adding" your app to your project.

- In the center of the project overview page, click the Android icon (plat_android) or Add app to launch the setup workflow.

- Enter your app's package name in the Android package name field.

- Click Register app.