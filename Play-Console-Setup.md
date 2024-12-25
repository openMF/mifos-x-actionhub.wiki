## Table of Contents

- [Prerequisites](https://github.com/openMF/mifos-mobile-github-actions/wiki/Play-Console-Setup/_edit#prerequisites)
- [Creating Service Account](https://github.com/openMF/mifos-mobile-github-actions/wiki/Play-Console-Setup/_edit#creating-service-account)
 - [CI/CD Integration](https://github.com/openMF/mifos-mobile-github-actions/wiki/Play-Console-Setup/_edit#cicd-integration)

## Prerequisites

- Google Play Console admin access
- Google Cloud Console access
- An existing app in the Google Play Console
- Owner or administrator role in Play Console

## Creating Service Account

> \[!TIP]
> If you see Google Play Console or Google Developer Console in your local language, add &hl=en at the end of
> the URL (before any #...) to switch to English. All the links below already have this to make it easier to 
  find the correct buttons.

> \[!NOTE]
> if you face issues when following these instructions, you might want to refer to the [official documentation 
> by Google](https://developers.google.com/android-publisher/getting_started/?hl=en).

1. Open the [Google Play Console](https://play.google.com/console/?hl=en)
   - Click Account Details, and note the Google Cloud Project ID listed there

2. Enable the Enable the [Google Play Developer API](https://console.developers.google.com/apis/api/androidpublisher.googleapis.com/?hl=en) by selecting an existing Google Cloud Project that fits your needs and pushing **ENABLE**

   - If you don't have an existing project or prefer to have a dedicated one for fastlane, [create a new one here](https://console.cloud.google.com/projectcreate/?hl=en) and follow the instructions

3. Open [Service Accounts on Google Cloud](https://console.cloud.google.com/iam-admin/serviceaccounts?hl=en) and select the project you'd like to use

   1. Click the **CREATE SERVICE ACCOUNT** button at the top of the Google Cloud Platform Console page

   2. Verify that you are on the correct Google Cloud Platform Project by looking for the Google Cloud Project 
      ID from earlier within the light gray text in the second input, preceding .iam.gserviceaccount.com, or by 
      checking the project name in the navigation bar. If not, open the picker in the top navigation bar, and 
      find the right one.

   3. Provide a Service account name (e.g. `fastlane-supply`)

   4. Copy the generated email address that is noted below the Service account-ID field for later use

   5. Click **DONE** (don't click **CREATE AND CONTINUE** as the optional steps such as granting access are not 
      needed): 

     ![Image](https://docs.fastlane.tools/img/getting-started/android/creating-service-account.png)

   6. Click on the Actions vertical three-dot icon of the service account you just created

   7. Select Manage keys on the menu

   8. Click **ADD KEY** → **Create New Key**

   9. Make sure JSON is selected as the Key type, and click **CREATE**

   10. Save the file on your computer when prompted and remember where it was saved at

4. Open the [Google Play Console](https://play.google.com/console/?hl=en) and select Users and Permissions

   1. Click Invite new users

   2. Paste the email address you saved for later use into the email address field

   3. Click on Account Permissions

   4. Choose the permissions you'd like this account to have. We recommend Admin (all permissions), but you may 
      want to manually select all checkboxes and leave out some of the Releases permissions such as Release to 
      production, exclude devices, and use Play App Signing

   5. Click on Invite User

You can use [fastlane run validate_play_store_json_key json_key:/path/to/your/downloaded/file.json](https://docs.fastlane.tools/actions/validate_play_store_json_key/) to test the connection to Google Play Store with the downloaded private key. Once that works, add the path to the JSON file to your [Appfile](https://docs.fastlane.tools/advanced/Appfile):

```
json_key_file("path/to/your/play-store-credentials.json")
package_name("my.package.name")
```

The path is relative to where you normally run fastlane.

---

## CI/CD Integration

### GitHub Actions Setup

1. **Encode Service Account Key**
   
   On macOS/Linux:
   ```bash
   base64 -i path/to/play-console-service-account.json
   ```

   On Windows (PowerShell):
   ```powershell
   [Convert]::ToBase64String([System.IO.File]::ReadAllBytes("path/to/play-console-service-account.json"))
   ```

   Or navigate to the website to encode or decode file [here](https://www.base64decode.org/)

2. **Store in GitHub Secrets**
   - Go to repository Settings > Secrets and variables > Actions
   - Add new repository secret:
     - Name: `PLAY_STORE_CREDENTIALS`
     - Value: Base64 encoded service account JSON