
✅ Country Master Service Created

<details><summary>File: <code>src/services/countryMasterService.js</code>. 3 Methods with Comprehensive JavaDoc:</summary>


```js
import { db } from "../config/firebase.js";
import { docToObject, collectionToList } from "../utils/firestoreHelper.js";

/**
 * Country Master Service
 * 
 * Purpose:
 * - Provides methods to query country master data from Firestore
 * - Supports localization (different languages) per country
 * - Manages country hierarchy: Country (with multiple language variants)
 * 
 * Firestore Structure:
 * ```
 * EUrealtimedb (collection)
 *   └─ ffcountrymaster (document)
 *       └─ data (collection)
 *           └─ <countryCode> (document)  ← Country level
 *               ├─ countryCode: "IN"
 *               ├─ countryName: "India" (default English name)
 *               └─ <languageCode> (object)  ← Language variants
 *                   ├─ en: { code: "IN", name: "India" }
 *                   ├─ hi: { code: "IN", name: "भारत" }
 *                   └─ mr: { code: "IN", name: "भारत" }
 * ```
 * 
 * Example Data Structure:
 * ```json
 * {
 *   "countryCode": "IN",
 *   "countryName": "India",
 *   "en": { "code": "IN", "name": "India" },
 *   "hi": { "code": "IN", "name": "भारत" },
 *   "fr": { "code": "IN", "name": "Inde" }
 * }
 * ```
 * 
 * GraphQL Type Mapping (TypeDefs):
 * ```graphql
 * type Country {
 *   id: String!              ← Document ID (same as countryCode)
 *   countryCode: String!     ← ISO country code
 *   countryName: String      ← Default English name
 *   localizedName: String    ← Localized name (added by getAllCountriesByLocale)
 *   en: JSON                 ← English variant { code, name }
 *   hi: JSON                 ← Hindi variant { code, name }
 *   fr: JSON                 ← French variant { code, name }
 *   es: JSON                 ← Spanish variant { code, name }
 *   ar: JSON                 ← Arabic variant { code, name }
 * }
 * ```
 * 
 * Localization Support:
 * - Each country document contains language-specific translations
 * - "en" → Country name in English
 * - "hi" → Country name in Hindi
 * - "fr" → Country name in French
 * - Multiple language variants per country
 * 
 * Equivalent to Spring Boot:
 * - @Service CountryMasterService with @Repository
 * - Supports i18n (internationalization) at data layer
 * - Multi-language query support
 * 
 * References:
 * - Firestore Collection/Document Hierarchy: https://firebase.google.com/docs/firestore/manage-data/structure-data
 * - Localization Strategies: https://www.i18next.com/ or Spring i18n
 */

/**
 * Builds reference to the countries collection
 * 
 * Purpose:
 * - Creates a reusable Firestore reference path for countries
 * - Reduces code duplication in getAllCountries() and other methods
 * - Centralizes the path construction logic
 * 
 * Path Built:
 * EUrealtimedb → ffcountrymaster → data
 * 
 * Why DRY:
 * All country service methods need this same path.
 * Creating a helper function reduces repetition and makes path changes easier.
 * 
 * Equivalent to Spring Boot:
 * - Repository query method with derived finder pattern
 * - Query DSL specification builder
 * 
 * References:
 * - DRY Principle: https://en.wikipedia.org/wiki/Don%27t_repeat_yourself
 * - Firestore Path References: https://firebase.google.com/docs/reference/admin/node/admin.firestore.CollectionReference
 * 
 * @function countriesCollection
 * @returns {FirebaseFirestore.CollectionReference} Reference to countries collection
 * 
 * @example
 * const ref = countriesCollection();
 * // Points to: EUrealtimedb/ffcountrymaster/data
 */
function countriesCollection() {
  return db
    .collection("EUrealtimedb")
    .doc("ffcountrymaster")
    .collection("data");
}

/**
 * Retrieves all countries with their complete metadata
 * 
 * Purpose:
 * - Fetches all country master records from Firestore
 * - Returns complete country data with all language variants
 * - Used for comprehensive country lists with full localization data
 * 
 * Business Logic:
 * 1. Build collection reference: EUrealtimedb → ffcountrymaster → data
 * 2. Fetch all documents from this collection
 * 3. Convert QuerySnapshot to array of plain objects with ID
 * 4. Each object contains:
 *    - id: Document ID (Firestore auto-generated or custom)
 *    - countryCode: ISO country code
 *    - countryName: Default English country name
 *    - en: { code, name } - English variant
 *    - hi: { code, name } - Hindi variant
 *    - fr: { code, name } - French variant
 *    - es: { code, name } - Spanish variant
 *    - ar: { code, name } - Arabic variant
 * 5. Return as list
 * 
 * Data Transformation:
 * - Firestore document: { countryCode, countryName, en, hi, fr, ... }
 * - GraphQL Country type expects: { id, countryCode, countryName, en, hi, fr, ... }
 * - collectionToList() automatically adds id from document ID
 * 
 * Use Cases:
 * - Global country dropdown: Display all available countries
 * - Country availability check: Ensure country exists before processing
 * - Mobile app: Pre-load complete country list with all translations
 * - Search/autocomplete: Index all countries for global search
 * - Admin panel: Display all supported countries with all locales
 * 
 * Performance Characteristics:
 * - Returns all documents in collection (unbounded query)
 * - Recommend caching for large datasets (> 50 countries)
 * - Single read operation cost
 * - Ideal for static or infrequently changing data
 * 
 * GraphQL Usage:
 * query {
 *   getAllCountries {
 *     id
 *     countryCode
 *     countryName
 *     en { name }
 *     hi { name }
 *   }
 * }
 * 
 * Equivalent to Spring Boot:
 * ```java
 * @GetMapping("/countries")
 * public List<Country> getAllCountries() {
 *   return countryRepository.findAll();
 * }
 * ```
 * 
 * References:
 * - Firestore Query All Documents: https://firebase.google.com/docs/firestore/query-data/get-data#get_all_documents_in_a_collection
 * - Firestore Data Modeling: https://firebase.google.com/docs/firestore/manage-data/structure-data
 * 
 * @async
 * @function getAllCountries
 * @returns {Promise<Array<Object>>} Array of country objects matching Country GraphQL type
 * 
 * @example
 * // Get all countries with all language variants
 * const countries = await getAllCountries();
 * // Returns: [
 * //   {
 * //     id: "IN",
 * //     countryCode: "IN",
 * //     countryName: "India",
 * //     en: { code: "IN", name: "India" },
 * //     hi: { code: "IN", name: "भारत" },
 * //     fr: { code: "IN", name: "Inde" },
 * //     ...
 * //   },
 * //   {
 * //     id: "US",
 * //     countryCode: "US",
 * //     countryName: "United States",
 * //     en: { code: "US", name: "United States" },
 * //     es: { code: "US", name: "Estados Unidos" },
 * //     ...
 * //   },
 * //   ...
 * // ]
 * 
 * // If collection is empty
 * const noCountries = await getAllCountries();
 * // Returns: [] (empty array)
 */
export async function getAllCountries() {
  const snapshot = await countriesCollection().get();
  return collectionToList(snapshot);
}

/**
 * Retrieves all countries with localization for a specific language
 * 
 * Purpose:
 * - Fetches all country master records localized to a specific language
 * - Returns country data with localizedName extracted from language-specific variant
 * - Used for language-specific country displays and dropdowns
 * 
 * Business Logic:
 * 1. Build collection reference: EUrealtimedb → ffcountrymaster → data
 * 2. Fetch all documents from this collection
 * 3. Convert QuerySnapshot to array of plain objects with ID
 * 4. For each country, add localizedName field:
 *    - Extract language-specific name from country[languageCode]?.name
 *    - If language variant exists: Use country[languageCode].name
 *    - If language variant missing: Fall back to countryName (English)
 *    - If countryName missing: Fall back to id (document ID)
 * 5. Return as localized list
 * 
 * Data Transformation:
 * Input: { countryCode, countryName, en, hi, fr, ... }
 * Output: { id, countryCode, countryName, localizedName: "...", en, hi, fr, ... }
 * 
 * Language Mapping:
 * - If language variant exists (e.g., "hi" for Hindi):
 *   Returns language-specific name from en/hi/fr/etc. object
 * - If language variant doesn't exist:
 *   Falls back to countryName (default English)
 * 
 * Supported Languages (examples):
 * - "en" → English
 * - "hi" → Hindi
 * - "fr" → French
 * - "es" → Spanish
 * - "ar" → Arabic
 * 
 * Use Cases:
 * - Language-specific dropdown: "Select a Country" in English, Hindi, French, etc.
 * - Mobile app: Load country list in user's preferred language
 * - Country availability check: Ensure country name is available in requested language
 * - Localized search: Index countries by language-specific names
 * - Multi-language UI: Display countries in user's locale
 * 
 * Performance Characteristics:
 * - Returns all documents with client-side filtering
 * - Recommend pagination for UI with language variants (>100 countries)
 * - Single read operation cost (same as getAllCountries)
 * - Processing done in application memory
 * 
 * GraphQL Usage:
 * query {
 *   getAllCountriesByLocale(languageCode: "en") {
 *     countryCode
 *     countryName
 *     localizedName
 *   }
 * }
 * 
 * Equivalent to Spring Boot:
 * ```java
 * @GetMapping("/countries/locale/{languageCode}")
 * public List<CountryLocale> getCountriesByLocale(
 *   @PathVariable String languageCode
 * ) {
 *   return countryRepository.findAll()
 *     .stream()
 *     .map(country -> country.getLocalized(languageCode))
 *     .collect(Collectors.toList());
 * }
 * ```
 * 
 * References:
 * - Firestore Query Data: https://firebase.google.com/docs/firestore/query-data/get-data
 * - i18n Localization: https://www.i18next.com/
 * 
 * @async
 * @function getAllCountriesByLocale
 * @param {string} languageCode - ISO language code (e.g., "en", "hi", "fr", "es", "ar")
 * @returns {Promise<Array<Object>>} Array of localized country objects matching Country GraphQL type
 * 
 * @example
 * // Get all countries in English locale
 * const countriesEn = await getAllCountriesByLocale("en");
 * // Returns: [
 * //   {
 * //     id: "IN",
 * //     countryCode: "IN",
 * //     countryName: "India",
 * //     localizedName: "India"  ← From en variant
 * //     en: { code: "IN", name: "India" },
 * //     ...
 * //   },
 * //   {
 * //     id: "US",
 * //     countryCode: "US",
 * //     countryName: "United States",
 * //     localizedName: "United States"  ← From en variant
 * //     en: { code: "US", name: "United States" },
 * //     ...
 * //   },
 * //   ...
 * // ]
 * 
 * // Get all countries in Hindi locale
 * const countriesHi = await getAllCountriesByLocale("hi");
 * // Returns: [
 * //   {
 * //     id: "IN",
 * //     countryCode: "IN",
 * //     countryName: "India",
 * //     localizedName: "भारत"  ← From hi variant
 * //     hi: { code: "IN", name: "भारत" },
 * //     ...
 * //   },
 * //   {
 * //     id: "US",
 * //     countryCode: "US",
 * //     countryName: "United States",
 * //     localizedName: "United States"  ← Falls back to countryName (no US/hi variant)
 * //     es: { code: "US", name: "Estados Unidos" },
 * //     ...
 * //   },
 * //   ...
 * // ]
 * 
 * // If language code is not supported, falls back to default countryName
 * const countriesUnknown = await getAllCountriesByLocale("zz");
 * // Returns: [
 * //   {
 * //     id: "IN",
 * //     countryCode: "IN",
 * //     countryName: "India",
 * //     localizedName: "India"  ← Falls back to countryName
 * //     ...
 * //   },
 * //   ...
 * // ]
 */
export async function getAllCountriesByLocale(languageCode) {
  const snapshot = await countriesCollection().get();
  const countries = collectionToList(snapshot);

  return countries.map((country) => ({
    ...country,
    localizedName:
      country[languageCode]?.name || country.countryName || country.id,
  }));
}

/**
 * Retrieves all language locales/variants available for a specific country
 * 
 * Purpose:
 * - Fetches a single country's document and returns all its language variants
 * - Shows which languages a country's name is available in
 * - Used for multi-language support and locale availability checks
 * 
 * Business Logic:
 * 1. Build collection reference: EUrealtimedb → ffcountrymaster → data
 * 2. Query for specific country document using countryCode
 * 3. Convert DocumentSnapshot to plain object with ID
 * 4. Return complete country object with all language variants (en, hi, fr, es, ar)
 * 5. Return object or null if country not found
 * 
 * Data Transformation:
 * Input: Firestore document with countryCode, countryName, en, hi, fr, ...
 * Output: GraphQL Country object with id (auto-added), countryCode, countryName, language variants
 * 
 * Use Cases:
 * - Language selector: Show available languages for a country
 * - Multi-language support: Check which translations exist for a country
 * - Country details page: Display country name in all available languages
 * - Locale availability: Determine supported languages per country
 * - Fallback strategy: Show which languages have translations vs. fallback cases
 * 
 * Performance:
 * - Single document read: Very fast (< 10ms typically)
 * - Indexed lookup by countryCode
 * - Recommended for frequently accessed data
 * - Minimal data transfer (one country document)
 * 
 * Data Returned:
 * - id: Document ID (Firestore auto-generated or custom)
 * - countryCode: ISO country code (e.g., "IN", "US", "FR")
 * - countryName: Default English country name
 * - en: { code, name } - English variant
 * - hi: { code, name } - Hindi variant
 * - fr: { code, name } - French variant
 * - es: { code, name } - Spanish variant
 * - ar: { code, name } - Arabic variant
 * 
 * GraphQL Usage:
 * query {
 *   getCountrieLocalesByCountryCode(countryCode: "IN") {
 *     countryCode
 *     countryName
 *     en { name }
 *     hi { name }
 *     fr { name }
 *   }
 * }
 * 
 * Equivalent to Spring Boot:
 * ```java
 * @GetMapping("/countries/{countryCode}/locales")
 * public Country getCountryLocales(
 *   @PathVariable String countryCode
 * ) {
 *   return countryRepository.findByCountryCode(countryCode)
 *     .orElse(null);
 * }
 * ```
 * 
 * References:
 * - Firestore Get Single Document: https://firebase.google.com/docs/firestore/query-data/get-data#get_a_document
 * - DocumentReference: https://firebase.google.com/docs/reference/admin/node/admin.firestore.DocumentReference
 * - ISO 639-1 Language Codes: https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes
 * 
 * @async
 * @function getCountrieLocalesByCountryCode
 * @param {string} countryCode - ISO country code (e.g., "IN", "US", "FR")
 * @returns {Promise<Object|null>} Country object matching Country GraphQL type, or null if not found
 * 
 * @example
 * // Get all locales for India
 * const indiaLocales = await getCountrieLocalesByCountryCode("IN");
 * // Returns: {
 * //   id: "IN",
 * //   countryCode: "IN",
 * //   countryName: "India",
 * //   en: { code: "IN", name: "India" },
 * //   hi: { code: "IN", name: "भारत" },
 * //   mr: { code: "IN", name: "भारत" },
 * //   fr: { code: "IN", name: "Inde" },
 * //   ...
 * // }
 * 
 * // Get all locales for United States
 * const usLocales = await getCountrieLocalesByCountryCode("US");
 * // Returns: {
 * //   id: "US",
 * //   countryCode: "US",
 * //   countryName: "United States",
 * //   en: { code: "US", name: "United States" },
 * //   es: { code: "US", name: "Estados Unidos" },
 * //   fr: { code: "US", name: "États-Unis" },
 * //   ...
 * // }
 * 
 * // Country doesn't exist
 * const missing = await getCountrieLocalesByCountryCode("INVALID");
 * // Returns: null
 */
export async function getCountrieLocalesByCountryCode(countryCode) {
  const snapshot = await countriesCollection().doc(countryCode).get();
  return docToObject(snapshot);
}
```

