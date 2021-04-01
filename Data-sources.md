# What is a data source?

A data source abstract away requests to used services by api.serlo.org:

![](https://user-images.githubusercontent.com/1327215/110949885-6fff9380-8343-11eb-892d-f322478ba130.png)

For each service there is a data source. Each data source provide one or many function each of which perform a query or mutation to an endpoint of the service in the backend. For example the `serlo` data source contains functions for all endpoints of the database layer (the database layer provide an API to the serlo database). Here the function `serlo.getUuid({ id: ... })` can be used to query for an uuid of our database.

# Using a data source

Via the `context` argument (= 3rd argument) each resolver function has access to all data sources via the `dataSources` property:

```ts
resolverFunction(parent, args, { dataSources }) {
  // use dataSources here to make requests to services
  // for example:
  const uuid = await dataSources.serlo.getUuid({ id: ... })
}
```

Have a look in the source code of each data source to see which functions they have defined. Currently we have the following data sources:

* [`serlo`](https://github.com/serlo/api.serlo.org/blob/master/src/model/serlo.ts): access the database layer an thus the Serlo database
* [`googleSpreadsheetApi`](https://github.com/serlo/api.serlo.org/blob/master/src/model/google-spreadsheet-api.ts): access the Google Spreadsheet API

# How to add new endpoints to data sources

# How to add new data sources