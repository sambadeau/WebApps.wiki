Welcome to the WebApps wiki!

Our WebApp will be a detailed calorie counter and exercise helper for all Boston College undergraduate students. On our WebApp, we will have a detailed database of food and beverages that are consumable at the Boston College dining halls. Users will input their daily intake into our website on their stored username, and a weeklong cookie will be made to store their data throughout the week and furthermore create a detailed exercise schedule using only the available tools at the Boston College Rec Center, as well as using surrounding establishments or areas using the Google Maps API in order to provide a fulfilling and easy way to cut down on the calories.

Several databases will need to be made to store one's username, password, as well as the week's food intake. After that, background work will need to be done in order to provide the user with the appropriate exercise routines and moreover an exercise schedule which can make the transition to college dining simple and easy. 

Below is a case diagram detailing what the users can and cannot do along with administration use of the website.

![case](http://i.imgur.com/m3nLpiU.jpg?1)


As you can see above, our user as select of options and also generated items for them to use. The purpose of the website is to regiment the infamous "Freshman Fifteen" and allow users to have a straightforward amount of exercise to perform each day in order to burn a healthy amount of calories, which our WebApp provides. The admin interface basically allows everything that we can do as developers to do besides actual physical changes to the website.

![case](http://i.imgur.com/1Eog4fg.jpg)

The hardest part of this WebApp is designating the databases. This is a basic diagram of the database use, it's a little more complicated with outside resturants. However they all work in tandem together to provide a solid experience for the user. Web Scraping was used here.

Mockup UI:

Login and Main -

![case](http://i.imgur.com/24yuUQ0.png)

![case](http://i.imgur.com/Y0bRobM.png)

Straightforward early mockup pre-bootstrap and CSS.

Use Cases:

1: Insert a user
Actor: Registrar
Precondition: Registrar must be logged in
Postcondition: Table is updated with user information
Queries:
insert into food (username, email, password, date) values ('tmedina0', 'svasquez0@reverbnation.com', 'Q0MeXm4v', '11:33 PM');

Basic user insert. Can be done by admin. Also done on register webpage.

2: Insert food
Actor: User
Precondition: Signed in
PostCondition: Table is updated
INSERT INTO `hwangmn`.`food` (`Food`, `Calories`, `Type`) VALUES ('Burger','550', 'Dinner');

This is the query to insert into our food database, for BC's Dining menu. 3rd party resturants were made in a seperate database.

3: Register
Actor: User
Precondition: Not signed in
PostCondition Table is updated
insert into fooduser (Email, Food, InputTime) values ('sperez0@ebay.co.uk', 'Whooper', '3:03 PM');

Basic use case to insert a user into our database.

4: Delete Food
Actor: Registrar
PreCondition: Signed in
PostCondition: Table is updated
delete from fooduser (Email, Food, InputTime) values ('sperez0@ebay.co.uk', 'Whooper', '3:03 PM');

Basic use case to delete a user-input from our database.

5: Delete user
Actor: Registrary
PreCondition: Signed in
PostCondition: Table is updated
delete FROM fooduser (Email, Food, InputTime) values ('sperez0@ebay.co.uk', 'Whooper', '3:03 PM');

Basic use case to delete a user, done from admin interface.