</details>

1. getAllCountries()
    * Fetches all countries with complete metadata and all language variants
    * Returns array with countryCode, countryName, and nested language objects (en, hi, fr, es, ar)
    * Use case: Global country list with all translations
2. getAllCountriesByLocale(languageCode)
    * Fetches all countries localized to a specific language
    * Maps language-specific names, with fallback to countryName
    * Use case: Language-specific dropdowns ("Select Country" in English, Hindi, French, etc.)
3. getCountrieLocalesByCountryCode(countryCode)
    * Fetches single country with all available language variants
    * Shows which languages have translations for that country
    * Use case: Multi-language country details, language selector per country

✅ GraphQL Resolvers Added

File: `src/graphql/resolvers.js`. All 3 resolvers implemented and connected to service methods. Ready to be queried!

Example Queries:

```graphql
# Get all countries
query {
  getAllCountries {
    countryCode
    countryName
  }
}

# Get countries in English locale
query {
  getAllCountriesByLocale(languageCode: "en") {
    countryCode
    localizedName
  }
}

# Get all locales for India
query {
  getCountrieLocalesByCountryCode(countryCode: "IN") {
    countryCode
    countryName
    en { name }
    hi { name }
  }
}
```

```js
import GraphQLJSON from "graphql-type-json";
import { getAllCountries, getAllCountriesByLocale, getCountrieLocalesByCountryCode } from "../services/countryMasterService.js";

/**
 * GraphQL Resolvers
 * 
 * Purpose:
 * - Maps GraphQL queries to actual database operations
 * - Implements the business logic for each API endpoint
 * - Transforms and returns data in the expected format
 * 
 * How it Works:
 * 1. Client sends GraphQL query: `{ getCities(countryCode: "IN") { cityName } }`
 * 2. Apollo Server matches query to resolver
 * 3. Resolver calls service function: getCities("IN")
 * 4. Service queries Firestore database
 * 5. Resolver returns formatted response
 * 6. Apollo sends back JSON to client
 * 
 * Resolver Structure:
 * - Query: Object containing all query resolvers
 * - Each resolver is an async function:
 *   - Receives (_, args) parameters
 *   - _ = parent object (unused for root Query)
 *   - args = arguments from GraphQL query
 *   - Returns data matching type definition
 * 
 * Error Handling:
 * - If service function throws error, GraphQL returns error response
 * - Firestore connection errors propagated as 500 Internal Server Error
 * - Null values returned for missing documents
 * 
 * Equivalent to Spring Boot:
 * - @RestController methods that handle HTTP requests
 * - Service layer beans being called
 * - @RequestMapping paths matched to resolvers
 * 
 * References:
 * - GraphQL Resolvers: https://www.apollographql.com/docs/apollo-server/data/resolvers/
 * - Resolver Arguments: https://www.apollographql.com/docs/apollo-server/data/resolvers/#resolver-arguments
 * - GraphQL Execution: https://graphql.org/learn/execution/
 */
export const resolvers = {
  /**
   * Custom JSON scalar type
   * Allows GraphQL to handle arbitrary JSON objects
   * Used in AppConfig.fields and other complex types
   * 
   * Reference: https://www.apollographql.com/docs/apollo-server/schema/custom-scalars/#scalar-types
   */
  JSON: GraphQLJSON,

  /**
   * Query resolver object
   * Contains all read-only API operations
   * Each function maps to a query in the schema
   */
  Query: {
  
    /*
    * Resolver for: getAllCountries(): [Country!]!
    * Purpose:
    * - Fetches all countries with all language variants
    * - Returns array of country objects
    * 
    * Parameters: None
    * Response: Array of Country objects
    * Example: [{ countryCode: "IN", countryName: "India", localizedNames: { en: "India", hi: "भारत" } }, ...]
    *
    * Flow:
    * 1. Call service: getAllCountries()
    * 2. Service queries Firestore collection for all countries
    * 3. Return array of country objects with countryCode, countryName, and localized variants.
    */
    getAllCountries: async () => {
      return await getAllCountries();
    },

    /*
    * Resolver for: getAllCountriesByLocale(languageCode: String!): [Country!]!
    * Purpose:
    * - Fetches all countries and localizes names to requested language
    * - Returns array of country objects with localized names
    * 
    * Parameters:
    * - languageCode: ISO language code (e.g., "en", "hi", "fr")
    * Response: Array of Country objects
    * Example: [{ countryCode: "IN", countryName: "India", localizedName: "भारत" }, ...]
    *
    * Flow:
    * 1. Call service: getAllCountriesByLocale(languageCode)
    * 2. Service queries Firestore collection for all countries and localizes names
    * 3. Return array of country objects with countryCode, countryName, and localizedName for the requested language
    */
    getAllCountriesByLocale: async (_, { languageCode }) => {
      return await getAllCountriesByLocale(languageCode);
    },

    /*
    * Resolver for: getCountrieLocalesByCountryCode(countryCode: String!): CountryLocales
    * Purpose:
    * - Fetches all language locales/variants for a specific country
    * - Returns country object with countryCode, countryName, and all language variants (en, hi, fr, etc.)
    * 
    * Parameters:
    * - countryCode: ISO country code (e.g., "IN", "US")
    * Response: CountryLocales object
    * Example: { countryCode: "IN", countryName: "India", localizedNames: { en: "India", hi: "भारत", fr: "Inde" } }
    *
    * Flow:
    * 1. Call service: getCountrieLocalesByCountryCode(countryCode)
    * 2. Service queries Firestore collection for the specific country and retrieves all language variants
    * 3. Return country object with localized names for each available language
    */
    getCountrieLocalesByCountryCode: async (_, { countryCode }) => {
      return await getCountrieLocalesByCountryCode(countryCode);
    }
}
```

