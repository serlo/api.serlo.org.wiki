# Requirements

* You need to understand the package [io-ts](https://github.com/gcanti/io-ts/blob/master/index.md). We refer to those objects as *decoders*.
* You need to understand our [cache system](https://github.com/serlo/api.serlo.org/wiki/Cache).
* When you want to add new endpoints you need to know how to work with [node-fetch](https://github.com/node-fetch/node-fetch) in order to make HTTP requests. See also [Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API) for an introduction.

# What is a data source?

api.serlo.org uses several services. Access to those services is provided by a model for each service. These models are implemented in [`~/model`](https://github.com/serlo/api.serlo.org/tree/master/src/model). Normally each service provide one to many [REST endpoints](https://en.wikipedia.org/wiki/Representational_state_transfer) and the models provide a function for each of the used service endpoints:

![](https://user-images.githubusercontent.com/1327215/110949885-6fff9380-8343-11eb-892d-f322478ba130.png)

All requests are implemented with the [Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API) implemented by [node-fetch](https://github.com/node-fetch/node-fetch) for implementing the requests.

# An example:

Access to the database layer is implemented by the serlo model defined in [`~/model/serlo`](https://github.com/serlo/api.serlo.org/blob/master/src/model/serlo.ts). It provides the endpoint `dataSources.serlo.getAlias({ ... })` for accessing information about an alias (an alias is a specification of a Serlo resource given by a subdomain / instance like "en" or "de" and the path name or the URL). When this function is called the following request is performed in the background:

```
~$: curl -X POST \
    -H "Content-Type: application/json"  \
    --data '{ \
        "type": "AliasQuery", \
        "payload": { "instance": "de", "path": "/mathe" } \
    }' https://<IP of database-layer>/

{
  "id": 19676,
  "instance": "de",
  "alias": "/mathe"
}
```

# Using a data source

Via the `context` argument (= 3rd argument) each resolver function has access to all data sources via the `dataSources` property:

```ts
resolverFunction(parent, args, { dataSources }) {
  // use dataSources here to make requests to services

  // An example: request an uuid
  const uuid = await dataSources.serlo.getUuid({ id: ... })
}
```

Have a look in the source code of each data source to see which functions they have defined. Currently we have the following data sources:

* [`serlo`](https://github.com/serlo/api.serlo.org/blob/master/src/model/serlo.ts): gives access the database layer and thus to the Serlo database
* [`googleSpreadsheetApi`](https://github.com/serlo/api.serlo.org/blob/master/src/model/google-spreadsheet-api.ts): gives access to the Google Spreadsheet API and thus to certain Google spreadsheets

## Special functions for query endpoints

Each endpoint function has it's own decoder defined which is used to check whether the returned object of the service is valid. Sometimes it is necessary that to narrow down this type. Here you can use the `_querySpec.getWithDecoder()` with which you can specify the decoder which shall be used. When you know that you want to request a user you can write:

```ts
const user = dataSources.serlo.getUuid._querySpec.getWithDecoders(
  { id: ... },
  { customDecoder: ... }
)
```

There is also a variant `_querySpec.getWithDecoders()` where you can specify a backup decoder in case the first decoder does not match:

```ts
const user = dataSources.serlo.getUuid._querySpec.getWithDecoders(
  { id: ... },
  { customDecoder1: ..., customDecoder2: ... }
)
```

With `_querySpec.setCache()` you can update the cache of an uuid. As a paramater you give either a `payload` (for updating one value) or `payloads` for updating multiple values. You also give either a `value` directly or a update function `getValue(currentValue)`:

```ts
dataSources.serlo.getUuid._querySpec.setCache({
  /* One of the following two */
  payload: ...,
  payloads: ...,


  /* One of the following two */
  value: ...,
  getValue(currentValue) { ... },
})
```

# Payload types

The return type of a data source function is called a *payload type*. Let's recall the returned object of the function `dataSources.serlo.getAlias({ ... })`:

```ts
{
  "id": 19676,
  "instance": "de",
  "alias": "/mathe"
}
```

In this example the alias payload is:

```ts
interface AliasPayload {
  id: number
  instance: Instance
  alias: string
}

enum Instance {
  De = "de"
  En = "en"
  ...
}
```

In order to reference a payload type in tests or helper functions you can use the `Payload<..., ...>` helper from `~/internals/model`. This helper takes two arguments: the name of the service model and the name of the model function for the endpoint. To refer to the alias endpoint you can write `Payload<"serlo", "getAlias">`.

**Note:** Normally the payload and the model type are the same and thus there is no need to to use `Payload<...>` in tests or resolver function. The usage of `Model<...>` is recommended. However some payloads / endpoints are only used internally and their results are never exposed in a GraphQL type (the alias payload is an example for this since the alias endpoint is only used to fetch the uuid of an resource defined by an alias). In those circumstances it is okay to use the payload type.

**Sidenote:** Behind the scenes `Payload<...>` is the same as the return type of the endpoint function ([unpromisfied version](https://millsp.github.io/ts-toolbelt/modules/any_await.html) and [without null](https://www.typescriptlang.org/docs/handbook/utility-types.html#nonnullabletype)). In this example we have:

```ts
import { A } from 'ts-toolbelt'

type Payload<"serlo", "getAlias"> = NonNullable<
  A.Await<
    ReturnType<typeof dataSources.serlo.getAlias>
  >
>
```

# How to add new endpoints to data sources

Service endpoints can be divided into two different types:

* *query requests:* Query requests ask for some data. They are "read" operations. Normally they occur a lot and thus their responses are cached by api.serlo.org so that following similar requests can be performed fast.
* *mutation requests:* Mutation requests ask to change / update some data or to create new objects. They are "write" operations. Thus they are not cached. However after a mutation often the cache need to be updated.

To create such endpoints we have two helper functions: [`createQuery()`](https://github.com/serlo/api.serlo.org/blob/master/src/internals/model/query.ts) and [`createMutation()`](https://github.com/serlo/api.serlo.org/blob/master/src/internals/model/mutation.ts). They both receive a dictionary with configuration arguments and create an endpoint from them.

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

