# Client-side Component

Just for the sake of the deadline, I copied the text from API, because it's too late.

## Spoonacular

In Spoonacular I found that you could do something with “image classification by file”, which will return a category with a value. I wanted to make it so the value is put into the input prompt of the name of the dish in my form, which you can submit a dish.

source: source: https://spoonacular.com/food-api/docs#Image-Classification-File.

## MediaDevices

I still had to make it so you could upload an image and this gave me inspiration to make the following: I figured it would be cool to be able to take a picture of something, have it recognized and categorized by spoonacular and putting the value of the category of the picture that was just created, into the input prompt. I wasn’t sure if this was possible with javascript, so I googled around on how to capture a picture with javascript and found the following link: https://usefulangle.com/post/352/javascript-capture-image-from-camera.

## Progressive Enhancement

I already talked about my progressive enhancement, but if it was not clear enough: I want the user to make a picture of their dish, so that spoonacular can sort of “guess” what kind of dish it is, and the I want to put the value of the “guess” or “category” into the input prompt, so that the user doesn’t needs to put in the name of the dish. Without javascript the user is still able to manually fill in the name of their dish.

## Not done

Explain how your client-side progressive enhancement works.

- What client-side JavaScript are you using? Explain your code.
- What features of ES6 are you using?
- What did you enhance with CSS?
- What is the fallback when JavaScript is not being used?
- How is browser support? Does the feature work in all browsers?