Run Command:
```bash
npm run dev

npm start 2>&1 | Select-Object -First 100

npm start > full-output.log 2>&1
```

Data Flow: `Firestore → Service → GraphQL`
Firestore Document:
```
{
  countryCode: "IN",
  countryName: "India",
  en: { code: "IN", name: "India" },
  hi: { code: "IN", name: "भारत" },
  fr: { code: "IN", name: "Inde" }
}
        ↓
collectionToList() adds id from docID
        ↓
Service returns object
        ↓
GraphQL Country type (typeDefs):
{
  id: "IN",
  countryCode: "IN",
  countryName: "India",
  localizedName: "भारत" (if hi locale),
  en: { code: "IN", name: "India" },
  hi: { code: "IN", name: "भारत" },
  fr: { code: "IN", name: "Inde" }
}
```
All methods now include comprehensive JavaDoc with:
 *  Purpose & Business Logic
 * Data transformation flow
 * Use cases & performance notes
 * GraphQL usage examples
 * Spring Boot equivalents
 * References to Firebase & i18n docs

----

Added the 3 countryMaster query methods to typeDefs.js Query type:
 * `getAllCountries: [Country!]!`
 * `getAllCountriesByLocale(languageCode: String!): [Country!]!`
 * `getCountrieLocalesByCountryCode(countryCode: String!): Country`

