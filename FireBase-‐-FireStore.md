### Retrieving Google Cloud Account Credentials

1. Visit the [Firebase Console](https://console.firebase.google.com)


| Creation Steps | [Terms of Service for Firebase Services](https://firebase.google.com/terms?authuser=0&_gl=1*1eoslse*_ga*MTc4NDE0MjYzOC4xNzg1MzMzNjc0*_ga_CW55HF8NVT*czE3ODUzMzM2NzQkbzEkZzEkdDE3ODUzMzM2OTAkajQ0JGwwJGgw) |
| :--: | :--: |
| <img width="350" height="300" alt="image" src="https://github.com/user-attachments/assets/d8b38e2b-aa6d-499f-be96-2cc4f6a0ec37" /> | <img width="350" height="300" alt="image" src="https://github.com/user-attachments/assets/dad529d1-2d9a-4b4d-b0dd-9410ea7544c1" /> |
| <img width="350" height="300" alt="image" src="https://github.com/user-attachments/assets/d95d3b69-9d4f-41e5-9981-f20485fe4798" /> | <img width="350" height="300" alt="image" src="https://github.com/user-attachments/assets/dbc7da09-32a3-499b-bc45-0ade0ec1ea98" /> |
| <img width="343" height="307" alt="image" src="https://github.com/user-attachments/assets/85d26d7d-564a-450c-a7c5-2bfe664342a0" /> | [Manage service account permissions](https://console.cloud.google.com/iam-admin/serviceaccounts/project?authuser=0&project=node-firestore-service&hl=en-US)<br/><br/><img width="350" height="300" alt="image" src="https://github.com/user-attachments/assets/fecfe3b6-5fa2-45fa-8829-8cf68ce8b46a" /> |
| _Your private key gives access to your project's Firebase services.<br/>Keep it confidential and never store it in a public repository._<br/>Store this file securely, because your new key can't be recovered if lost.<br/><img width="350" height="300" alt="image" src="https://github.com/user-attachments/assets/45a89d09-cb81-40be-84f7-4a6459f71fac" /> | [Users and permissions](https://console.firebase.google.com/u/0/project/node-firestore-service/settings/iam)<br/><img width="350" height="300" alt="image" src="https://github.com/user-attachments/assets/d7795521-1e75-492e-be75-0202f63cf558" /> |


#### [Initialize the SDK in non-Google environments](https://firebase.google.com/docs/admin/setup?authuser=0#initialize_the_sdk_in_non-google_environments)

If you are working in a non-Google server environment in which default credentials lookup can't be fully automated, you can initialize the SDK with an exported service account key file.

> Important: Extremely high security awareness is required when working with service account keys, as they are vulnerable to certain types of threats. See [Best practices for managing service account keys](https://cloud.google.com/iam/docs/best-practices-for-managing-service-account-keys?authuser=0).
Firebase projects support Google service accounts, which you can use to call Firebase server APIs from your app server or trusted environment. If you're developing code locally or deploying your application on-premises, you can use credentials obtained using this service account to authorize server requests.


1. You can view all service accounts for your Firebase project in the settings Settings > [Service accounts tab](https://console.firebase.google.com/project/_/settings/serviceaccounts/adminsdk?authuser=0)
1. To authenticate a service account and authorize it to access Firebase services, you must generate a private key file in JSON format.
   * To generate a private key file for your service account:
     * In the Firebase console, go to the settings Settings > [Service accounts tab](https://console.firebase.google.com/project/_/settings/serviceaccounts/adminsdk?authuser=0).
     * Click Generate New Private Key, then confirm by clicking Generate Key.
     * Securely store the JSON file containing the key.

This downloaded json file contains the proper credentials needed for __node-firestore-service__ to authenticate.

When authorizing via a service account, you have two choices for providing the credentials to your application. You can either set the `GOOGLE_APPLICATION_CREDENTIALS` environment variable, or you can explicitly pass the path to the service account key in code. The first option is more secure and is strongly recommended.

To set the environment variable:

Set the environment variable GOOGLE_APPLICATION_CREDENTIALS to the file path of the JSON file that contains your service account key. This variable only applies to your current shell session, so if you open a new session, set the variable again.

Windows With PowerShell:
```shell
$env:GOOGLE_APPLICATION_CREDENTIALS="C:\Users\username\Downloads\service-account-file.js
```
After you've completed the above steps, Application Default Credentials (ADC) is able to implicitly determine your credentials, allowing you to use service account credentials when testing or running in non-Google environments.

Initialize the SDK as shown:

[Node.js](https://firebase.google.com/docs/admin/setup?authuser=0&_gl=1*sam3pr*_ga*MTc4NDE0MjYzOC4xNzg1MzMzNjc0*_ga_CW55HF8NVT*czE3ODUzMzM2NzQkbzEkZzEkdDE3ODUzMzU4MzIkajI3JGwwJGgw#node.js)
```js
initializeApp({
    credential: applicationDefault(),
    databaseURL: 'https://<DATABASE_NAME>.firebaseio.com'
});
```

| Database secrets are currently deprecated and use a legacy Firebase token generator. Update your source code with the Firebase Admin SDK. |
| :-- |
| <img width="350" height="300" alt="image" src="https://github.com/user-attachments/assets/a82a9520-b4e9-4b51-820e-e52f4c775a67" /> |

----

#### [Before you begin](https://firebase.google.com/docs/auth/web/custom-auth?authuser=0#before-you-begin)

 1. [Add Firebase to your JavaScript project](https://firebase.google.com/docs/web/setup?authuser=0).
 2. Get your project's server keys:
    * In the Firebase console, go to the settings Settings > [Service accounts tab](https://console.firebase.google.com/project/_/settings/serviceaccounts/adminsdk?authuser=0).
    * At the bottom of the Firebase Admin SDK section, click Generate New Private Key.
    * The new service account's public/private key pair is automatically saved on your computer. Copy this file to your authentication server.

---
**Firebase Admin SDK**
Your Firebase service account can be used to authenticate multiple Firebase features, such as Database, Storage and Auth, programmatically via the unified Admin SDK. [Learn more](https://firebase.google.com/docs/admin/setup?hl=en-US&authuser=0)

Firebase service account: `firebase-adminsdk-fbsvc@node-firestore-service.iam.gserviceaccount.com`

Admin SDK configuration snippet (Node.js)
```js
var admin = require("firebase-admin");

var serviceAccount = require("path/to/serviceAccountKey.json");

admin.initializeApp({
  credential: admin.credential.cert(serviceAccount)
});
```

package.json
```json
{
  "type": "module",
  "dependencies": {
    "firebase-admin": "^13.7.0",
    "fs-extra": "^11.3.4"
  }
}
```

```js
import admin from "firebase-admin";
import fs from "fs";
import path from "path";
import { fileURLToPath } from "url";

const __filename = fileURLToPath(import.meta.url);
const __dirname = path.dirname(__filename);

/**
 * Initializes the Firebase Admin SDK and returns the Firestore instance.
 * The SDK is only initialized once per process to avoid duplicate app setup.
 *
 * @returns {admin.firestore.Firestore} The initialized Firestore client.
 */
export function initializeFirestore() {
  if (!admin.apps.length) {
    const serviceAccountPath = path.join(__dirname, "serviceAccountKey.json");
    const serviceAccount = JSON.parse(
      fs.readFileSync(serviceAccountPath, "utf-8")
    );

    admin.initializeApp({
      credential: admin.credential.cert(serviceAccount),
    });
  }

  return admin.firestore();
}
```

| General - Your project | Firebase Cloud Messaging API (V1) |
| :-- | :-- |
| **Project ID**: A user-assigned unique identifier for your Firebase project.<br>This identifier may appear in URLs or names for some Firebase resources,<br>but it should generally be treated as a convenience alias to reference your project.<br/><img width="350" height="300" alt="image" src="https://github.com/user-attachments/assets/46d09a96-624d-4c4a-bec9-ff221bebb123" /> | [Firebase Cloud Messaging (FCM) Status Dashboard](https://status.firebase.google.com/cloud-messaging/?_gl=1*15ijnor*_ga*MTc4NDE0MjYzOC4xNzg1MzMzNjc0*_ga_CW55HF8NVT*czE3ODUzMzg2MzgkbzIkZzEkdDE3ODUzNDEzOTkkajE0JGwwJGgw)<br/><br/><img width="350" height="300" alt="image" src="https://github.com/user-attachments/assets/4170bbb0-d9ea-4ef2-97d1-8e084965af3a" /> |

----

#### How do I generate and download the `serviceAccountKey.json` file securely from the Firebase Console? 

To generate and download your serviceAccountKey.json file, follow these step-by-step instructions directly in the Firebase Console:

> Step 1: Generate and Download the Key

 1. Open the Firebase Console and select your project (`node-firestore-service`).
 2. In the left-hand sidebar, click the Gear icon (⚙️) next to Project Overview and select Project settings.
 3. Click on the Service accounts tab at the top of the page.
 4. Under the Firebase Admin SDK section, make sure "Node.js" is selected, and click the Generate new private key button.
 5. Read the security warning in the modal that appears, and click Generate key.
 6. A JSON file will automatically download to your computer. Move it into your project folder and rename it to `serviceAccountKey.json`.

> Step 2: Secure Your Key File (Critical!)

A service account key is equivalent to a master password for your entire database. Because it bypasses all Security Rules, anyone with access to this file can read, modify, or delete all of your data.

 * **Add it to `.gitignore`**: Immediately open your project's `.gitignore` file and add the filename so you never accidentally commit it to a public GitHub repository:
   ```js
   # Ignore Firebase Admin Credentials
   serviceAccountKey.json
   ```
 * **Never deploy to the client**: This file must stay exclusively on your server or backend environment. Never include it in frontend client apps (like React, iOS, or Android).
 * **Use Environment Variables (Even More Secure)**: Instead of keeping a JSON file in your code folder, set the `GOOGLE_APPLICATION_CREDENTIALS` environment variable in your production host pointing to the path of your key. Node.js will automatically detect and authenticate using Application Default Credentials (ADC) without requiring you to pass credentials directly in your code.

`serviceAccountKey.json` - `firebase-adminsdk-fbsvc@`**`node-firestore-service`**`.iam.gserviceaccount.com`
```json
{
  "type": "service_account",
  "project_id": "node-firestore-service",
  "private_key_id": "e9141**********db9b9721**********a8b8cd1",
  "private_key": "-----BEGIN PRIVATE KEY-----\n*****\n-----END PRIVATE KEY-----\n",
  "client_email": "firebase-adminsdk-fbsvc@node-firestore-service.iam.gserviceaccount.com",
  "client_id": "1071655**********6988",
  "auth_uri": "https://accounts.google.com/o/oauth2/auth",
  "token_uri": "https://oauth2.googleapis.com/token",
  "auth_provider_x509_cert_url": "https://www.googleapis.com/oauth2/v1/certs",
  "client_x509_cert_url": "https://www.googleapis.com/robot/v1/metadata/x509/firebase-adminsdk-fbsvc%40node-firestore-service.iam.gserviceaccount.com",
  "universe_domain": "googleapis.com"
}
```

