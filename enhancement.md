# Table of Contents

- [What is progressive enhancement](#what-is-progressive-enhancement)
- [My application with progressive enhancement](#my-application-with-progressive-enhancement)
- [My application without progressive enhancement](#my-application-without-progressive-enhancement)
- [The API's that goes in combination with my progressive enhancement](#the-api-s-that-goes-in-combination-with-my-progressive-enhancement)

# What is progressive enhancement

Progressive enchancement is when you improve a function or product. The idea of progressive enhancement is so that older browser are still able to run your application. In this case you could also say that you would want certain functions to work even without needing javascript, which could ultimately enhance the experience of your product.

## Examples of progressive enhancement

You can use an escalator as straircase, even when it's not working. In the browser to turn off any sort of progressive enhancement, you could try to turn off your javascript and see if the website's base functions still works. 

# My application with progressive enhancement

With javascript I added the following function: 

* The user can make a snapshot of their dish and the application will fill in the name of the dish for them

I wanted to do something a bit creative so I want the user to make a picture of their dish, by using the webAPI `MediaDevices`, so that the third-party-API `Spoonacular` can sort of “guess” what kind of dish it is, and the I want to put the value of the “guess” or “category” into the input prompt, so that the user doesn’t needs to put in the name of the dish. This is a nice experience for the user, because if they don't have to type the dish name on their own or if they made a dish they don't know the name of, it could be handy. 

# My application without progressive enhancement

I want the basic functions of my application to work without progressive enhancement, so I'm actively choosing to do as little as I can with javascript. My main functions are basically adding a dish to the database which is the most important feature for me. I also chose this so I could focus myself on the functionality more, rather than the user experience. 

My application without javascript:

* Without javascript the user can not make a snapshot of their dish and auto-fill in the name of the dish
* Without javascript the user can type the name of the dish themselves
* Without javascript the user cannot delete a dish, because the function for the event is written in javascript (with the fetch API)

## Why does delete not work? 

On my client-side on the `dish-details.ejs` file I'm using the method of `DELETE` to delete my dish. If the response status is 200, also known as `ok`, it will send me to my `/` route (written in my javascript file). This is all written in javascript, because I'm using fetch to react after using the fetch. 

# The API's that goes in combination with my progressive enhancement

For my progressive enhancement I'm also using the following API's: 

1. Spoonacular (third party API) 
2. MediaDevices (Web API)

I use these both in my script file. So if you would turn off the javascript in your browser, these wouldn't work anymore.

## Spoonacular

In Spoonacular I found that you could do something with “image classification by file”, which will return a category with a value. I wanted to make it so the value is put into the input prompt of the name of the dish in my form, which you can submit a dish.

source: source: https://spoonacular.com/food-api/docs#Image-Classification-File.

## MediaDevices

I use mediaDevices to let the application have access to your mediadevice, specifically a videocamera (something that can "stream" a video) of your device. After 3000 ms, it will take a snapshot and it will send the picture to the Spoonacular API to let it do it's own "magic" and figure out what dish it is. 