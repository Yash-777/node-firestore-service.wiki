

| Observation / Description |
| :-- |
| **GraphQL Injection** occurs when user-controlled input is improperly validated <br/>or handled within GraphQL queries, mutations, or resolver logic.<br/>An attacker may manipulate input to alter the intended query or operation <br/>and potentially access unauthorized data or trigger unintended application behavior. |
| **Impact** |
| An attacker may access unauthorized or sensitive information.<br/>Manipulated GraphQL input may allow bypass of intended application logic.<br/>Attackers may modify or retrieve data beyond their authorized permissions.<br/>Improperly constructed queries may cause excessive resource consumption or application errors. |
| **Recommendation** |
| Implement strict server-side validation for all GraphQL queries, arguments, and variables.<br/>Use parameterized queries and secure APIs when GraphQL resolvers interact with backend databases.<br/>Enforce authentication and authorization at the GraphQL resolver and field level.<br/>Apply GraphQL query-depth and query-complexity limits to prevent abusive queries. |

Apollo Server with GraphQL - Postman payload for GraphQL endpoint: http://localhost:4060/graphql
<table>
  <tr>
    <th>IntrospectionQuery <code>__schema</code></th>
    <th>IntrospectionQuery <code>__type</code></th>
  </tr>
<tr>
<td>

<details><summary>
&nbsp;<pre lang="graphql">
query IntrospectionQuery {
  __schema {
    queryType {
      name
    }
    types {
      name
      kind
    }
  }
}
</pre></summary>

```graphql
query IntrospectionQuery {
  __schema {
    queryType {
      name
    }
    mutationType {
      name
    }
    subscriptionType {
      name
    }
    types {
      kind
      name
      description
      fields(includeDeprecated: true) {
        name
        description
        args {
          name
          description
          type {
            kind
            name
            ofType {
              kind
              name
              ofType {
                kind
                name
              }
            }
          }
          defaultValue
        }
        type {
          kind
          name
          ofType {
            kind
            name
            ofType {
              kind
              name
            }
          }
        }
        isDeprecated
        deprecationReason
      }
      inputFields {
        name
        description
        type {
          kind
          name
          ofType {
            kind
            name
          }
        }
        defaultValue
      }
      interfaces {
        kind
        name
      }
      enumValues(includeDeprecated: true) {
        name
        description
        isDeprecated
        deprecationReason
      }
      possibleTypes {
        kind
        name
      }
    }
    directives {
      name
      description
      locations
      args {
        name
        description
        type {
          kind
          name
          ofType {
            kind
            name
          }
        }
        defaultValue
      }
    }
  }
}
```

</details>



</td>
<td>

```graphql
query IntrospectionQuery {
  __type(name: "AccessLevel") {
    name
    kind
    enumValues {
      name
      description
    }
  }
}

```

</td>
</tr>

</table>

----

While introspection is highly useful for development, exposing it alongside arbitrary query execution in a **_production environment is a major security risk because it allows attackers to map your entire database schema and find injection vectors_**.

> Block introspection queries and return a custom exception.

Because you are using Apollo Server v4, the cleanest way to do this natively is by writing a custom GraphQL validation rule or utilizing Express middleware.

**Option 1:** Native Apollo Server Custom Validation Rule (Recommended)

This approach parses the GraphQL AST and blocks any queries containing the introspection fields (`__schema` or `__type`), throwing a custom GraphQLError.

