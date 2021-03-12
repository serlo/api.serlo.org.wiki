We use typescript in this project. This gives us the potential to check the correctness of our code with types. This means that the typescript compiler can check whether the code makes sense and throws an error in case we have made an error (this is referred to as ["type saftey"](https://en.wikipedia.org/wiki/Type_safety)). For example it can check whether our resolver functions return correct data, whether we only use data provided by the services or whether we have provided all resolver functions which are necessary.  

# Overview

# Repetition: The API in Serlo's software architecture

In order to understand the used type system we need to repeat the role of api.serlo.org in the software architecture of Serlo since our type system reflects this role. The job of api.serlo.org is to provide a unified API to Serlo which clients like our frontend (frontend.serlo.org) or bots can use to access or modify our (learning) content. Thereby api.serlo.org uses different other APIs of services we use. Examples for such services is the database layer (which gives an API to our database) or the Google Spreadsheet API (we store the IDs of donors in a special spreadsheet). So api.serlo.org unifies the APIs of all our services into a single one clients of Serlo can use:

![Software architecture of Serlo](https://user-images.githubusercontent.com/1327215/110949877-6bd37600-8343-11eb-87dc-cfd86394bf12.png)

# Payload types

api.serlo.org uses several services. Access to those services is provided by a model which are implemented in [`~/model`](https://github.com/serlo/api.serlo.org/tree/master/src/model). Normally those services provide one to many [REST endpoints](https://en.wikipedia.org/wiki/Representational_state_transfer) and the models provide a function for each of the used service endpoints.

An example: Access to the database layer is implemented by the serlo model defined in [`~/model/serlo`](https://github.com/serlo/api.serlo.org/blob/master/src/model/serlo.ts). It provides an endpoint for accessing information about an alias (an alias is a specification of a Serlo resource given by a subdomain / instance like "en" or "de" and the path name or the URL). This alias API is for example (the curl request will not work since the database layer is only accessible from inside the Serlo network):

```
~$: curl -X POST \
    -H "Content-Type: application/json"  \
    --data '{ \
        "type": "AliasQuery", \
        "payload": { "instance": "de", "path": "/mathe" } \
    }' https://database-layer.serlo.org/

{
  "id": 19676,
  "instance": "de",
  "alias": "/mathe"
}
```

The returned type of such an service endpoint is called a *payload type*. In this example the alias payload is:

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

**Note:** Normally the payload and the model type (see later section) are the same and thus there is no need to to use `Payload<...>` in tests or resolver function. The usage of `Model<...>` is recommended. However some payloads / endpoints are only used internally and their results are never exposed in a GraphQL type (the alias payload is an example for this since the alias endpoint is only used to fetch the uuid of an resource defined by an alias). In those circumstances it is okay to use the payload type.

**Sidenote:** Behind the scenes `Payload<...>` is the same as the return type of the endpoint function ([unpromisfied version](https://millsp.github.io/ts-toolbelt/modules/any_await.html) and [without null](https://www.typescriptlang.org/docs/handbook/utility-types.html#nonnullabletype)). In this example we have:

```ts
import { A } from 'ts-toolbelt'

type Payload<"serlo", "getAlias"> = NonNullable<
  A.Await<
    ReturnType<typeof dataSources.serlo.getAlias>
  >
>
```

# GraphQL types

# Model types

# Resolver types