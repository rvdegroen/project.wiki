# Application Structure

I will explain how my database is set up and how data gets send to the database.

# MongoDB

I made a database in mongoDB called `dishexchange`. Within this database I have `collections`. For my feature I'm only using one `collection` called `dishes`
`Collections` consists out of `documents`. Each dish within my `dishes` collection is a seperate `document`.

# The Homepage

My homepage displays all the `documents` of the collection `dishes`. It shows the `name` of a dish, the `tags` and the `quality`. This data comes out of the `dishes` collection. I displayed the data on this page by using a `find` and `toArray` to find all `documents` (without `toArray`, `.find` will only return a `cursor`) within my `dishes` collection. In my EJS I used a `forLoop` to determine which document to display, because `toArray` made it so that all my dishes are basically saved as an array. Each of them has their own index number and by looping this index number and increasing it, I can show all of my `documents`.

# Adding a Dish Function & Redirecting

I used `bodyParser` to "take" data out of my form and use it in my `server.js` file. I made a form to create a dish. As a user you can fill out the data for your dish, which you will then `submit`. I made it so that the `document` of a dish gets inserted into the MongoDB database, with `.insertOne`. I also wanted to redirect the user to the detail page of the submitted dish, so I needed to get the `_idObject` from MongoDB. For this I needed to require `ObjectId`. I basically used a `res.redirect` to send the user to the route of a dish plus the `InsertedId`.

# Editing a Dish

I'm basically using almost the same code as adding a new dish, but I'm still keeping the query in it, because everytime you click on a different dish, it will need to look for it's unique `_objectId` of a dish. Instead of `insertingOne` I'm using `updateOne` to one specific dish (a document) out of the `dishesCollection` from MongoDB. To update it, I'm using `app.post` to post the information to MongoDB.

# Deleting a Dish

To delete a document, also known as dish, from the `dishesCollection` in MongoDB, I used `app.delete` and then I used `deleteOne` in combination with the query of a specific document or dish. On my client-side on the `dish-details.ejs` file I'm using the method of `DELETE`. If the response status is 200, also known as `ok`, it will send me to my `/` route (written in my javascript file). 

In the back-end you see that when I'm using `deleteOne` and a `res.send("OK")` and that will automatically send a response with a status of `200`, so it will send you to the `/` route (I even put a errorhandling thing in here). 

# Adding an Image with Multer

Multer generates a middleware that I can use that will detect files that were uploaded with, in my case, a `post` request and it copies that file into a folder and saves it there. In my `add-dish.ejs` and `edit-dish.ejs` I have an input for a file with with the name `uploadImage`.  In my `server.js` I have a `app.post` for `/dish/:dishId/edit`. In this route, when I'm uploading an image, It basically puts that into the `/static/images` folder (I wrote the destination of the storage in line 61 - 68 in my `server.js`.

## Error While not Uploading an Image

If you normally don't upload an image, it will throw an error and this will crash my server. To help this issues I wrote: `img: req?.file?.filename`, so it will return an empty file input as `undefined`, instead of making my server crash. 

# Error handling

I tried to put as much as possible of what could go wrong into a `try{}` and `catch{}`. So everything that can go wrong, I put in between `try{}`. If there's an error in the `try{}` block, then it will run the `catch{}`. So what I did for my `catch{}`, was giving it a parameter of an error. So if the status of the webpage becomes 400, then that means the input of the client-side is wrong and it will throw an error for the user to see what needs to be done to help this error. I basically used a `<p>` with a styling of `color:red` in my css to display this on the webpage (the add a dish page and edit page).