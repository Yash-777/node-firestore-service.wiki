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
<td><i>Standard GraphQL Query (Hardcoded)</i><pre lang="graphql">
{
  getAllCountriesByLocale(languageCode: "fr") {
    countryCode
    countryName
  }
}
</pre><hr/><i>GraphQL Query with Variables</i><pre lang="graphql">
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

----

A standard GraphQL query hardcodes arguments directly into the query string, whereas a query with variables extracts those dynamic values into a separate, structured JSON object.

<table>
  <tr>
    <th>Standard GraphQL Query (Hardcoded)</th>
    <th>GraphQL Query with Variables</th>
  </tr>

<tr>
<td>

In a basic query, arguments (like a country code) are typed directly into the execution block.

<b>[Arguments](https://graphql.org/learn/queries/#arguments)</b>
<pre lang="graphql">
{
  getCountryLocalesByCountryCode(countryCode: "DE") {
    countryCode
    countryName
    locales
  }
}
</pre>
<hr/>

<b>[Operation type and name](https://graphql.org/learn/queries/#operation-type-and-name)</b>: Here’s an example that includes the `query` keyword as the operation type and `GetCountry` as the operation name:
<pre lang="graphql">
# The country code is written directly inside the query string
query GetCountry {
  getCountryLocalesByCountryCode(countryCode: "DE") {
    countryCode
    countryName
    locales
  }
}
</pre>

**Why it can be problematic:** If your UI needs to fetch a different country, your frontend code has to manually reconstruct, slice, or manipulate this string at runtime — e.g. string-interpolating `"DE"` in and out of a template literal.

</td>
<td>

To make the query dynamic, you extract the hardcoded value and turn the query into a reusable operation. This requires a two-part setup:

**Part A: The Query String**

You declare the variable name (prefixed with `$`) and its type (e.g., `String!`) at the top of the operation definition, then reference it inside the field argument.

<pre lang="graphql">
# 1. Declare the variable name and type at the top
query GetCountry($countryCode: String!) {

  # 2. Pass the variable into the field argument
  getCountryLocalesByCountryCode(countryCode: $countryCode) {
    countryCode
    countryName
    locales
  }
}
</pre>

**Part B: The Variables Payload**

Separately — usually in a dedicated panel in your GraphQL sandbox (or as a distinct `variables` key in your HTTP POST body) — you pass a JSON dictionary matching the variable key:

<pre lang="json">
{
  "countryCode": "DE"
}
</pre>

</td>
</tr>

</table>

> Why variables are best practice

According to documentation from organizations like the [Official GraphQL Guide](https://graphql.org/learn/queries/) and [Apollo GraphQL](https://www.apollographql.com/blog/the-anatomy-of-a-graphql-query), using variables provides critical advantages:
 * **Prevents Security Issues**: It prevents injection-style attacks because the GraphQL engine treats the variable strictly as data, not executable code.
 * **Schema Validation**: The GraphQL server automatically handles type-checking at runtime. If your variable doesn't match the strict schema requirements (like sending an integer when an ID is required), it catches the bug instantly.
 * **Performance Caching**: Modern client-side tools and network gateways can easily track, log, and cache identical queries because the structural text of the query string never alters.

----

The GraphQL specification indicates that a request’s result will be returned on a **top-level data key** in the response. If the request raised any errors, there will be information about what went wrong on a **top-level errors key**. From there, you can see that the result has the same shape as the query. This is essential to GraphQL, because you **always get back what you expect**, and the server knows exactly what fields the client is asking for.


#### [Aliases](https://graphql.org/learn/queries/#aliases)

If you have a sharp eye, you may have noticed that, since the result object fields match the name of the fields in the query but don’t include arguments, you can’t directly query for the same field with different arguments. That’s why you need [aliases](https://spec.graphql.org/draft/#sec-Field-Alias)—they let you rename the result of a field to anything you want.

<table>
  <tr>
    <th>Operation</th>
    <th>Response</th>
  </tr>

<tr>
<td>

<pre lang="graphql">
query GetCountry {
  getCountryLocalesByCountryCode(countryCode: "DE") {
    countryCode
    countryName
    locales
  },
  getCountryLocalesByCountryCode(countryCode: "FR") {
    countryCode
    countryName
    locales
  }
}
</pre>

</td>
<td>

<pre lang="json">
{
    "errors": [
        {
            "message": "Fields \"getCountryLocalesByCountryCode\" conflict because they have differing arguments. Use different aliases on the fields to fetch both if this was intentional.",
            "locations": [
                {
                    "line": 2,
                    "column": 3
                },
                {
                    "line": 7,
                    "column": 3
                }
            ],
            "extensions": {
                "code": "GRAPHQL_VALIDATION_FAILED",
                "stacktrace": [
                    "GraphQLError: Fields \"getCountryLocalesByCountryCode\" conflict because they have differing arguments. Use different aliases on the fields to fetch both if this was intentional.",
                    "    at Object.SelectionSet (D:\\node-firestore-service\\node_modules\\graphql\\validation\\rules\\OverlappingFieldsCanBeMergedRule.js:102:11)",
                    "    at Object.enter (D:\\node-firestore-service\\node_modules\\graphql\\language\\visitor.js:342:32)",
                    "    at Object.enter (D:\\node-firestore-service\\node_modules\\graphql\\utilities\\TypeInfo.js:834:27)",
                    "    at visit (D:\\node-firestore-service\\node_modules\\graphql\\language\\visitor.js:219:21)",
                    "    at validate (D:\\node-firestore-service\\node_modules\\graphql\\validation\\validate.js:160:24)",
                    "    at processGraphQLRequest (file:///D:/node-firestore-service/node_modules/@apollo/server/dist/esm/requestPipeline.js:101:36)",
                    "    at process.processTicksAndRejections (node:internal/process/task_queues:105:5)",
                    "    at async internalExecuteOperation (file:///D:/node-firestore-service/node_modules/@apollo/server/dist/esm/ApolloServer.js:635:16)",
                    "    at async runHttpQuery (file:///D:/node-firestore-service/node_modules/@apollo/server/dist/esm/runHttpQuery.js:138:29)",
                    "    at async runPotentiallyBatchedHttpQuery (file:///D:/node-firestore-service/node_modules/@apollo/server/dist/esm/httpBatching.js:34:16)"
                ]
            }
        }
    ]
}

</pre>

</td>
</tr>

<td>

<pre lang="graphql">
query GetCountry {
  DE : getCountryLocalesByCountryCode(countryCode: "DE") {
    countryCode
    countryName
    # locales
  },
  France : getCountryLocalesByCountryCode(countryCode: "FR") {
    # countryCode
    countryName
    # locales
  }
}
</pre>

</td>
<td>

<pre lang="json">
{
    "data": {
        "DE": {
            "countryCode": "DE",
            "countryName": "Germany"
        },
        "France": {
            "countryName": "France"
        }
    }
}
</pre>

</td>
</tr>

</table>

In the above example, the two `getCountryLocalesByCountryCode` fields would have conflicted, but since we can alias them to different names, we can get both results in one request.

----

#### schema definition language (SDL)

The List (`[]`) and Non-Null (`!`) type modifiers allow you to change the default behavior for a field’s output type or argument’s input type

<table>
  <tr>
    <th>Type modifiers</th>
    <th>JOSN Response</th>
  </tr>

<tr>
<td colspan="2">

[Non-Null](https://graphql.org/learn/schema/#non-null):

<pre lang="graphql">
type Character {
  name: String!
}
</pre>
Here, we’re using a String type and marking it as a Non-Null type by adding an exclamation mark (`!`) after the type name. This means that our server always expects to return a non-null value for this field, and if the resolver produces a null value, then that will trigger a GraphQL execution error, letting the client know that something has gone wrong.

</td>
</tr>


<tr>
<td colspan="2">

[List](https://graphql.org/learn/schema/#list): Lists work in a similar way. We can use a type modifier to mark a type as a List type, which indicates that this field will return an array of that type. In SDL, this is denoted by wrapping the type in square brackets, `[` and `]`.
</td>
</tr>

<tr>
<td>List of Non-Null String
<pre lang="graphql">
myField: [String!]
</pre>
</td>
<td>This means that the list itself can be null, but it can’t have any null members.
<pre lang="java">
myField: null // valid
myField: [] // valid
myField: ["a", "b"] // valid
myField: ["a", null, "b"] // error
</pre>
</td>
</tr>

<tr>
<td>Non-Null List of String
<pre lang="graphql">
myField: [String]!
</pre>
</td>
<td>This means that the list itself cannot be null, but it can contain null values:
<pre lang="java">
myField: null // error
myField: [] // valid
myField: ["a", "b"] // valid
myField: ["a", null, "b"] // valid
</pre>
</td>
</tr>


<tr>
<td>Non-Null List of Non-Null String
<pre lang="graphql">
myField: [String!]!
</pre>
</td>
<td>This means that the list cannot be null and it cannot contain null values:
<pre lang="java">
myField: null // error
myField: [] // valid
myField: ["a", "b"] // valid
myField: ["a", null, "b"] // error
</pre>
</td>
</tr>

</table>

#### Documentation

<table>
  <tr>
    <th>Descriptions</th>
    <th>Comments</th>
  </tr>

<tr>
<td><p>GraphQL allows you to add documentation to the types, fields, and arguments in a schema.<br/>Schema descriptions are defined using Markdown syntax and can be multiline or single line.</p>
<pre lang="graphql">
"""
A character from the Star Wars universe
"""
type Character {
  "The name of the character."
  name: String!
}
</pre>
</td>
<td><p>Occasionally, you may need to add comments in a schema that do not describe types, fields, or arguments, and are not meant to be seen by clients. In those cases, you can add a single-line comment to SDL by preceding the text with a <code>#</code> characte</p>
<pre lang="graphql">
# This line is treated like whitespace and ignored by GraphQL
type Character {
  name: String!
}
</pre>
</td>
</tr>

</table>

---

**Aliases vs. fragments** in one line: aliases solve "`how do I ask for the same field twice with different arguments without a naming collision`"; fragments solve "`how do I ask for the same set of fields in multiple places without repeating myself.`" They're commonly used together, exactly as in your example — aliases to separate DE from FR, a fragment to keep both requesting the same shape.

 * https://claude.ai/chat/a43cbb01-3b71-4008-ade2-2f3fede57a4e
 * https://chatgpt.com/g/g-p-6a6b15eb8b088191aa80ad5d1903a27a/c/6a6b17d5-8a6c-83ee-ab89-5fd8923518f3?src=history_search&messageId=c307339b-21ee-4f95-9483-3e986be1600e&historySearchQuery=Fragments

