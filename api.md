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

Of course there are multiple choices as far as it goes to choose an API for in my project, so I'll talk about all of my options in the following paragraphs. 

## Web API 

As I said earlier, if you're familiar with HTML/ CSS/ Javascript, you probably used web API's before, like `fetch` for example or the `console.log` function, however these API's are **not good enough for this project** , in fact, the reason why they want us to use a web API is so that we look at different web API's we're probably less familiar with and do something "more special" or "more creative" or more "out-of-the-box" with them. 

Moving onto my feature, I want you as a user to be able to upload a picture in the form and for this I will want to use the "File System Acess API" : https://developer.mozilla.org/en-US/docs/Web/API/File_System_Access_API .

Source: Robert Spier

## Third Party API 

As third party API, I would like it to be possible that my app recognizes a recipe and therefore also it's recipes, so that when you're filling in the ingredients, it will recommend you ingredients that starts with the characters you typed into the form field. For this I would need a recipe or ingredients API and for this I found:

1. https://developer.edamam.com/edamam-docs-recipe-api
2. https://spoonacular.com/food-api
3. https://zestfuldata.com/
4. https://rapidapi.com/apidojo/api/tasty/

I found different public API for this and I basically want to use the one with the easiest documentation, as I don't have much time left. The API that matched these requirements were Zestfuldata and Spoonacular. I decided to go with Spoonacular, because I preferred the documentation more. 