`typeDefs.js`
```js
export const typeDefs = `#graphql
  scalar JSON

  type CountryLocale {
    code: String
    name: String
  }

  type Country {
    id: String!
    countryCode: String!
    countryName: String
    localizedName: String
    en: CountryLocale
    hi: CountryLocale
    fr: CountryLocale
    es: CountryLocale
    ar: CountryLocale
  }

  type Query {
    getAllCountries: [Country!]!
    getAllCountriesByLocale(languageCode: String!): [Country!]!
    getCountrieLocalesByCountryCode(countryCode: String!): Country
  }
`;
```

`resolvers.js`
```js
import GraphQLJSON from "graphql-type-json";
import { getAllCountries, getAllCountriesByLocale, getCountrieLocalesByCountryCode } from "../services/countryMasterService.js";

export const resolvers = {
  JSON: GraphQLJSON,

  Query: {
    getAllCountries: async () => {
      return await getAllCountries();
    },
    getAllCountriesByLocale: async (_, { languageCode }) => {
      return await getAllCountriesByLocale(languageCode);
    },
    getCountrieLocalesByCountryCode: async (_, { countryCode }) => {
      return await getCountrieLocalesByCountryCode(countryCode);
    }
  },
};
```

`index.js`
```js
import { env } from "./config/env.js";
import "./config/firebase.js";

import express from "express";
import cors from "cors";
import bodyParser from "body-parser";
import { ApolloServer } from "@apollo/server";
import { expressMiddleware } from "@as-integrations/express4";
import { typeDefs } from "./graphql/typeDefs.js";
import { resolvers } from "./graphql/resolvers.js";

async function startServer() {
  const app = express();

  app.get("/health-check", (req, res) => {
    res.status(200).json({ status: "UP" });
  });

  const apolloServer = new ApolloServer({
    typeDefs,
    resolvers,
    introspection: env.graphiqlEnabled,
  });
  await apolloServer.start();

  app.use(
    env.graphqlPath,
    cors({ origin: env.corsAllowedOrigins }),
    bodyParser.json(),
    expressMiddleware(apolloServer)
  );

  app.listen(env.port, () => {
    console.log(`FlyingFlea Firebase middleware service (profile: ${env.profile}) listening on port ${env.port}`);
    console.log(`GraphQL endpoint: http://localhost:${env.port}${env.graphqlPath}`);
  });
}

