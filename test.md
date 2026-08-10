
Looking at the JSON structure, there's a masterDocKey level that should be part of the Firestore path. Currently it's being iterated but not incorporated into the document path.
The path should be:
```
<root>/<masterDocKey>/<languageCode>/<countryCode>

<root>/<masterDocKey>/<languageCode>/<countryCode>/cities/<cityCode>
```


```
[ERROR] [graphql] Failed to start GraphQL service: Error: Unknown type "CountryCity". Did you mean "Country" or "CountryMaster"?

Unknown type "CountryCity". Did you mean "Country" or "CountryMaster"?
    at assertValidSDL (D:\RE_International\node-firestore-service\node_modules\graphql\validation\validate.js:203:11)

--------------

[ERROR] [graphql] Failed to start GraphQL service: Error: Query.getAllCountriesWithEmptyCities defined in resolvers, but not in schema
    at addResolversToSchema (file:///D:/RE_International/node-firestore-service/node_modules/@graphql-tools/schema/esm/addResolversToSchema.js:80:39)

--------------

solution when using await its function has to be async.
Resolver Route => getAllDealers: async () => getAllDealers(),


file:///D:/node-firestore-service/webmodule/graphql/src/services/dealerMasterService.js:10
  const { db, collectionRef } = await resolveCollectionRef(env.firestore.databaseId, env.firestore.dealerCollectionPath);
                                ^^^^^

SyntaxError: Unexpected reserved word
    at compileSourceTextModule (node:internal/modules/esm/utils:349:16)
    at ModuleLoader.moduleStrategy (node:internal/modules/esm/translators:106:18)
    at #translate (node:internal/modules/esm/loader:544:12)
    at ModuleLoader.loadAndTranslate (node:internal/modules/esm/loader:591:27)
```

---

Done. Now these commands work:
 * `npm start:local --watch --workspace=standalone\import -- fetch` (importAllCountries)
 * `npm run start:dealer:local --watch --workspace=standalone\import -- fetch` (importDealerMaster)

```js
 "scripts": {
    "start:graphql": "npm run start --workspace=webmodule/graphql",
    "dev:graphql": "npm run dev --workspace=webmodule/graphql",
    "standalone:import": "npm run start --workspace=standalone/import",
    "start:local": "npm run start:local --workspace=standalone/import",
    "start:dev": "npm run start:dev --workspace=standalone/import"
  }

  "scripts": {
    "start": "cross-env node src/importAllCountries.js",
    "start:local": "cross-env NODE_ENV=local node src/importAllCountries.js",
    "start:dev": "cross-env NODE_ENV=dev node src/importAllCountries.js",
    "start:dealer": "cross-env node src/importDealerMaster.js",
    "start:dealer:local": "cross-env NODE_ENV=local node src/importDealerMaster.js",
    "start:dealer:dev": "cross-env NODE_ENV=dev node src/importDealerMaster.js"
  },
```

```
npm run start:local --workspace=standalone\import -- fetch


npm run start:dealer --workspace=standalone\import -- created

PS D:\RE_International\node-firestore-service> npm run start:dealer --workspace=standalone\import -- cleard 

> node-firestore-service-import@1.0.0 start:dealer
> cross-env node src/importDealerMaster.js cleard

Loading environment variables from .env or .env.local...
Loading environment variables from .env...
[2026-08-06T18:44:28.498Z] [INFO] [import] Clearing master_data/dealers/items...
[2026-08-06T18:44:30.320Z] [INFO] [import] Clear completed successfully.
PS D:\RE_International\node-firestore-service> npm run start:dealer --workspace=standalone\import -- created

> node-firestore-service-import@1.0.0 start:dealer
> cross-env node src/importDealerMaster.js created

Loading environment variables from .env or .env.local...
Loading environment variables from .env...
Importing dealer master data into Firestore...
Loading DealerMaster.json and resolving Firestore collection...
Importing dealer master data for 1 countries...
 Inserted master_data,countries,items/FR/en/IDF/Paris/FR001
 Inserted master_data,countries,items/FR/hi/IDF/Paris/FR001

```

