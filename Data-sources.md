# Requirements

* You need to understand the package [io-ts](https://github.com/gcanti/io-ts/blob/master/index.md). We refer to those objects as *decoders*.
* You need to understand our [cache system](https://github.com/serlo/api.serlo.org/wiki/Cache).
* When you want to add new endpoints you need to know how to work with [node-fetch](https://github.com/node-fetch/node-fetch).

# What is a data source?

A data source abstracts away requests to services:

![](https://user-images.githubusercontent.com/1327215/110949885-6fff9380-8343-11eb-892d-f322478ba130.png)

For each service there is a data source and each data source provide one to many functions each of which perform a request to the service in the backend. For example the `serlo` data source contains functions for all endpoints of the database layer (the database layer provide an API to the serlo database). So the function `serlo.getUuid({ id: ... })` can be used to query for an uuid object.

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

Service endpoints can be divided into two different types:

* *query requests:* Query requests ask for some data. They are "read" operations. Normally they occur a lot and thus their responses are cached by api.serlo.org so that following similar requests can be performed fast.
* *mutation requests:* Mutation requests ask to change / update some data or to create new objects. They are "write" operations. Thus they are not cached but due to them a cache value might need to be updated.

To create such endpoints we have two helper functions: [`createQuery()`](https://github.com/serlo/api.serlo.org/blob/master/src/internals/model/query.ts) and [`createMutation()`](https://github.com/serlo/api.serlo.org/blob/master/src/internals/model/mutation.ts). They both receive a dictionary with configuration arguments and create an endpoint from them.

All services we use are implement [REST interfaces](https://en.wikipedia.org/wiki/Representational_state_transfer). Here we use [node-fetch](https://github.com/node-fetch/node-fetch) for implementing the requests.

## `createQuery()`

To create a query endpoint you can call:

```ts
const queryFunction = createQuery({ 
  getCurrentValue(payload, previousValue) {

  },
  getKey(payload) { ... },
  getPayload(key) { ... },
  decoder: ...,
  enableSwr: ...,
  maxAge: ...,
  swrFrequency: ...
})
```

Options:

* `getCurrentValue()` defines the function which performs the query request to the backend. `payload` is a dictionary holding all arguments passed to it by the resolver function.
    * When loading a resource costs a lot you can use the `previousValue` argument. It holds the previously cached value so that you need to update it. Most of the time you can just omit this argument.
* `getKey()` is a function which maps the request to a unique key which is used for our cache. Note that the generated key needs to be unique over all endpoints.
* `getPayload()` maps a key back to the payload. Since also keys of other endpoints are passed to it, it returns an [`Option`](https://gcanti.github.io/fp-ts/modules/Option.ts.html). Return `O.none` when the key does not belong to this endpoint and `O.some(payload)` otherwise.
* `decoder` the io-ts decoder which is used to check whether the return value of `getCurrentValue()` or the value in the cache has the right type.
* `enableSwr` (optional): Set this to `true` when you want to enable SWR updates for this endpoint.
* `maxAge` (optional): The maximum age after which cached values are considered to be stale
* `swrFrequency` (optional): Probability with which a background update of a stale value is triggered.

## `createMutation()`

You can create a mutation with

```ts
const mutationFunction = createMutationFunction({
  mutate(payload) { ... },
  updateCache(payload, newValue) { ... },
  decoder: ...
})
```

Options:

* `mutate()` performs the mutation requests. `payload` is a dictionary holding the arguments passed from the resolver function.
* `updateCache()` (optional) is performed after a successful mutation. You can specify in this function necessary updates to the cache (the `setCache()` function of query endpoints is really useful here).
* `decoder` is a io-ts decoder for checking the response of the mutation for being of a certain type. 

# How to add new data sources

You can just copy & paste the implementation of other data sources. Note that you need to register the new data source at https://github.com/serlo/api.serlo.org/blob/master/src/model/index.ts in the dictionary `modelFactories`.