```js
import "./config/firebase.js";

import express from "express";
import cors from "cors";
import bodyParser from "body-parser";
import { ApolloServer } from "@apollo/server";
import { expressMiddleware } from "@as-integrations/express4";
import { typeDefs } from "./graphql/typeDefs.js";
import { resolvers } from "./graphql/resolvers.js";

// Import GraphQLError from graphql:
import { GraphQLError } from "graphql";

// Define a validation rule that checks for introspection fields:
const blockIntrospectionRule = (context) => ({
  Field(node) {
    if (node.name.value === "__schema" || node.name.value === "__type") {
      context.reportError(
        new GraphQLError("CUSTOM_EXCEPTION: Introspection is strictly forbidden.", {
          extensions: { code: "FORBIDDEN_OPERATION" }
        })
      );
    }
  }
});

export const env = {
  profile,
  port: Number(process.env.PORT) || 4060,
  graphqlPath: "/graphql",
  graphiqlEnabled: true, // Disable GraphiQL in production for security reasons
  includeStacktraceInErrorResponses: false, // Disables error stacktrace properties for all responses
  corsAllowedOrigins: "*",
};

async function startServer() {
  const app = express();

  app.get("/health-check", (req, res) => {
    res.status(200).json({ status: "UP" });
  });

  const apolloServer = new ApolloServer({
    typeDefs,
    resolvers,
    introspection: env.graphiqlEnabled, // Keeps native fallback intact
    // Define a validation rule that checks for introspection fields:
    validationRules: [blockIntrospectionRule], // Enforces your custom exception
    // Disables error stacktrace properties for all responses
  includeStacktraceInErrorResponses: false, 
  });
  await apolloServer.start();

  app.use(
    env.graphqlPath,
    cors({ origin: env.corsAllowedOrigins }),
    bodyParser.json(),
    expressMiddleware(apolloServer, {
      context: async ({ req }) => ({ authorization: req.headers.authorization }),
    })
  );

  app.listen(env.port, () => {
    console.log(`Firebase middleware service (profile: ${env.profile}) listening on port ${env.port}`);
    console.log(`GraphQL endpoint: http://localhost:${env.port}${env.graphqlPath}`);
  });
}

startServer();
```

**Option 2:** Express Middleware (Quickest)

Alternatively, you can intercept the HTTP request body in Express before it even reaches Apollo Server. This allows you to return a custom HTTP status code and JSON structure.

Add this middleware before your `expressMiddleware(apolloServer, ...)` setup:

```js
app.use(env.graphqlPath, bodyParser.json(), (req, res, next) => {
  const query = req.body?.query || "";
  
  // Check if the incoming payload requests introspection fields
  if (query.includes("__schema") || query.includes("__type")) {
    return res.status(403).json({
      errors: [
        {
          message: "Custom Exception: Introspection queries are blocked on this endpoint.",
          extensions: { code: "INTROSPECTION_BLOCKED" }
        }
      ]
    });
  }
  next();
});
```

Which should you choose?

 * **Option 1 (Validation Rule)** is safer because it handles formatted queries, variables, and fragments properly without relying on fragile string matching.
   ApolloServer with GraphQL - Postman payload for GraphQL endpoint: http://localhost:4060/graphql
<table>
  <tr>
    <th>Introspection is strictly forbidden <code>introspection: true</code> with custom validation</th>
    <th>Introspection is Disable <code>introspection: false</code> from apolloServer.</th>
  </tr>
<tr>
<td>

Enable GraphiQL by adding validationRules.
```js
// Define a validation rule that checks for introspection fields:
const blockIntrospectionRule = (context) => ({
  Field(node) {
    if (node.name.value === "__schema" || node.name.value === "__type") {
      context.reportError(
        new GraphQLError("CUSTOM_EXCEPTION: Introspection is strictly forbidden.", {
          extensions: { code: "FORBIDDEN_OPERATION" }
        })
      );
    }
  }
});

const apolloServer = new ApolloServer({
  typeDefs,
  resolvers,
  introspection: true,
  // Define a validation rule that checks for introspection fields:
  validationRules: [blockIntrospectionRule], // Enforces your custom exception
  // Disables error stacktrace properties for all responses
  includeStacktraceInErrorResponses: false, 
});
await apolloServer.start();
```

```json
{
   "errors": [
     {
       "message": "CUSTOM_EXCEPTION: Introspection is strictly forbidden.",
       "extensions": {
         "code": "GRAPHQL_VALIDATION_FAILED"
       }
     }
   ]
}
```


</td>
<td>

Disable GraphiQL in production for security reasons
```js
const apolloServer = new ApolloServer({
  typeDefs,
  resolvers,
  introspection: false,
  includeStacktraceInErrorResponses: false, 
});
await apolloServer.start();
```

```json
{
  "errors": [
    {
      "message": "GraphQL introspection is not allowed by Apollo Server, but the query contained __schema or __type."+
                  "To enable introspection, pass introspection: true to ApolloServer in production",
      "locations": [
        {
          "line": 2,
          "column": 3
        }
      ],
      "extensions": {
        "validationErrorCode": "INTROSPECTION_DISABLED",
        "code": "GRAPHQL_VALIDATION_FAILED"
      }
    }
  ]
}
```

</td>
</tr>

</table>

 * **Option 2 (Express Middleware)** is great if you want to bypass Apollo entirely and return a standard HTTP 403 Forbidden response.

----

#### [Firebase SQL Connect](https://firebase.google.com/docs/sql-connect)