---


```
Two quick options.
Run the script file directly (works from repo root): node .\standalone\import\src\importAllCountries.js fetch
Or run the package's start script (preserves npm env): npm --prefix .\standalone\import start -- fetch

Why your previous command failed: the root package.json workspaces probably still reference standalone\import-countries.
To restore the workspace command, update that entry to "standalone/import" and then this will work:
 npm start --workspace=standalone\import -- fetch

Want me to update the root package.json workspace entry?
```

---

```
  const { db, collectionRef } = await resolveCollectionRef(env.firestore.databaseId, env.firestore.collectionPath);

export async function resolveCollectionRef(databaseId, collectionPath) {
  const db = await getDb({ databaseId: databaseId });
  const collectionRef = resolveCollection(db, collectionPath);
  return { db, collectionRef };
}

FIRESTORE_COUNTRY_COLLECTION_PATH=master_data/countries/items
FIRESTORE_COUNTRYMASTER_COLLECTION_PATH=master_data/countrymaster/items
FIRESTORE_DEALER_COLLECTION_PATH=master_data/dealers/items

index.js -> export { readEnv, firestore } from "./config/env.js";

export const firestore = {
  // Dynamic Firestore database name (Firebase projects can host several
  // named databases). Defaults to the project's default database.
  databaseId: readEnv("FIRESTORE_DATABASE_ID", { default: "(default)" }),

  // Dynamic collection path, e.g. "master_data/countries/items".
  // Split on "/" so callers can pass it straight into resolveCollection().
  countryCollectionPath: readEnv("FIRESTORE_COUNTRY_COLLECTION_PATH", {
    default: "master_data/countries/items",
  }).split("/"),
  // Dynamic collection path, e.g. FIRESTORE_COUNTRYMASTER_COLLECTION_PATH=master_data/countrymaster/items.
  // Split on "/" so callers can pass it straight into resolveCollection().
  countryMasterCollectionPath: readEnv("FIRESTORE_COUNTRYMASTER_COLLECTION_PATH", {
    default: "master_data/country_master/items",
  }).split("/"),
  dealerCollectionPath: readEnv("FIRESTORE_DEALER_COLLECTION_PATH", {
    default: "master_data/dealers/items",
  }).split("/"),
};

import { firestore as commonFirestore } from "@node-firestore-service/common";
export const env = {
  firestore: {
    databaseId: commonFirestore.databaseId,
    collectionPath: commonFirestore.countryCollectionPath,
    dealerCollectionPath: commonFirestore.dealerCollectionPath,
  },
};

import { readEnv, firestore as commonFirestore } from "@node-firestore-service/common";

  firestore: {
    databaseId: commonFirestore.databaseId,
    collectionPath: commonFirestore.countryCollectionPath,
    collectionMasterPath: commonFirestore.countryMasterCollectionPath,
    dealerCollectionPath: commonFirestore.dealerCollectionPath,
  },
```

---


Here is a clean, reusable asynchronous function designed to connect to the correct database (default or organization-specific) and read all documents from the specified collection:

```
const { getFirestore } = require('firebase-admin/firestore');
```

error

```
ReferenceError: require is not defined in ES module scope, you can use import instead
This file is being treated as an ES module because it has a '.js' file extension and 'node-firestore-service\standalone\import-countries\package.json' contains "type": "module". To treat it as a CommonJS script, rename it to use the '.cjs' file extension.
    at file:///D:/node-firestore-service/standalone/import-countries/src/importAllCountries.js:130:26
    at ModuleJob.run (node:internal/modules/esm/module_job:303:25)
    at async onImport.tracePromise.__proto__ (node:internal/modules/esm/loader:663:26)
    at async asyncRunEntryPointWithESMLoader (node:internal/modules/run_main:99:5)
```

