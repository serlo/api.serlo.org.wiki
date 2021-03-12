We use typescript in this project. This gives us the potential to check the correctness of our code with types. This means that the typescript compiler can check whether the code makes sense and throws an error in case we have made an error (this is referred to as ["type saftey"](https://en.wikipedia.org/wiki/Type_safety)). For example it can check whether our resolver functions return correct data, whether we only use data provided by the services or whether we have provided all resolver functions which are necessary.  

# Overview

# Repetition: The API in Serlo's software architecture

In order to understand the used type system we need to repeat the role of api.serlo.org in the software architecture of Serlo since our type system reflects this role. The job of api.serlo.org is to provide a unified API to Serlo which clients like our frontend (frontend.serlo.org) or bots can use to access or modify our (learning) content. Thereby api.serlo.org uses different other APIs of services we use. Examples for such services is the database layer (which gives an API to our database) or the Google Spreadsheet API (we store the IDs of donors in a special spreadsheet). So api.serlo.org unifies the APIs of all our services into a single one clients of Serlo can use:

![Software architecture of Serlo](https://user-images.githubusercontent.com/1327215/110949877-6bd37600-8343-11eb-87dc-cfd86394bf12.png)

# Payload types

# GraphQL types

# Model types

# Resolver types