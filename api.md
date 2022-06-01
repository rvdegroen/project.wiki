# Table of Contents

- [What is an API?](#what-is-an-api-)
- [Sources to find which API's I would want to choose](#sources-to-find-which-api-s-i-would-want-to-choose)
- [Which API will I be using?](#which-api-will-i-be-using-)

# What is an API?

API stand voor **Application Programming Interfaces**.

In a Udemy course, and API gets described as "a set of commands, functions, protocols and objects that programmers can use to create software or interact with and external system". It's basically a piece of code that someone else wrote which you can use, so that you save time as a developer.

bron: https://rapidapi.com/blog/how-to-find-apis/#but-what-is-the-difference-between-an-api-marketplace-and-api-directory

## Different API's

There are rougly two types of API's:

1. Web API's
2. Third party API's

## Web API's

Web API's are specifically API's used for the web and are usually used with Javascript. There are a bunch of web API's you can find at https://developer.mozilla.org/en-US/docs/Web/API . If you're familiar with HTML, CCS and Javascript, you've probably noticed something about this list. The API for the `console.log` function, the `DOM` or `HTML` functions, are all things we're probably familiar with using. These things are all an example of a web API.

bron: https://developer.mozilla.org/en-US/docs/Web/API

## Third Party API's

There are also third party API's. These API's can cost money, but they don't have to be. There are also public API's available. Here you can find such a list of public API's: https://github.com/public-apis/public-apis . It's possible that these public API's may require an apiKey, in that case, you would have to save this apiKey in a `dotenv` or `.env` file (which is also stated in your `.gitignore` file).

If you're using a third party API, you don't have to use this for the web. You could use it in Node.js, for example, which is what I'll also be doing for this project.

# Sources to find which API's I would want to choose

There are obviously various ways to find different API's because there are MANY of them, both web API's and third party API's. To make the search easier for myself, I'll be using MDN for my web API search: https://developer.mozilla.org/en-US/docs/Web/API. For my (public) third party API search, I'll be using https://github.com/public-apis/public-apis .

# Which API will I be using?

As I said earlier, if you're familiar with HTML/ CSS/ Javascript, you probably used web API's before, like `fetch` for example or the `console.log` function, however these API's are **not good enough for this project** , in fact, the reason why they want us to use a web API is so that we look at different web API's we're probably less familiar with and do something "more special" or "more creative" or more "out-of-the-box" with them.

In the beginning I had a few ideas of what I wanted to do and use for my API’s, which you can see below, however this was before I really worked on my project.

Previous ideas for my third party API:

1. https://developer.edamam.com/edamam-docs-recipe-api
2. https://zestfuldata.com/
3. https://rapidapi.com/apidojo/api/tasty/

Previous ideas for a web API:

1. https://developer.mozilla.org/en-US/docs/Web/API/File_System_Access_API
2. xyz

In the end I chose the following API's:

1. Spoonacular - preferred the documentation
2. MediaDevices - I wanted to capture a dish and this is what made it possible

Over time, as I looked more into API’s, I realized I could just look at the documentation and see if I could combine API’s for different goals, such as: creating a progressive enhancement with javascript, using a web API and using a third party API.

## Spoonacular

In Spoonacular I found that you could do something with “image classification by file”, which will return a category with a value. I wanted to make it so the value is put into the input prompt of the name of the dish in my form, which you can submit a dish.

source: source: https://spoonacular.com/food-api/docs#Image-Classification-File.

## MediaDevices

I still had to make it so you could upload an image and this gave me inspiration to make the following: I figured it would be cool to be able to take a picture of something, have it recognized and categorized by spoonacular and putting the value of the category of the picture that was just created, into the input prompt. I wasn’t sure if this was possible with javascript, so I googled around on how to capture a picture with javascript and found the following link: https://usefulangle.com/post/352/javascript-capture-image-from-camera.

## Progressive Enhancement

I already talked about my progressive enhancement, but if it was not clear enough: I want the user to make a picture of their dish, so that spoonacular can sort of “guess” what kind of dish it is, and the I want to put the value of the “guess” or “category” into the input prompt, so that the user doesn’t needs to put in the name of the dish. Without javascript the user is still able to manually fill in the name of their dish.