solution:
```js
/** @type {Record<string, () => Promise<void>>} Command name -> handler. */
const COMMANDS = {
  create: createCountries,
  fetch: fetchCountries,
  read: () => readCollection(env.firestore.databaseId, env.firestore.collectionPath[env.firestore.collectionPath.length - 1]),
  update: updateCountries,
  clear: clearCountries,
};

//const { getFirestore } = require('firebase-admin/firestore');
import { getFirestore } from "firebase-admin/firestore";

/**
 * Reads all documents from a specified collection inside a given database.
 * 
 * @param {string} dbIdOrName - The database ID (e.g., '(default)', 'org-database-id')
 * @param {string} collectionName - The name of the collection to read
 * @returns {Promise<Array<object>>} An array of documents containing IDs and data
 */
async function readCollection(dbIdOrName, collectionName) {
  try {
    // Check if we need the default database or a named database
    const isDefault = !dbIdOrName || dbIdOrName === 'default' || dbIdOrName === '(default)';
    
    const { db, collectionRef } = await resolveCountriesCollection(env.firestore);
    // getFirestore() with no args targets '(default)', otherwise targets the named DB
    //const db = isDefault ? getFirestore() : getFirestore(dbIdOrName);

    // Fetch the collection
    //const snapshot = await db.collection(collectionName).get();
    const snapshot = await collectionRef.get();

    if (snapshot.empty) {
      console.log(`No documents found in ${collectionName} for database: ${dbIdOrName}`);
      return [];
    }

    // Map the documents to a clean array of objects
    const results = snapshot.docs.map(doc => ({
      id: doc.id,
      ...doc.data()
    }));
    console.log(`Fetched ${results.length} documents from ${collectionName} in database: ${dbIdOrName}`);
    console.log(`Full collection as JSON:`, JSON.stringify(results, null, 2));
    return results;
  } catch (error) {
    console.error(`Error reading collection "${collectionName}" from database "${dbIdOrName}":`, error);
    throw error;
  }
}
```

----

```js
async function createCountries() {
  const { countries, collectionRef } = await loadCountriesAndCollection();
  const codes = Object.keys(countries);
  logger.info(`Creating ${codes.length} countries in ${env.firestore.collectionPath.join("/")}...`);

  // Define the rootRef collection
  const rootRef = collectionRef;

  for (const countryCode of Object.keys(countries)) {
    const countryData = countries[countryCode];

    if (!countryData || !countryData.countryCode || !countryData.countryName) {
      console.log(" Skipping invalid country item:", countryData);
      continue;
    }

    // 2. Destructure 'locales' to extract base country fields
    const { locales, ...countryFields } = countryData;

    // 3. Write the top-level Country document
    const countryRef = rootRef.doc(countryCode);
    await countryRef.set(countryFields);
    console.log(`✅ Inserted Country: countryListItems/${countryCode}`);

    // 4. Loop through and write the 'locales' subcollection
    if (locales) {
      for (const localeCode of Object.keys(locales)) {
        const localeData = locales[localeCode];
        
        // Destructure 'states' to extract base locale fields
        const { states, ...localeFields } = localeData;

        // Path: countryListItems/{countryCode}/locales/{localeCode}
        const localeRef = countryRef.collection('locales').doc(localeCode);
        await localeRef.set(localeFields);
        console.log(`  └─ ✅ Inserted Locale: locales/${localeCode}`);

        // 5. Loop through and write the 'states' subcollection
        if (states) {
          for (const stateCode of Object.keys(states)) {
            const stateData = states[stateCode];

            // Path: countryListItems/{countryCode}/locales/{localeCode}/states/{stateCode}
            const stateRef = localeRef.collection('states').doc(stateCode);
            await stateRef.set(stateData);
            console.log(`      └─ ✅ Inserted State: states/${stateCode}`);
          }
        }
      }
    }
  }

  logger.info("Create completed successfully.");
}
```