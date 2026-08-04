> **What is GraphQL?**

GraphQL is an open‑source query language for APIs and a server‑side runtime. It provides a **strongly‑typed schema** to define relationships between data, making APIs more flexible and predictable. And it isn’t tied to a specific database or storage engine — it works with your existing code and data, making it easier to evolve APIs over time.

> A GraphQL Query

<table>
  <tr>
    <th>Describe your data <code>typeDefs.js schema</code></th>
    <th>Ask for what you want<br/><code>http://localhost:4000/graphql</code><br/><em>POST Req - Body GraphQL</em></th>
    <th>Get predictable results</th>
  </tr>
  
<tr>
<td><pre lang="graphql">
type Project {
  name: String!
  tagline: String
  contributors(first: Int, after: ID): [User!]!
}
</pre></td>
<td><pre lang="graphql">
{
  project(name: "GraphQL") {
    tagline
  }
}
</pre></td>
<td><pre lang="json">
{
  "project": {
    "tagline": "A query language for APIs"
  }
}
</pre></td>
</tr>

<tr>
<td><pre lang="graphql">
type Country {
  countryCode: String!
  countryName: String
  region: String
  currencyCode: String
  locales: JSON
}
<br/>
type Query {
  getAllCountries: [Country!]!
}
</pre></td>
<td><pre lang="graphql">
{
  getAllCountries {
    countryCode
    countryName
    region
  }
}
</pre></td>
<td><pre lang="json">
{
  "data": {
    "getAllCountries": [
      { "countryCode": "IN", "countryName": "India", "region": "Asia" },
      { "countryCode": "US", "countryName": "United States", "region": "Americas" },
      { "countryCode": "GB", "countryName": "United Kingdom", "region": "Europe" }
    ]
  }
}
</pre></td>
</tr>

<tr>
<td><pre lang="graphql">
type Query {
  getAllCountriesByLocale(
    languageCode: String!
  ): [Country!]!
}
</pre></td>
<td><pre lang="graphql">
{
  getAllCountriesByLocale(languageCode: "fr") {
    countryCode
    countryName
  }
}
</pre><hr/><pre lang="graphql">
# QUERY
query GetAllCountriesByLocale($languageCode: String!) {
  getAllCountriesByLocale(languageCode: $languageCode) {
    # id
    countryName
    countryCode
    # locales
  }
}
<hr/>
# GRAPHQL VARIABLES: Define variables in JSON format to use in the query
{
  "languageCode": "fr"
}
</pre></td>
<td><pre lang="json">
{
  "data": {
    "getAllCountriesByLocale": [
      { "countryCode": "DE", "countryName": "Germany" },
      { "countryCode": "IT", "countryName": "Italy" },
      { "countryCode": "ES", "countryName": "Spain" },
      { "countryCode": "FR", "countryName": "France" }
    ]
  }
}
</pre></td>
</tr>

<tr>
<td><pre lang="graphql">
type Query {
  getCountryLocalesByCountryCode(
    countryCode: String!
  ): Country
}
</pre></td>
<td><pre lang="graphql">
{
  getCountryLocalesByCountryCode(countryCode: "DE") {
    countryName
    locales
  }
}
</pre></td>
<td><pre lang="json">
{
  "data": {
    "getCountryLocalesByCountryCode": {
      "countryName": "Germany",
      "locales": {
        "en": { "languageCode": "en", "name": "Germany" },
        "de": { "languageCode": "de", "name": "Deutschland" },
        "fr": { "languageCode": "fr", "name": "Allemagne" }
      }
    }
  }
}
</pre></td>
</tr>

<tr>
<td><pre lang="graphql">
input CountryUpdateInput {
  region: String
  isActive: Boolean
}
<br/>
type Mutation {
  updateCountry(
    countryCode: String!
    updates: CountryUpdateInput!
  ): Country
}
</pre></td>
<td><pre lang="graphql">
mutation {
  updateCountry(
    countryCode: "IN"
    updates: { region: "South Asia" }
  ) {
    countryCode
    region
  }
}
</pre></td>
<td><pre lang="json">
{
  "data": {
    "updateCountry": {
      "countryCode": "IN",
      "region": "South Asia"
    }
  }
}
</pre></td>
</tr>

</table>
