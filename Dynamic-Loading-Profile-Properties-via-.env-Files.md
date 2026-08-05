#### Dynamic Loading Profile Properties via `.env` Files

To support dynamic environment profiling (like switching between `.env.local` and `.env.dev`), you need to adapt your code, update your `.gitignore`, and add start scripts to your `package.json`.

Here is the complete setup to implement this cleanly in ES Modules.

> 1. **Code (`env.js`)**

We will dynamically determine which environment file to load based on `process.env.NODE_ENV`. We will also upgrade your boilerplate by replacing the manual fileURLToPath with Node's native `import.meta.dirname`.

```js
// common/src/config/env.js
import dotenv from "dotenv";
import path from "path";
import fs from "fs";

// This file lives at <repo-root>/common/src/config/env.js, so 3 levels up
// is always the repo root — regardless of which workspace's script is
// actually running (npm sets process.cwd() to the workspace folder, e.g.
// standalone/import-countries, not the repo root). Resolving the path this
// way means a single .env at the repo root covers every module, with no
// per-workspace .env files needed.
//const ROOT_ENV_PATH = path.join(__dirname, "..", "..", "..", ".env");

// Adjusted path logic depending on where your env.js file is stored.
// If env.js is in src/config/env.js, 3 levels up is the repository root.
const REPO_ROOT = path.join(import.meta.dirname, "..", "..", "..");

const envMode = process.env.NODE_ENV; // can be "dev", "local", or undefined

if (envMode === "dev") {
  console.log("Loading environment variables from .env.dev...");

  const devEnvPath = path.join(REPO_ROOT, ".env.dev");

  // If environment is dev, but .env.dev is missing, throw exception and crash
  if (!fs.existsSync(devEnvPath)) {
    throw new Error(
      `CRITICAL ERROR: Environment is set to "dev", but the required configuration file is missing at: ${devEnvPath}`
    );
  }

  dotenv.config({ path: devEnvPath });
} else if (envMode === "local") {
  console.log("Loading environment variables from .env.local...");

  const localEnvPath = path.join(REPO_ROOT, ".env.local");

  // If environment is local, but .env.local is missing, throw exception and crash
  if (!fs.existsSync(localEnvPath)) {
    throw new Error(
      `CRITICAL ERROR: Environment is set to "local", but the required configuration file is missing at: ${localEnvPath}`
    );
  }

  dotenv.config({ path: localEnvPath });
} else {
  console.log("Loading environment variables from .env or .env.local...");
  const baseEnvPath = path.join(REPO_ROOT, ".env");
  const localEnvPath = path.join(REPO_ROOT, ".env.local");

  // Fallback chain: 
  // 1. Try to load .env
  // 2. If .env is not available, default to .env.local
  if (fs.existsSync(baseEnvPath)) {
    console.log("Loading environment variables from .env...");
    dotenv.config({ path: baseEnvPath });
  } else if (fs.existsSync(localEnvPath)) {
    console.log("Loading environment variables from .env.local...");
    dotenv.config({ path: localEnvPath });
  } else {
    console.warn("Warning: Neither '.env' nor '.env.local' was found at root.");
    throw new Error(
      `CRITICAL ERROR: Neither '.env' nor '.env.local' was found at root.`
    );
  }
}

/**
 * Reads a single environment variable with an optional default, throwing
 * when it is marked required but absent. Centralizing this in `common`
 * means every module (webmodule/graphql, standalone/import-countries)
 * resolves configuration the exact same way, instead of each package
 * reaching into `process.env` directly.
 *
 * @param {string} key - Environment variable name.
 * @param {object} [options]
 * @param {boolean} [options.required=false] - Throw if the value is missing.
 * @param {string} [options.default] - Fallback value when unset.
 * @returns {string|undefined} The resolved value.
 * @throws {Error} If `required` is true and no value/default is available.
 */
export function readEnv(key, { required = false, default: fallback } = {}) {
  const value = process.env[key] ?? fallback;

  if (required && (value === undefined || value === "")) {
    throw new Error(`Missing required environment variable: ${key}`);
  }

  return value;
}
```

> **2. Guarding Secrets (`.gitignore`)**

Because `.env.local` is designed for your private, local credentials (like your secret Firebase service account key), it must never be committed to git.

Add the following to your root `.gitignore`:
```git
# Ignore local-only environment configurations
.env.local
.env.*

# Optional: If you want to commit public templates instead of real secrets
!.env.example
```

> 3. **Changes in `package.json`**

To tell your Node project which environment profile to load, you must pass the `NODE_ENV` variable during startup.

To ensure this works across all operating systems (Mac, Linux, and Windows), it is best practice to use the cross-env package.

Before install:
```
Error: 'cross-env' is not recognized as an internal or external command,
operable program or batch file.
npm error command failed
```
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
    "start": "cross-env node src/importAllCountries.js",
    "start:local": "cross-env NODE_ENV=local node src/importAllCountries.js",
    "start:dev": "cross-env NODE_ENV=dev node src/importAllCountries.js"
  },
  "dependencies": {
    "cross-env": "^7.0.3",
    "dotenv": "^16.4.5"
  }
}
```
Now, running `npm run start:dev` will load your `.env.dev` variables, while `npm run start:local` will load your `.env.local` configurations