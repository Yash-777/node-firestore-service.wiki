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
   `env.graphiqlEnabled: true,`
   ```java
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
   `env.graphiqlEnabled: true,`
    ```js
    {
        "errors": [
            {
                "message": "GraphQL introspection is not allowed by Apollo Server, but the query contained __schema or __type. To enable introspection, pass introspection: true to ApolloServer in production",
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

 * **Option 2 (Express Middleware)** is great if you want to bypass Apollo entirely and return a standard HTTP 403 Forbidden response.

----

#### [Firebase SQL Connect](https://firebase.google.com/docs/sql-connect)