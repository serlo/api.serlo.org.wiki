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

# Repetition: The API in Serlo's software architecture

In order to understand this repository we need to repeat the role of api.serlo.org in the software architecture of Serlo. The job of api.serlo.org is to provide a unified API to Serlo which clients like our frontend (frontend.serlo.org) or bots can use to access or modify our (learning) content. Thereby clients access the API via GraphQL.

api.serlo.org uses different other APIs of services. Such services are for example the database layer (which gives an API to our database) or the Google Spreadsheet API (we store the IDs of donors in a special spreadsheet). So api.serlo.org unifies the APIs of all used services into a single one. Therefore clients of Serlo only need to deal with api.serlo.org:

![Software architecture of Serlo](https://user-images.githubusercontent.com/1327215/110949877-6bd37600-8343-11eb-87dc-cfd86394bf12.png)