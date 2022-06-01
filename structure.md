# Application Structure

I will explain how my database is set up and how data gets send to the database.

# MongoDB

I made a database in mongoDB called `dishexchange`. Within this database I have `collections`. For my feature I'm only using one `collection` called `dishes`
`Collections` consists out of `documents`. Each dish within my `dishes` collection is a seperate `document`.

# The Homepage

My homepage displays all the `documents` of the collection `dishes`. It shows the `name` of a dish, the `tags` and the `quality`. This data comes out of the `dishes` collection. I displayed the data on this page by using a `find` and `toArray` to find all `documents` (without `toArray`, `.find` will only return a `cursor`) within my `dishes` collection. In my EJS I used a `forLoop` to determine which document to display, because `toArray` made it so that all my dishes are basically saved as an array. Each of them has their own index number and by looping this index number and increasing it, I can show all of my `documents`.

# Adding a Dish Function & Redirecting

I used `bodyParser` to "take" data out of my form and use it in my `server.js` file. I made a form to create a dish. As a user you can fill out the data for your dish, which you will then `submit`. I made it so that the `document` of a dish gets inserted into the MongoDB database, with `.insertOne`. I also wanted to redirect the user to the detail page of the submitted dish, so I needed to get the `_idObject` from MongoDB. For this I needed to require `ObjectId`. I basically used a `res.redirect` to send the user to the route of a dish plus the `InsertedId`.
