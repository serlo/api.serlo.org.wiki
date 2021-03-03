# Legacy Infrastructure
Formerly, all requests would go through a monolith written in php (serlo.org). The path of a request would look like this:
![mat-reding-DoHT6z3kkQE-unsplash](https://user-images.githubusercontent.com/69151407/109815832-5e760780-7c30-11eb-9a5e-c35cca2eeea5.jpg)
# Current (Planned) Infrastructure
Since then, we have switched to a microservice architecture that looks like this:
[insert infographic here]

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