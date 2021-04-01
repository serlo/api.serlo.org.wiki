In this article we will look behind the scenes and see what happens when a GraphQL query is resolved by api.serlo.org. To do so you should already have read the [introduction](https://github.com/serlo/api.serlo.org/wiki/An-introduction-to-api.serlo.org).

Here we make a request to our database layer (the database layer provides an API to our database) in order to load the revision from the database. Here the following request is made:

```
curl -X POST \
     -H "Content-Type: application/json"  \
     --data '{ \
         "type": "UuidQuery", \
         "payload": { "id": 456 } \
     }' https://database-layer.serlo.org/
```

The response will be the model object of the article revision:

```js
{
  "__typename": "ArticleRevision",
  "id": 456,
  "title": "Multiplying decimal fractions",
  "content": ""[[{\"col\":24,\"content\":\"## Procedure\"}],[{\"col\":16,\"content\":\"1. Ignore ..."
  ...
}
```