startServer();
```

`firebase.js`
```js
import admin from "firebase-admin";

import fs from "fs";
import path from "path";
import { fileURLToPath } from "url";

const __filename = fileURLToPath(import.meta.url);
const __dirname = path.dirname(__filename);
export async function getServiceAccount() {
  // Helper that tries to parse a JSON string, including base64-encoded JSON.
  const tryParse = (raw) => {
    if (!raw) return null;
    try {
      return JSON.parse(raw);
    } catch (e) {
      // Try base64 decode then parse
      try {
        const decoded = Buffer.from(raw, "base64").toString("utf8");
        return JSON.parse(decoded);
      } catch (err) {
        return null;
      }
    }
  };

  // 1) Environment variable containing JSON (or base64-encoded JSON)
  const envRaw = process.env.FIREBASE_SERVICE_ACCOUNT;
  const fromEnv = tryParse(envRaw);
  if (fromEnv) return fromEnv;

  // 2) Environment variable pointing to a file path
  const envPath = process.env.FIREBASE_SERVICE_ACCOUNT_PATH;
  if (envPath) {
    const resolved = path.isAbsolute(envPath) ? envPath : path.join(process.cwd(), envPath);
    if (fs.existsSync(resolved)) {
      const raw = await fs.promises.readFile(resolved, "utf8");
      const parsed = tryParse(raw);
      if (parsed) return parsed;
      throw new Error(`FIREBASE_SERVICE_ACCOUNT_PATH file found but JSON parse failed: ${resolved}`);
    }
    throw new Error(`FIREBASE_SERVICE_ACCOUNT_PATH was set but file does not exist: ${resolved}`);
  }

  // 3) Fallback to serviceAccountKey.json next to this helper
  const defaultPath = path.join(__dirname, "serviceAccountKey.json");
  if (fs.existsSync(defaultPath)) {
    const raw = await fs.promises.readFile(defaultPath, "utf8");
    try {
      return JSON.parse(raw);
    } catch (e) {
      throw new Error(`Failed to parse JSON from ${defaultPath}: ${e.message}`);
    }
  }

  throw new Error("Firebase service account not found. Set FIREBASE_SERVICE_ACCOUNT (JSON or base64) or FIREBASE_SERVICE_ACCOUNT_PATH, or add serviceAccountKey.json next to the config folder.");
}

let serviceAccount;
try {
  serviceAccount = await getServiceAccount();
} catch (error) {
  console.error(error.message);
  process.exit(1);
}
admin.initializeApp({
  credential: admin.credential.cert(serviceAccount),
});

export const db = admin.firestore();
```

`firestoreHelper.js`
```js
export function docToObject(snapshot) {
  return snapshot.exists ? { id: snapshot.id, ...snapshot.data() } : null;
}

export function collectionToList(querySnapshot) {
  return querySnapshot.docs.map((doc) => ({ id: doc.id, ...doc.data() }));
}
```

> **`countryMasterService.js` -> called from `resolver.js` -> called from `index.js` -> called form `npm strart` configured in `packae.json`**


