# Overview
## The basic idea

Making a request to the database layer is quiet slow and serlo.org has so many users that our infrastructure would crash if we would perform a database request for each visit of our site. Thus we store responses of the database layer in a cache which we can reuse for following requests. Behind the scenes we use [Redis](https://redis.io/) for this job which is a [key-value database](https://en.wikipedia.org/wiki/Key-value_database). This means that Redis can store values which can be adresed / modified / retrieved given a unique key.

Let's see how we use the cache in an example: When you perform a request to `dataSources.serlo.getUuid({ id: 1 })` we first look in the cache whether we already have saved an older response for this request. In order to do so we have a function which assigns to each service request a unique key. In this case it is the key `de.serlo.org/api/uuid/1`. Note that given the key `de.serlo.org/api/uuid/1` we know that the request must have been `dataSources.serlo.getUuid({ id: 1 })` and vice versa. Thus the relationship `service request <-> cache key` is a 1:1 relationship.

Now we look into our cache whether we have stored an older response for `dataSources.serlo.getUuid({ id: 1 })` under the key `de.serlo.org/api/uuid/1`. If this is the case we return it. If not we perform a request to the database layer, store the returned value for later in the cache and return it:

