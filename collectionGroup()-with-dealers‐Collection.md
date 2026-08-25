> What is the purpose of **`collectionGroup()`**?

By default, Firestore queries search documents inside a single, specific collection path.

`collectionGroup()` allows you to run a query across every collection in your entire database that shares the exact same collection ID (in this case, "dealers"), regardless of where they are nested in your document hierarchy [1]. This is incredibly useful for querying deep hierarchical schemas when you don't know the exact parent document IDs.

----

1. Mock Data (`dealers.json`)

```json
{
  "__data": {
    "US": {
      "en": [
        {
          "docId": "dlr_101",
          "dealerId": "D_US_01",
          "name": "Apex Austin Motors",
          "city": "Austin",
          "cityCode": "AUS",
          "isActive": true
        }
      ],
      "es": [
        {
          "docId": "dlr_102",
          "dealerId": "D_US_02",
          "name": "Motores Austin Apex",
          "city": "Austin",
          "cityCode": "AUS",
          "isActive": true
        }
      ]
    }
  }
}
```

2. Migration/Insert Script (insert.js)

This script clears the old subcollection recursively and uploads the fresh structured dataset to Firestore.

```js
import admin from "firebase-admin";

admin.initializeApp();
const db = admin.firestore();

export async function importDealers(jsonData) {
  try {
    const rootRef = db.collection("realtimedb/ffdealermaster/data");
    
    console.log("Clearing old ffdealermaster records...");
    await db.recursiveDelete(rootRef);

    const countries = jsonData.__data;
    for (const countryCode of Object.keys(countries)) {
      for (const languageCode of Object.keys(countries[countryCode])) {
        for (const item of countries[countryCode][languageCode]) {
          const { cityCode, docId, ...dealerDetails } = item;

          const ref = rootRef
            .doc(countryCode)
            .collection(languageCode).doc(cityCode)
            .collection("dealers").doc(docId);

          await ref.set(dealerDetails);
          console.log(`Inserted: ${ref.path}`);
        }
      }
    }
    console.log("Import completed successfully!");
  } catch (error) {
    console.error("Migration failed:", error);
  }
}
```

3. Service Query Class (DealerService.js)

This service class handles retrieving the data safely, respecting the returnAll flag and handling multi-language recursive fallbacks.

```js
export class DealerService {
  /**
   * @param {admin.firestore.Firestore} dbInstance - Active Firestore instance
   */
  constructor(dbInstance) {
    this.db = dbInstance;
    this.returnAll = true; // Declared inside class to toggle return behavior
  }

  async getDealers(countryCode, languageCode, regionAbbreviation) {
    let dealers = [];

    if (regionAbbreviation) {
      // Direct high-performance query
      const path = `realtimedb/ffdealermaster/data/${countryCode}/${languageCode}/${regionAbbreviation}/dealers`;
      let query = this.db.collection(path);

      if (!this.returnAll) {
        query = query.where("isActive", "==", true).limit(1);
      }

      const snapshot = await query.get();
      snapshot.forEach(doc => dealers.push({ id: doc.id, ...doc.data() }));

    } else {
      // Collection group fallback query [1]
      const prefix = `realtimedb/ffdealermaster/data/${countryCode}/${languageCode}/`;
      const snapshot = await this.db.collectionGroup("dealers").get();
      const matching = snapshot.docs.filter(doc => doc.ref.path.startsWith(prefix));

      if (matching.length > 0) {
        if (this.returnAll) {
          dealers = matching.map(doc => ({ id: doc.id, ...doc.data() }));
        } else {
          const active = matching.find(doc => doc.data().isActive === true);
          if (active) dealers.push({ id: active.id, ...active.data() });
        }
      }
    }

    // English Fallback
    if (dealers.length === 0 && languageCode !== "en") {
      console.log(`Falling back to English for ${countryCode}`);
      return this.getDealers(countryCode, "en", regionAbbreviation);
    }

    return dealers;
  }
}
```


---

initHelper.js
```js
import admin from "firebase-admin";
import fs from "fs";
import path from "path";
import { fileURLToPath } from "url";

/**
 * Initializes the Firebase Admin SDK using a service account credentials file.
 * Supports two calling patterns (overloads):
 * 1. `initializeAppWithCreds(jsFileNameFullPath)`
 * 2. `initializeAppWithCreds(dir, jsFileName)`
 * 
 * @param {string} firstParam - The directory path OR the full absolute path of the JSON credential file.
 * @param {string} [secondParam] - The JSON filename (only required if firstParam is a directory path).
 * @returns {admin.firestore.Firestore} The initialized Firestore database instance.
 * @throws {Error} If the credentials file cannot be read or parsed.
 */
export function initializeAppWithCreds(firstParam, secondParam) {
  let credentialPath;

  if (secondParam === undefined) {
    // Overload: initializeAppWithCreds(jsFileNameFullPath)
    credentialPath = firstParam;
  } else {
    // Overload: initializeAppWithCreds(dir, jsFileName)
    credentialPath = path.join(firstParam, secondParam);
  }

  try {
    const serviceAccount = JSON.parse(fs.readFileSync(credentialPath, "utf-8"));

    // Prevent re-initialization errors if the app is already configured
    if (admin.apps.length === 0) {
      admin.initializeApp({
        credential: admin.credential.cert(serviceAccount),
      });
      console.log(`Firebase Admin SDK successfully initialized.`);
    }

    return admin.firestore();
  } catch (error) {
    console.error(`Failed to initialize Firebase from path: ${credentialPath}`, error);
    throw error;
  }
}

/**
 * Initializes the Firebase Admin SDK using a service account credentials file
 * located in the same directory as this module.
 * 
 * @param {string} jsFileName - The JSON credential filename located in this module's directory.
 * @returns {admin.firestore.Firestore} The initialized Firestore database instance.
 * @throws {Error} If the credentials file cannot be read or parsed.
 */
export function initializeAppWithCredsOfCurrentDir(jsFileName) {
  const __filename = fileURLToPath(import.meta.url);
  const __dirname = path.dirname(__filename);
  
  return initializeAppWithCreds(__dirname, jsFileName);
}
```