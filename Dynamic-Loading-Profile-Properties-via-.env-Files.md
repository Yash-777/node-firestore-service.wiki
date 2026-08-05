#### Dynamic Loading Profile Properties via `.env` Files

To support dynamic environment profiling (like switching between `.env.local` and `.env.dev`), you need to adapt your code, update your `.gitignore`, and add start scripts to your `package.json`.

Here is the complete setup to implement this cleanly in ES Modules.

1. Corrected Code (`env.js`)

We will dynamically determine which environment file to load based on process.env.NODE_ENV. We will also upgrade your boilerplate by replacing the manual fileURLToPath with Node's native import.meta.dirname.

```js
// common/src/config/env.js
import dotenv from "dotenv";
import path from "path";

// 3 levels up is the repo root. import.meta.dirname replaces __dirname in ESM natively!
const REPO_ROOT = path.join(import.meta.dirname, "..", "..", "..");

// Determine environment (defaults to 'local')
const envMode = process.env.NODE_ENV || "local";

// Resolve target env file path (e.g., <root>/.env.local or <root>/.env.dev)
const envFilePath = path.join(REPO_ROOT, `.env.${envMode}`);

// 1. Load the specific environment profile (takes priority)
dotenv.config({ path: envFilePath });

// 2. Load the base .env file as a fallback for shared/non-sensitive variables
const baseEnvPath = path.join(REPO_ROOT, ".env");
dotenv.config({ path: baseEnvPath });

export function readEnv(key, { required = false, default: fallback } = {}) {
  const value = process.env[key] ?? fallback;

  if (required && (value === undefined || value === "")) {
    throw new Error(`Missing required environment variable: ${key}`);
  }

  return value;
}
```

2. Guarding Secrets (`.gitignore`)

Because `.env.local` is designed for your private, local credentials (like your secret Firebase service account key), it must never be committed to git.

Add the following to your root .gitignore:
```git
# Ignore local-only environment configurations
.env.local
.env.*.local

# Optional: If you want to commit public templates instead of real secrets
!.env.example
```

3. Changes in `package.json`

To tell your Node project which environment profile to load, you must pass the `NODE_ENV` variable during startup.

To ensure this works across all operating systems (Mac, Linux, and Windows), it is best practice to use the cross-env package.

Install the helper packages:
```shell
npm install dotenv cross-env
```
Configure your `package.json` scripts:
```json
{
  "name": "firestore-service",
  "version": "1.0.0",
  "type": "module",
  "scripts": {
    "start:local": "cross-env NODE_ENV=local node index.js",
    "start:dev": "cross-env NODE_ENV=dev node index.js"
  },
  "dependencies": {
    "cross-env": "^7.0.3",
    "dotenv": "^16.4.5"
  }
}
```
Now, running `npm run start:dev` will load your `.env.dev` variables, while `npm run start:local` will load your `.env.local` configurations