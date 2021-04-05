# The `Model<"...">` type

Since we represent internally objects by model types you will use model types in programming much more often then GraphQL types. As you will see in the next section all parent objects of resolver functions will be a model type or a union of model types (for representing GraphQL interfaces and unions). Also the return type of all resolver functions will be model types.

Thus there is the type `Model<"...">` in `~/internals/graphql` which you can use to refer to a model type. As a parameter you give the name of the GraphQL type / union / interface. For example `Model<"Article">` is the model type of the `Article` GraphQL type:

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

