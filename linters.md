# Table of Contents

- [Table of Contents](#table-of-contents)
- [What are linters?](#what-are-linters-)
- [What am I looking for in a linter?](#what-am-i-looking-for-in-a-linter-)
- [Which linters will I research?](#which-linters-will-i-research-)
- [Which linter will I use?](#which-linter-will-i-use-)
- [Formatter](#formatter)
- [Formatter and EsLint config](#formatter-and-eslint-config)

# What are linters?

Linters are tools to help you with programming and tells you if there are any errors or bugs in your code and it also helps you with readability (Source: https://sourcelevel.io/blog/what-is-a-linter-and-why-your-team-should-use-it). There are different type of linters and there are different linters for different programming languages. 

# What am I looking for in a linter?

I basically want a linter that is well known and commonly used in different programming languages, because I do plan on learning more programming languages in the future and it would be nice to use a linter that I'm already comfortable using. I also want a linter that I am able to learn from - good documentation is crucial for this. 

# Which linters will I research?

I will research 3 linters:

1. EsLint - because I've heard alot about this linter, so it's probably well known.
2. JsHint - When I was following a course I saw that the people were using JsHint and that's when I got curious about this linter. 
3. JsLint - It sounds a mix between JsLint and EsLint so I think that's just a bit funny. It makes me kinda interested to see what the differences are.

## EsLint

EsLint is the newest linter out of the three linters. It's easy to install, it's flexible in the sense that there are extra settings you can change, there are many plugins avalable, EsLint also tells you which rule is causing what problem. Aside from that EsLint also supports programming languages (libraries), like JQuery, Node.js, commonjs, es6, amd, mocha, jasmine, jest, phantomjs, qunit, mongo, applescript, atomtest, greasemonkey and a lot more.  EsLint seems very beginner friendly, except for maybe some configuration, but if it works better than the other 3 linters, I'll probably be using this one. EsLint seems to be the most popular one out of the three linters, because on npm.com it has a weekly downloads of 24 million. 

## JsLint

JsLint was created by Douglas Crockford in 2002. You can immedediately use JsLint after installing it, however you can not configure so much, you can't add custom rules, which you will might need in bigger projects, and the documentation is really that great as it lacks information (source: https://www.sitepoint.com/comparison-javascript-linting-tools/#:~:text=JSLint%20is%20strict%20and%20not,and%20other%20problems%20as%20well.). The way JsLint gives errors can be confusing as it doesn't always tells you which exacty rule is causing an error. JsLint seems to be the least popular one out of the three, because on npm.com it has a weekly downloads of 34k. 

## JsHint

JsHint is a "more configurable version of JsLint", which makes it a better linter for bigger projects, the documentation for every rule is also available, but to make the linter useful, you will first need to configure it which can be confusing. It does support multiple programming lanaguages (or libraries), like JQuery, NodeJS, Mocha or QUnit. The only good thing that JsHint has in my opinion is that JsHint seems to be widely used. The confusing about the errors not specifying which rule is causing it is a major down-side for me. JsLint seems to be the second popular one out of the three, because on npm.com it has a weekly downloads of around 500k. 

# Which linter will I use?

I have nothing good to say about JsLint. As a beginner documentation is everything to me, if I don't have that, I don't have a foundation to learn it as quickly as possible due to my deadline for this project. The only good thing that JsHint has in my opinion is that JsHint seems to be widely used. The reason why you would use a linter is so it can tells you about errors and apparently Eslint just does this better than JsHint. On top of that, EsLint is also alot more populat than the other two linters, which don't even have a weekly download of at least a million, meanwhile EsLint has 24 million weekly downloads currently on npm.com. For all these reasons, I'll be using EsLint. 

# Formatter

A formatter is an extension that can be used to format your code. This can be especially helpful while working in team projects and it's required to write the same code in the same format.

The formatter I'm usually using is prettier, just because it's well known and it was recommended to me. While researching about EsLint I have found out that prettier can actually cause problems for EsLint. For this I will need to configure prettier and EsLint so they won't "bother" each other.

# Formatter and EsLint config

As I explained earlier, I have to configure EsLint and Prettier, so they won't cause problems for each other. To configure both, I have found the following website: https://developer.edamam.com/edamam-docs-recipe-api and wil use this as a guide for myself. 

## How did I configure EsLint?

To install EsLint, I followed the guide on: https://eslint.org/docs/user-guide/getting-started. With the `npm init @eslint/config` command, I set up a config file, to check on errors, syntax and code style. I chose the style guide of Airbnb, because apparently Airbnb is well known for it's good coding style. I also asked my teacher, Robert Spier, about his opinion on which style guide I should be following and he also recommended Airbnb.  

## How did I set up prettier with EsLint?

Right of the bat, I noticed that EsLint showed a lot of errors, because I'm using Prettier as my formatter. This means that I need to configure my EsLint, so I'm able to use Prettier with is. I've used the following link to set up my EsLint together with Prettier: https://gist.github.com/bradtraversy/aab26d1e8983d9f8d79be1a9ca894ab4. 

1. First I ran the following command: `npm i -D eslint prettier eslint-plugin-prettier eslint-config-prettier`
2. I added in my eslintrc.json file `"prettier"` in `"extends"` & `"prettier/prettier": "error"` in `"rules"`: 
```
"extends": [
        "airbnb-base",
        "prettier"],
"rules": {
        "prettier/prettier": "error"
    }
```
3. I enabled **format on save** in my vscode and set up my **default formatter** with **Prettier**. 
4. I made a `.eslitnignore` file, because it my `.env.` file kept having an error and I wanted my linter to ignore this error. 
5. I made a `.prettierrc` in case I want to configure my Prettier. Rc typically stand for configuration. 
6. In my rules I also put `"no-console": "off"` because it's best practice for not using it as it's slower (sync). 
7. In my rules I also put `"prefer-template: "off"` because in my code I'm using a `+` which is easier for me to read than a `$`, otherwise it keeps making me confused for now. 

sources: https://eslint.org/docs/user-guide/configuring/ignoring-code
https://eslint.org/docs/rules/no-console
