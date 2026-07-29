#### ES6 import/export

> **How can I configure my package.json to support modern ES6 import syntax instead of standard CommonJS require()?**

To enable modern **ES6 import/export** syntax natively in Node.js, you need to add the **`"type": "module"`** field to your package.json [2].

1. The package.json Configuration

Here is how you add it:
```json
{
  "name": "firestore-practice",
  "version": "1.0.0",
  "type": "module",  // <-- Add this line to enable ES6 module (ESM) syntax
  "main": "app.js",
  "dependencies": {
    "firebase-admin": "^14.2.0"
  }
}
```
2. Export & Import Examples: CommonJS vs. ES6

Let's look at how to export and import a custom database utility function using both systems.

Option A: CommonJS (Standard Node.js require)

Use this if "type": "module" is not in your package.json [2].

Exporting (db.js):
```js
// db.js
function getDbStatus() {
  return "Database is active and ready!";
}

// CommonJS export syntax
module.exports = { getDbStatus };
```
Importing (app.js):
```js
// app.js
// CommonJS require syntax
const { getDbStatus } = require('./db.js');

console.log(getDbStatus());
```
Option B: ES6 Modules (Modern import)

Use this when "type": "module" is in your package.json [2].

Exporting (db.js):
```js
// db.js
// ES6 named export syntax
export function getDbStatus() {
  return "Database is active and ready!";
}
```
Importing (app.js):
```js
// app.js
// ES6 import syntax. 
// CRITICAL: In Node.js ESM, you MUST explicitly include the ".js" file extension!
import { getDbStatus } from './db.js'; 

console.log(getDbStatus());
```


----

Here is a ready-to-use package.json file configured to set up the necessary modules for Cloud Firestore in a Node.js project. It includes both the Admin SDK (for servers and backend scripts) and the Client SDK (for web, mobile, and end-user environments).

```json
{
  "name": "firestore-practice",
  "version": "1.0.0",
  "description": "A practice project for learning and executing Cloud Firestore operations",
  "main": "app.js",
  "scripts": {
    "start": "node app.js"
  },
  "keywords": [
    "firebase",
    "firestore",
    "node",
    "nosql"
  ],
  "author": "Your Name",
  "license": "ISC",
  "dependencies": {
    "firebase-admin": "^14.2.0",
    "firebase": "^12.14.0"
  }
}
```
Which Firestore dependency should you use?
 * firebase-admin (Recommended for Backend / Standalone Scripts): This is the official administrative SDK for Firebase. You should use this package if you are writing backend code, API servers, or Cloud Functions. It bypasses Firestore Security Rules and grants full administrative access to your database using a secure service account credential.
 * firebase (Recommended for Web / End-Users): This is the standard client-side SDK. Use this package if you are building web/frontend applications (like React, Vue, or Next.js) or client-side Node.js applications (such as desktop or IoT apps). This SDK authenticates end-users and is strictly bound by your Firestore Security Rules.

----

> **How do I write my main Firebase Admin initialization file as an ES6 module so other files can import the db instance?**

To write your Firebase Admin initialization as an ES6 module, you will set up a main configuration file that initializes the Admin SDK and exports the db (Firestore) instance [6]. Any other file in your project can then import that db instance and perform operations [5].

Here is how you can set this up with two clean, modern files:

1. The Initialization File (firebase.js)

In ES Modules, directly importing JSON files requires either the modern with { type: 'json' } import attribute or reading the file using the filesystem module (fs). To ensure maximum compatibility across all Node.js environments, reading the file with fs is highly recommended.
```js
// firebase.js
import { initializeApp, cert } from 'firebase-admin/app';
import { getFirestore } from 'firebase-admin/firestore';
import { readFileSync } from 'fs';

// Safely read and parse the service account JSON in ES Modules
const serviceAccount = JSON.parse(
  readFileSync(new URL('./serviceAccountKey.json', import.meta.url))
);

// Initialize Firebase Admin
initializeApp({
  credential: cert(serviceAccount)
});

// Export the Firestore 'db' instance as a named export
export const db = getFirestore();
```
2. Importing and Using the db Instance (app.js)

Now, any other file in your project can import your initialized db instance. Remember, in Node.js ES Modules, you must explicitly include the .js extension when importing local files.
```js
// app.js
import { db } from './firebase.js'; // Note the explicit '.js' extension

async function getPracticingUsers() {
  try {
    console.log("Fetching users from Firestore...");
    const snapshot = await db.collection('users').get();
    
    if (snapshot.empty) {
      console.log("No documents found in 'users' collection.");
      return;
    }

    snapshot.forEach(doc => {
      console.log(`User ID: ${doc.id} =>`, doc.data());
    });
  } catch (error) {
    console.error("Error fetching documents:", error);
  }
}

getPracticingUsers();
```

---

> 

1. Visualizing the (default) Database JSON Structure

Even though Firestore is NoSQL, here is how the hierarchical layout of your (default) database looks when mapped to a JSON structure:
```json
{
  "users": {                       // <-- Root-level Collection
    "user_abc": {                 // <-- Document ID
      "name": "Jane Doe",         // <-- Field (string)
      "email": "jane@example.com",// <-- Field (string)
      "role": "developer",        // <-- Field (string)
      "projects": {               // <-- Nested Subcollection
        "project_123": {          // <-- Subcollection Document
          "title": "Practice App",
          "status": "active"
        }
      }
    }
  }
}
```
2. Standalone Node.js File (CRUD + Real-time Operations)

This script uses the Firebase Admin SDK [6]. It connects to your (default) database automatically, performs standard CRUD operations, and spins up a real-time listener to track updates instantly [5].

