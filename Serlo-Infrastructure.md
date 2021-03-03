# Legacy Infrastructure
Formerly, all requests would go through a monolith written in php (serlo.org). The path of a request would look like this:

<img width="554" alt="Bildschirmfoto 2021-03-03 um 15 06 08" src="https://user-images.githubusercontent.com/69151407/109817284-0cce7c80-7c32-11eb-8df3-e6961c34b74f.png">

# Current (Planned) Infrastructure
Since then, we have switched to a microservice architecture that looks like this:

<img width="801" alt="Bildschirmfoto 2021-03-03 um 15 05 51" src="https://user-images.githubusercontent.com/69151407/109817440-3b4c5780-7c32-11eb-94c5-60ed11684488.png">

We made this switch for a plethora of reasons:
* the monolith grew large and unwieldy
* php is not fun to code with
* with microservice infrastructure it is much easier to incorporate a new microservice that is suited to a specific problem without refactoring the entire code base (an example: it was no problem to insert a new database layer in Rust)
* in theory, integrating and working together with other learning software will be easier to do in the future
* serlo.org was not fast enough for our needs any longer

The switch has not been made completely yet, so serlo.org is still sticking around for now. Currently, the Cloudfare worker decides which request is routed via serlo.org and which is going through the api. However, we are working on eliminating serlo.org as soon as possible.

# List of repositories belonging to this project
* [Frontend](https://github.com/serlo/frontend)
* [Api](https://github.com/serlo/api.serlo.org)
* [Cloudflare Worker](https://github.com/serlo/serlo.org-cloudflare-worker)
* [serlo.org](https://github.com/serlo/serlo.org)
* [Database Layer](https://github.com/serlo/serlo.org-database-layer)