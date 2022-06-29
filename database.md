# Table of Contents

- [MongoDB](#mongodb)
- [Data Types](#data-types)
- [Structure of my Database](#structure-of-my-database)

# MongoDB

MongoDB is a document-oriented database that uses collections and documents. Collections contain documents and documents contain the data you want to store in the database.

source: https://www.guru99.com/what-is-mongodb.html#:~:text=MongoDB%20is%20a%20document%2Doriented,unit%20of%20data%20in%20MongoDB.

# Data Types

I'm using several input fields, such as name of a dish, quality of a dish, ingredients of a dish and tags that people can checkmark to whatever fits their dish.

1. For the name of the dish, I'm using a string, because it's just plain text. It could be a word, could be several words but it's ultimately one name. 
2. For the quality of the dish, I'm also using a string, just because I have it put like that in my form. It doesn't really matter wether it's a string or a number. It's just for the user to give it some sort of rating. 
3. For the ingredients of a dish, I'm using an array of strings. With every Comma in between words, it will create an item in the ingredients array in my mongoDB databse. 
4. Dish tags is also an array of different checks a user has given to the checkmarks. Every check is a different item in the tags array. 

# Structure of my Database

I have a database called dish-exchange and in there I am only using one collection called `dishes` (in my code it's `dishesCollection`). I'm using this collection to put in the documents of my dishes that are created by the user in my application. The user can also edit and delete a document from the database of a dish. Here below you can see how my database looks like: 

![database structure](https://i.imgur.com/IbrbV98.png)

