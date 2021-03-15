We use typescript in this project. This gives us the potential to check the correctness of our code with types. This means that the typescript compiler can check whether the code makes sense and throws an error in case we have made an error (this is referred to as ["type saftey"](https://en.wikipedia.org/wiki/Type_safety)). For example it can check whether our resolver functions return correct data, whether we only use data provided by the services or whether we have provided all resolver functions which are necessary.  

# Overview

* `Payload<"serlo", "getAlias">` – the payload of the endpoint `getAlias()` in the data source model `serlo`
* GraphQL types like `User`, `AbstractUuid`, `Article`, etc. are defined in `~/types` with `yarn regenerate-types`.
* `Model<"User">` – the model type for the GraphQL type `User`
* resolver type helpers:
    * `Resolvers` in `~/types` can be used for all `resolvers` objects
    * `Queries<"uuid">` – type to implement the query endpoint `uuid`
    * `Mutations<"thread">` – type to implement all resolver functions in the namespace `thread`
    * `TypeResolvers<Comment>` – type to implement all resolver functions not covered by the model type
    * `InterfaceResolvers<"AbstractUuid">` – type to implement the resolver functions for a GraphQL interface or union type 

# Repetition: The API in Serlo's software architecture

In order to understand the used type system we need to repeat the role of api.serlo.org in the software architecture of Serlo since our type system reflects this role. The job of api.serlo.org is to provide a unified API to Serlo which clients like our frontend (frontend.serlo.org) or bots can use to access or modify our (learning) content. Thereby api.serlo.org uses different other APIs of services we use. Examples for such services is the database layer (which gives an API to our database) or the Google Spreadsheet API (we store the IDs of donors in a special spreadsheet). So api.serlo.org unifies the APIs of all our services into a single one clients of Serlo can use:

![Software architecture of Serlo](https://user-images.githubusercontent.com/1327215/110949877-6bd37600-8343-11eb-87dc-cfd86394bf12.png)

# Payload types

api.serlo.org uses several services. Access to those services is provided by a model for each service. These models are implemented in [`~/model`](https://github.com/serlo/api.serlo.org/tree/master/src/model). Normally each service provide one to many [REST endpoints](https://en.wikipedia.org/wiki/Representational_state_transfer) and the models provide a function for each of the used service endpoints:

![](https://user-images.githubusercontent.com/1327215/110949885-6fff9380-8343-11eb-892d-f322478ba130.png)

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

api.serlo.org provides a GraphQL interface to Serlo's content. Each query or mutation returns an object whose type is defined in our GraphQL schema (you can find our schema in the `types.graphql` files):

![The GraphQL endpoint of api.serlo.org](https://user-images.githubusercontent.com/1327215/110949902-768e0b00-8343-11eb-88f6-d4f623102fef.png)

For example the `uuid` endpoint might return a user which is described by: 

```graphql
type User {
  username: String!
  alias: String
  activeAuthor: Boolean
}
```

This type definition can be translated 1:1 into a TypeScript type:

```ts
interface User {
  username: string
  alias: string | null
  activeAuthor: boolean
}
```

Whenever we return a user we thus return a JSON object whose schema fulfill the above type (more correctly `Partial<User>` since only the requested properties are returned). We call all such types which are derived from the GraphQL schema *GraphQL types*

All of our GraphQL types live in `~/types.ts`. They are generated by the [GraphQL code generator](https://graphql-code-generator.com/) and you can regenerate them by `yarn regenerate-types`. You will only sometimes have the need to use them since Apollo takes the job to generate the response and we have to deal more with the model types for each GraphQL type (see next section).

# Model types

Let's take the following GraphQL schema:

```graphql
type ArticleRevision {
  title: String!
  content: String!
  threads: ThreadConnection!
  author: User
}

type User { ... }
type ThreadConnection!
```

A possible response would be therefore

```ts
{
  "title": "Theorem of Pythagoras",
  "content": "Hello World, Lorum Ipsum...",
  "author": {
    "username": "FooBar",
    ...
  },
  "threads": { ... }
}
```

However this is not a good way to represent internally a `ArticleRevision` for the following reasons:

* **Caching / Overhead:** Since the user and threads object is nested into the revision object it is hard to update a cached version of a revision since each update of an user / a thread needs to reflect to an update of the revision as well. Also the user is stored many times in the cache.
* **Performance:** To create such an object we will need either two SQL queries against the `revision` and the `user` table or we need a join those tables. This extra effort is also necessary when only the title or content of the revision is requested.

A better way is to design an object which holds all the necessary information about an article revision so that we can dynamically create all the necessary properties. Here we also avoid the nesting of objects. Such a model might be:

```ts
interface ArticleRevisionModel {
  id: number // With this we query the comments attached to the revision
  authorId: number // With this we can request the user object
  title: string
  content: string
}
```

We call such objects which describe a GraphQL type **model types**. You can access them by the type helper `Model<...>` which takes the name of the type as its argument. In the above example the model of an article revision is therefore `Model<"ArticleRevision">`:

```ts
type Model<"ArticleRevision"> = {
  id: number
  authorId: number
  title: string
  ...
}
```

`Model<...>` can also resolve the model types of [GraphQL unions and interfaces](https://graphql.org/learn/schema/#interfaces). Internally it is resolved to the [TypeScript union](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#union-types) of all model types whose GraphQL type implement the interface or are in the GraphQL union. For example we have:

```ts
type Model<"AbstractUuid"> = Model<"Article"> | Model<"ArticleRevision"> | Model<"User"> ...
```

**Sidenote:** The parent type of a resolver function will always be the model type of the corresponding GraphQL type. Also the return type of a resolver function needs to be always a model type. Take for example the `author()` resolver function for `ArticleRevision`. The parent will be `Model<"ArticleRevision">` and it should return an object of type `Model<"User">`:

```ts
export resolvers: Resolvers = {
  ArticleRevision: {
    async author(parent /* is of type Model<"ArticleRevision"> */) {
      ...
      return result // must be of type Model<"User">
    }
  }
}
```

**Sidenote:** The most important service we have is the database layer and since we have control over it we tend to design it in a way that the payload of an endpoint equals the model type of the requested object. This is the reason why you will use `Model<...>` more often than `Payload<...>`. When you want to add a new functionality start with designing the model type and from it you can design the endpoint of the database layer.

## Registering new model types

In order to register new model types you need to include them to the `Models` interface in `~/model/types.ts`.

# Resolver types

[Resolver functions](https://www.apollographql.com/docs/apollo-server/data/resolvers/) are used to dynamically compute properties which are missing in the model type of a GraphQL type. Resolvers are defined in [`~/schema`](https://github.com/serlo/api.serlo.org/tree/master/src/schema). We have type helpers which will help you to check whether your resolver functions are right.

## The `Resolvers` type helper

`~/types` exposes a type `Resolvers` which includes all resolver objects and functions of all GraphQL objects and properties. So you can always write

```ts
import { Resolvers } from '~/types'

export const resolvers: Resolvers = {
  ...
}
```

With this type you get a basic type checking (Do your resolver functions and objects have the right name? Do you return the right model type?). However this type does not check whether you have defined all resolver functions which are necessary. In order to also achieve more type safety you can use on of the following type helpers.

**Sidenote:** You can always use `Resolvers` regardless of the resolvers you want to implement. Use it when our type system confuses you! (For example when you just started in this project or when you are new to TypeScript). We can always narrow the type down to a better type in the future.

## The `Queries<P>` type helper

When you want to implement some of the query endpoints you can use the `Queries<...>`. As an argument you give all properties you want to implement as a union of string types. An example:

```ts
import { Queries } from '~/internals/graphql'

export resolvers: Queries<"activeAuthors" | "activeDonors" | "activeReviewers"> = {
  Query: {
    async activeAuthors(_parent, args, { dataSources }) { ... },
    async activeDonors(_parent, args, { dataSources }) { ... },
    async activeReviewers(_parent, args, { dataSources }) { ... },
  }
}
```

## The `Mutations<M>` type helper

We use namespaces for mutations (following [this best practise](https://graphql-rules.com/rules/mutation-namespaces/)). So in GraphQL we define something like

```ts
type Mutation {
  thread: ThreadMutation!
}

type ThreadMutation {
  createComment(...): ThreadCreateCommentResponse
  createThread(...): ThreadCreateThreadresponse
}
```

In order to implement all resolver functions for such a mutation namespace you can use `Mutations<"...">`. Give the name of the namespace you want to implement (or the union of multiple namespaces) as an argument to the type helper. To implement the resolvers for the above schema you can write:

```ts
import { Mutations, createMutationNamespace } from '~/internals/graphql'

export resolvers: Mutations<"thread"> = {
  Mutations: {
    thread: createMutationNamespace()
  },
  ThreadMutation: {
    async createComment(_parent, args, { dataSources }): { ... },
    async createThread(_parent, args, { dataSources }): { ... },
  }
}
```

Now typescript will check whether you have implement all resolver functions in the mutation namespace.

## The `TypeResolvers<T>` type helper

When you want to implement all resolver functions for a certain GraphQL type you can use the `TypeResolvers<T>` type helper. It will check whether you provided a resolver function for all properties of the GraphQl type which are not covered by the model type. As an argument you need to provide the GraphQL type in `~/types':

```ts
import { TypeResolvers } from '~/internals/graphql'
import { ArticleRevision } from '~/types'

export resolvers: TypeResolvers<ArticleRevision> = {
  ArticleRevision: {
    async author(parent) { ... },
    async threads(parent) { ... },
  }
}
```

**Sidenote:** This is the only type helper where you need to provide the GraphQL type and not its name to the type helper. This has internal reasons for the implementation of this type helper since we miss a feature to get the GraphQL type when it's name is given.

## The `InterfaceResolvers<I>` type helper

In order to implement the `__resolveType()` resolver function of a GraphQL union or interface you can use the `InterfaceResolvers<"...">` type helper. You need to provide the name of the interface as an argument:

```ts
import { InterfaceResolvers } from '~/internals/graphql'

export const resolvers: InterfaceResolvers<"AbstractUuid"> = {
  AbstractUuid: {
    __resolveType(...) { ... }
  }
}
```

## Combine multiple resolvers

Normally you do want to combine multiple of the above resolver types. This is possible with the [`&` type operator](https://www.typescriptlang.org/docs/handbook/2/objects.html#intersection-types). For `~/schema/thread/resolvers.ts` we can define

```ts
export const resolvers: InterfaceResolvers<'ThreadAware'> &
  Mutations<'thread'> &
  TypeResolvers<Thread> &
  TypeResolvers<Comment> = {
    ...
}
```

In this example we want to implement the resolver functions for the interface `ThreadAware` (= `InterfaceResolvers<'ThreadAware'>`), the resolver functions for the GraphQL types `Thread` and `Comment` (= `TypeResolvers<Thread> & TypeResolvers<Comment>`) and all mutation resolver functions in the namespace `thread` (= `Mutations<'thread'>`).