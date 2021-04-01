# General description of Apollo

Find the documentation of this service here: [Official Apollo Server documentation](https://www.apollographql.com/docs/apollo-server/)

We decided to use Apollo Server for the following reasons:

* Apollo Server is the most used GraphQL server for TypeScript. Using TypeScript is a natural choice since we use TypeScript already for a lot of other projects. Thus no extension of the tech stack was necessary.
* Apollo Server is easy to use (especially for newcomers).

# Requirements

Before you start reading this document you should already have a basic understanding about the Apollo Server and GraphQL. The following sites are a perfect introduction which you should read before continuing in this documentation:

* Understanding GraphQL:
    * [Introduction to GraphQL](https://graphql.org/learn/)
    * [Queries and Mutations](https://graphql.org/learn/queries/)
    * [Schemas and Types](https://graphql.org/learn/schema/)
* Understanding Apollo Server:
    * [Defining a Schema](https://www.apollographql.com/docs/apollo-server/schema/schema/)
    * [Unions and Interfaces](https://www.apollographql.com/docs/apollo-server/schema/unions-interfaces/)
    * [Resolvers](https://www.apollographql.com/docs/apollo-server/data/resolvers/)

*Note:* Apollo Server also uses [data sources](https://www.apollographql.com/docs/apollo-server/data/data-sources/). However we have decided to use our own way to define data sources which gives us a better control over the cache handling.