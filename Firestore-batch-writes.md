#### Firestore batch writes

Using Firestore batch writes (db.batch()) is highly recommended because it groups multiple document writes into a single atomic transaction, reducing the number of network requests and significantly speeding up the execution.

```js
import { initializeAppWithCreds } from "../initHelper.js";
import { HelperClass } from "../HelperClass.js";

const db = initializeAppWithCreds("D:/firebase/serviceAccountKeyYash.json");
const cityData = HelperClass.getJsonDataFromCurrentDir("Cities_Italy.json");

/**
 * Overrides the city master data in Cloud Firestore using recursive deletion
 * followed by batched document writes.
 *
 * @param {number} [batchSize=50] - The number of write operations to commit at once. Max 500.
 * @returns {Promise<void>}
 */
async function overrideCityMaster(batchSize = 50) {
  try {
    const rootRef = db.collection("realtimedb/cities/data");
    console.log("\n Overriding city master...");

    // Step 1: Delete old docs (recursive)
    await db.recursiveDelete(rootRef);
    console.log(" Deleted existing realtimedb/cities/data");

    // Step 2: Insert new data in batches
    const countries = cityData.__data;
    let batch = db.batch();
    let count = 0;

    for (const countryCode of Object.keys(countries)) {
      const languages = countries[countryCode];

      for (const languageCode of Object.keys(languages)) {
        const cities = languages[languageCode];

        for (const item of cities) {
          const docId = item.code;

          if (!docId) {
            console.log(" Skipping invalid item:", item);
            continue;
          }

          const ref = rootRef
            .doc(countryCode)
            .collection(languageCode)
            .doc(docId);

          // Add write operation to batch
          batch.set(ref, item);
          count++;

          console.log(` /${countryCode}/${languageCode}/${docId}`);

          // Commit batch once target size is reached
          if (count >= batchSize) {
            await batch.commit();
            console.log(` Committed batch of ${count} operations.`);
            batch = db.batch();
            count = 0;
          }
        }
      }
    }

    // Commit any remaining writes
    if (count > 0) {
      await batch.commit();
      console.log(` Committed final batch of ${count} operations.`);
    }

    console.log("\n Override completed successfully ");
  } catch (err) {
    console.error(" Error:", err);
  }
}

// Run the script with batch size of 50
overrideCityMaster(50);
```

To detect duplicates, we introduce a Set to track the full destination path (${countryCode}/${languageCode}/${docId}) of each item.

If a duplicate path is encountered, a warning is printed to the console. This is especially important for batched writes, as Firestore will fail a batch transaction if it contains multiple write operations targeting the exact same document path.

```js
/**
 * Overrides the city master data in Cloud Firestore using recursive deletion
 * followed by batched document writes. Warns on duplicate document IDs.
 *
 * @param {number} [batchSize=50] - The number of write operations to commit at once. Max 500.
 * @returns {Promise<void>}
 */
async function importCitiesWithBatchWrites(batchSize) {
  try {
    const rootRef = db.collection("realtimedb/cities/data");
    console.log("\n Overriding city master...");

    // Step 1: Delete old docs (recursive)
    await db.recursiveDelete(rootRef);
    console.log(" Deleted existing realtimedb/cities/data");

    // Step 2: Insert new data in batches
    const countries = cityData.__data;
    let batch = db.batch();
    let count = 0;

    // Set to track and warn on duplicate paths
    const seenPaths = new Set();

    for (const countryCode of Object.keys(countries)) {
      const languages = countries[countryCode];

      for (const languageCode of Object.keys(languages)) {
        const cities = languages[languageCode];

        for (const item of cities) {
          const docId = item.code;

          if (!docId) {
            console.log(" Skipping invalid item:", item);
            continue;
          }

          const pathKey = `${countryCode}/${languageCode}/${docId}`;

          // Check for duplicate path before adding to batch
          if (seenPaths.has(pathKey)) {
            console.warn(`⚠️ WARNING: Duplicate docId detected! /${pathKey} will overwrite the previous entry.`);
          } else {
            seenPaths.add(pathKey);
          }

          const ref = rootRef
            .doc(countryCode)
            .collection(languageCode)
            .doc(docId);

          batch.set(ref, item);
          count++;

          console.log(` /${countryCode}/${languageCode}/${docId}`);

          if (count >= batchSize) {
            await batch.commit();
            console.log(` Committed batch of ${count} operations.`);
            batch = db.batch();
            count = 0;
          }
        }
      }
    }

    if (count > 0) {
      await batch.commit();
      console.log(` Committed final batch of ${count} operations.`);
    }

    console.log("\n Override completed successfully ");
  } catch (err) {
    console.error(" Error:", err);
  }
}

// Run the script with batch size of 100
importCitiesWithBatchWrites(100);
```