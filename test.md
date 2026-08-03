```
  const codes = results.map((doc) => doc.id);
  logger.info('Full Collection as JSON:', JSON.stringify(results, null, 2));
  logger.info(`Fetched ${results.length} countries from ${env.firestore.collectionPath.join("/")}:`);
  logger.info("Country codes:", codes.join(", "));
  logger.info("Displaying summary table (id, countryName, region, currencyCode, dialingCode):");
```