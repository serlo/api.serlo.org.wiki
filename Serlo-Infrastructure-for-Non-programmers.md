--- Work in progress ----

This article is intended for everyone that does not have a background in programming. If you are a programmer and want a more detailed and technical description of the Serlo Infrastructure, see [this article](https://github.com/serlo/api.serlo.org/wiki/Serlo-Infrastructure).

# Overview
Simplified, the Serlo Infrastructure looks like this:

<img width="724" alt="Bildschirmfoto 2021-03-22 um 17 19 36" src="https://user-images.githubusercontent.com/69151407/112028824-e321ba80-8b38-11eb-89e5-a4a2331881a9.png">

## An Example
To illustrate, how this process works, let's look at an example. Let's say you found an article on serlo.org that you really like and you would like to leave some kudos for the author in the comments. The visuals that you can see on the page right now, like the colours and the arrangement of the rectangles or the buttons and alerts for notifications are managed by the frontend. You decide now to leave a comment saying "Good job!" below the article. The button that you use to leave the comment is from the frontend. If you click that button, the frontend then sends only the text and your user number (as well as some other not so exciting things) to the API. The API is a kind of middle man that knows how to handle requests for data that are either incoming or outgoing. It now knows from the frontend that there is a comment incoming. Since we programmed it with instructions on how to deal with incoming comments, the API knows exactly what to do. It sends the text "Good job!", the user number and the other attached information to our database, where it is filed under a number. The next user that clicks on this article is now able to view it now triggers the same process in reverse. The call of the website sends requests for data to the API. Among these is our request to view your "Good job!" comment that you left previously. The API now gets a request to retrieve this comment from the data storage and sends it back to the frontend, where it is displayed. The same process is also deployed for displaying articles, notifications or other types of information that are displayed on serlo.org. 

## The frontend


## The API
Our middle man, the API is very flexible and can be given instructions to look for or store data in different kinds of data storage. Right now, we are using an SQL database, but if for some reason we need to switch to a different service, we could easily do this without changing anything in the frontend. We just need to give the API different instructions, where to look for the information. The website would look just the same, even though in the background the infrastructure will have changed quite substantially. It can also deal with more than one datasource.  For example we also use it to interact with Google Spreadsheets. If we need to add more, we can easily do this in the future. This type of infrastructure is called microservice architecture, since many small parts are responsible for specific tasks instead of one large structure that handles everything.

## Data Storage
