Since we represent internally objects by model types you will use them much more often then GraphQL types. As you will see in the next section all parent objects of resolver functions (= first argument) will be a model type or a union of model types (when they represent GraphQL interfaces and unions). Also the return type of all resolver functions must be the model type of the corresponding GraphQL type the property has in the GraphQL schema. When you for example implement the resolver function of the `author` property of a `ArticleRevision`, the first argument argument of this function will be the model type of `ArticleRevision` and you have to return the model type of `User`.

# The `Model<"...">` type

There is the type `Model<"...">` in `~/internals/graphql` which you can use to refer to a model type. As a parameter you give the name of the GraphQL type / union / interface. For example `Model<"Article">` is the model type of the `Article` GraphQL type:

```ts
type Model<"Article"> = {
  id: number
  currentRevisionId: number | null
  ...
}
```

Similarly `Model<"ArticleRevision">` is the model type of `ArticleRevision` and `Model<"User">` is the model type of `User`. The type function `Model<"...">` also works for GraphQL unions / interfaces. In this case it will return the union of all model types whose GraphQL type are in the GraphQL union or implement the GraphQL interface. For example:

```ts
type Model<"AbstractUuid"> = Model<"Article"> | Model<"ArticleRevision"> | Model<"User"> ...
```

See https://graphql.org/learn/schema/#interfaces and https://graphql.org/learn/schema/#union-types for an introduction about GraphQL unions / interfaces and https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#union-types for an introduction about union types in TypeScript.