First, install the library in your project directory:
```cmd
npm install firebase-admin --save
```
Create a file named app.js and add the following code:
```js
const { initializeApp, cert } = require('firebase-admin/app');
const { getFirestore } = require('firebase-admin/firestore');

// 1. CONNECT: Download serviceAccountKey.json from your Firebase Console
// Settings -> Project Settings -> Service Accounts -> Generate New Private Key
const serviceAccount = require('./serviceAccountKey.json');

initializeApp({
  credential: cert(serviceAccount)
});

// Since we are on Spark, this automatically connects to the '(default)' database
const db = getFirestore(); 

async function runOperations() {
  // Reference to the document: collection("users") -> document("user_abc")
  const docRef = db.collection('users').doc('user_abc');

  // --- C: CREATE (or Set) ---
  console.log("1. Creating Document...");
  await docRef.set({
    name: "Jane Doe",
    email: "jane@example.com",
    role: "developer"
  });

  // --- R: READ (One-time fetch) ---
  console.log("2. Fetching Document (One-time)...");
  const snapshot = await docRef.get();
  if (snapshot.exists) {
    console.log("Fetched Data:", snapshot.data());
  }

  // --- REAL-TIME CONNECTION (onSnapshot) ---
  console.log("3. Setting up Real-time Listener (Listening for changes)...");
  const unsubscribe = docRef.onSnapshot(docSnapshot => {
    if (docSnapshot.exists) {
      console.log("[REAL-TIME VIEW] Current Data:", docSnapshot.data());
    } else {
      console.log("[REAL-TIME VIEW] Document does not exist.");
    }
  });

  // Wait 1.5 seconds to simulate an update coming in
  await new Promise(resolve => setTimeout(resolve, 1500));

  // --- U: UPDATE ---
  console.log("4. Updating Document...");
  await docRef.update({
    role: "senior developer"
  });

  // Wait another 1.5 seconds to observe the real-time update in console
  await new Promise(resolve => setTimeout(resolve, 1500));

  // --- D: DELETE ---
  console.log("5. Cleaning up & Deleting Document...");
  unsubscribe(); // Turn off the real-time listener first
  await docRef.delete();
  console.log("Document successfully deleted.");
}

runOperations().catch(console.error);
```
To run this file, just execute:
```
node app.js
```

---

> **What is the modern with { type: 'json' } syntax, and can I use it to import my serviceAccountKey.json directly without using fs?**  **`deprecated in Node.js`**

es, you can absolutely use it to import your serviceAccountKey.json directly without using the fs module.

The with { type: 'json' } syntax is a native ECMAScript standard called Import Attributes. In Node.js, this feature allows you to natively load JSON files directly using import statements, bringing modular JavaScript on par with traditional CommonJS require().

How the Modern Syntax Works

The syntax explicitly instructs the JavaScript engine to treat and strictly validate the imported file as JSON data. This is a crucial security feature that prevents a server from serving malicious executable code disguised as a JSON file.

Here is how you can write your clean, filesystem-free `firebase.js` file:
```js
// firebase.js
import { initializeApp, cert } from 'firebase-admin/app';
import { getFirestore } from 'firebase-admin/firestore';

// Modern, native ES6 JSON import
import serviceAccount from './serviceAccountKey.json' with { type: 'json' };

initializeApp({
  credential: cert(serviceAccount)
});

export const db = getFirestore();
```
⚠️ A Few Quick Things to Keep in Mind:
 * **Default Export Only**: Imported JSON modules only ever expose a single default export. You cannot use named imports (e.g., `import { project_id } from './key.json');` you must import the entire object under a single name (like serviceAccount).
 * Standard Syntax: Always use the with keyword. You may occasionally see older blog posts using assert `{ type: 'json' }`, but that syntax is now deprecated in Node.js and should be avoided.

---

> **Can I still use globally defined `Node.js` variables like `__dirname or __filename` when I switch to "type": "module"? **

```js
import path from "path";
import { fileURLToPath } from "url";

const __filename = fileURLToPath(import.meta.url);
const __dirname = path.dirname(__filename);

const serviceAccountPath = path.join(__dirname, "serviceAccountKey.json");
const serviceAccount = JSON.parse(
  fs.readFileSync(serviceAccountPath, "utf-8")
);
```

Natively, no. The global variables __dirname and __filename do not exist in ES Modules and will throw a ReferenceError if you try to use them directly.

However, the boilerplate code you provided is the classic, correct way of manually recreating them in ES Modules.

But there is great news: in modern Node.js, you no longer need that boilerplate!

1. The Modern Way (**`import.meta.dirname`**)

Node.js natively resolved this pain point by introducing **`native equivalents directly`** on the `import.meta object`. You can use these instantly without importing url or reconstructing anything:
 * `import.meta.dirname` (Equivalent to `__dirname`)
 * `import.meta.filename` (Equivalent to `__filename`)

Here is how clean your file-reading code becomes:
```js
import path from "path";
import fs from "fs";

// No boilerplate needed! Native to Node.js
const serviceAccountPath = path.join(import.meta.dirname, "serviceAccountKey.json");

const serviceAccount = JSON.parse(
  fs.readFileSync(serviceAccountPath, "utf-8")
);
```
2. The Ultimate ESM Way (Bypass fs entirely)

Since you are using ES Modules, you can skip the filesystem module (fs), path, and directory calculations completely by using Import Attributes to load your JSON directly:
```js
// Native, zero-boilerplate, one-line JSON import!
import serviceAccount from './serviceAccountKey.json' with { type: 'json' };
```
Using import attributes is the most robust and modern approach for loading your service account key in an ES Module environment.
