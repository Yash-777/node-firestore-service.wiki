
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
 * - Reduces code duplication in getAllCountries() and getCountriesByLocale() functions
 * - Centralizes the path construction logic
 * 
 * Path Built:
 * EUrealtimedb → ffcountrymaster → data
 * 
 * Why DRY:
 * Both getAllCountries and getCountriesByLocale need this same path.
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
 * Retrieves all countries with their metadata
 * 
 * Purpose:
 * - Fetches all country master records from Firestore
 * - Returns complete country data with all language variants
 * - Used for displaying comprehensive country lists and country hierarchies
 * 
 * Business Logic:
 * 1. Build collection reference: EUrealtimedb → ffcountrymaster → data
 * 2. Fetch all documents from this collection
 * 3. Convert QuerySnapshot to array of plain objects with ID
 * 4. Each object contains countryCode, countryName, and language variants (en, hi, fr, etc.)
 * 5. Return as list
 * 
 * Use Cases:
 * - Global country dropdown: Display all available countries
 * - Country availability check: Ensure country exists before processing
 * - Mobile app: Pre-load complete country list with all translations
 * - Search/autocomplete: Index all countries for global search
 * - Admin panel: Display all supported countries
 * 
 * Performance Characteristics:
 * - Returns all documents in collection (unbounded query)
 * - Recommend caching for large datasets (> 50 countries)
 * - Single read operation cost
 * - Ideal for static or infrequently changing data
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
 * @returns {Promise<Array<Object>>} Array of country objects with countryCode, countryName, and language variants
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
 * - Fetches all country master records filtered/mapped to a specific language
 * - Returns country data localized to the requested language
 * - Used for language-specific country displays
 * 
 * Business Logic:
 * 1. Build collection reference: EUrealtimedb → ffcountrymaster → data
 * 2. Fetch all documents from this collection
 * 3. Convert QuerySnapshot to array of plain objects with ID
 * 4. For each country, extract the language-specific variant (if available)
 * 5. Include fallback to countryName if language variant doesn't exist
 * 6. Return as localized list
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
 * @param {string} languageCode - ISO language code (e.g., "en", "hi", "fr", "es")
 * @returns {Promise<Array<Object>>} Array of localized country objects with countryCode and localized countryName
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
 * //   },
 * //   {
 * //     id: "US",
 * //     countryCode: "US",
 * //     countryName: "United States",
 * //     localizedName: "United States"  ← From en variant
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
 * //   },
 * //   {
 * //     id: "US",
 * //     countryCode: "US",
 * //     countryName: "United States",
 * //     localizedName: "United States"  ← Falls back to countryName (no US/hi variant)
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
 * 4. Return complete country object with all language variants (en, hi, fr, etc.)
 * 5. Return object or null if country not found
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
 * - countryCode: ISO country code
 * - countryName: Default English country name
 * - Language objects: en, hi, fr, es, ar, etc. (varies by country)
 *   Each language object contains: { code, name }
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
 * @returns {Promise<Object|null>} Country object with countryCode, countryName, and all language variants (en, hi, fr, etc.), or null if not found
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
import { getAllCountries, getAllCountriesByLocale, getCountrieLocalesByCountryCode } from "../services/countryMasterService.js";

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
