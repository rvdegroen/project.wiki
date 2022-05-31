Op deze pagina vind je mijn "theoretische onderzoek", dus geen gebruikersonderzoek. 

# Table of Contents

- [About Open Source Projects](#about-open-source-projects)
- [Git](#git)
- [Node.js](#nodejs)
- [Routing](#Routing)

# About Open Source Projects

Open source projects are projects that people can use. How people can use your work, depends on the license you have chosen for your project. 

## About licenses

Choosing a license guarantees that others can work on your project, without any troubles and protects you from legal situations.  

The most popular licenses are 
* Apache 2.0
* MIT (everyone can do with your code what they want and make it closed source) 
* GPLv3 (everyone can do with your code what they want, but it must remain open source)

You add a license in your github respository by creating a license file and simply copy & paste the license in it.
This is another handy link: https://choosealicense.com/  

### The license I chose for this project

For this project I chose a GPLv3 license, because I don't want people to use my code without getting any credit or allow it being used in "closed source projects". I know it's not really something to worry about it right now, but this is what I want nonetheless. 

## Readme
A readme is for the following:
Telling you what the project does
Why the project is useful
How to get started
Where you can look for help if needed

You can also use it to answer other questions people might have about your project or how you handle contributions, what the goals are, the licenses, whether or not you accept contributions etc.  

If you need help to make a readme, visit https://www.makeareadme.com/ for help. 

### My own readme research 

This is a small research to see what people write in their readme files. 

Link: https://github.com/ohmyzsh/ohmyzsh/blob/master/README.md
Contents of the readme file: 

* What is it?
* Why does it exists?
* What does it do?
* Where can I find more information?
* How do you install it?
* Configuration
* FAQ
* About updates
* How can you uninstall the application
* How do you contribute?
* What not to do when contributing
* Social media
* License

The readme is pretty long, there's a lot of information, useful for if you want to start immediately with installing. 

Link: https://github.com/unixorn/awesome-zsh-plugins/blob/main/README.md
Contents of the readme file: 

* Tiny introduction 
* Table of contents
* List of frameworks

The readme is incredibly long. I stopped scrolling. I see why you would need a table of contents here. 

Link: https://github.com/Z4nzu/hackingtool/blob/master/README.md
Contents of the readme file: 

* Introduction of which programs are compatible, I guess
* Updates or versions
* Menu (table of contents)
* Adding sources would be handy

### My readme conclusion 

A readme file is a document in which you communicate what your product is, what it does, why it exists, how to use it and how to deal with issues and how to fix them. If you have a project in which people collaborate together, you'd also state how people would contribute to the project.  

## Contributing guidelines

* You can create a contributing file that tells users how to contribute to your project. Things you might want to include: 
* Start with a thankyou for contributing to set a welcoming tone
* How to file a bug report
* How to suggest a new feature
* How to set up your environment and run test
* The types of contributions you’re looking for
* Your vision for the project
* How contributors should contact you 
* For more info, visit https://opensource.guide/code-of-conduct/ 

## Code of conduct

A code of conduct sets ground rules for behaviour for your participants and is useful for bigger projects or for a company, so you reduce the stress as a maintainer. 

It also tells you who these expectations apply to, when and what to do when a violation occurs. 

bron: https://opensource.guide/starting-a-project/#launching-your-own-open-source-project  

***

# Git

**.git:** Your .git file stores all your commits and it’s history.

**Personal access token:** Sometimes `Git` will ask you for a personal access token as password in your WSL. To get your personal access token: 
Settings > dev settings > personal access token > generate new token

## Git workflow

The git workflow is kind of "the flow" of how you work in git.

git repository > pull > add staging > commit > push > git repository

![git workflow](https://uidaholib.github.io/get-git/images/workflow.png)

"origin" a remote repository where you publish your commits.  

bron: https://uidaholib.github.io/get-git/3workflow.html

## Cloning

The first time you create a copy of your repo on your pc. Cloning, creates a folder on your pc. It adds a git folder in your pc. It sets up a remote connection to a repository, that’s called `origin` . Lastly it does a checkout automatically of the `main` branch and it creates the files in your working copy on your local computer. 

## Pull

When you download the latest commits from your remote repository and git automatically then merges all the commits.

## Staging, committing and pushing in WSL 

Just like in the terminal (ubuntu), you can stage, commit and push in vscode. 

![screenshot-on-how-to-commit-and-stage-in-vscode](https://i.imgur.com/Rq0XVrz.png)

I will list a few commands for in the terminal as a refresher, below:

* `git init` - make a git repo
* `git add [FILENAME.txt]` - stage 
* `git status` - see status
* `git commit -m [“TITLE OF COMMIT”]` - committing
* `git  push (-u origin main)` - pushing 

***

# Node.js

**`Node.js` let’s you run javascript outside of a browser. **
**`Node.js` = different than the browser, because there is no `DOM`** 

**Node.js is: **
* `Event-based` 
* `Non-blocking`: een stukje code blokkeert de rest niet van de code en voert deze synchroon uit. Bij `javascript` in de browser wordt de code van top naar onder gelezen lijn voor lijn.
* Snel vanwege `non-blocking`

## Modules
Hoe handig is het om een bestand te hebben waarin je alle functies hebt en je kan het in een andere script aanroepen. Als je op het web twee scripts hebt, dan wordt het tweede script niet gerunned voordat de eerste klaar is.
 
**In node is dit opgelost:**

* In node kan je een `js` bestand hebben
* Export bestand door `module.exports` = sum
* In een andere bestand kan je dit bestand importeren.

**Dit noemen wij `modules`**

### Import & export modules 

To import, you,ll always need to export the file, by writing `module.exports = sum`
* Het is gebruikelijk, om dezelfde variabelen overnemen van het andere js bestand (Anders worden ze overgeschreven en dan werkt er misschien iets niet).

Importeren en exporten doe je door de volgende 2 lijn van code in je `file.js` te typen: 

* `module.exports = literal | function | object` or `module.exports = sum` = to export a module, put it below in your `.js` file 
* `const sum = require('./sum.js')` = to import the `sum` module

To require a package in your .js file, you basically type the same thing when you want to import it.

* `const sum = require('./sum.js')`
 
## Dot notation

`Module.exports` (2nd field are the properties)

## Packages

1. Global packages = installed in one place, can be used in every directory
2. Local packages = installed in a directory and can only be used in that directory

bron: https://nodejs.dev/learn/npm-global-or-local-packages

## Dependencies

1.  `**Dependencies**` are declared in the package.json and tells the file which modules they're dependent on. If you `npm install` from the `root` then it will also install the modules, stated in the dependencies. 

2.  `**DevDependencies**` are used to develop: to build, check and test the project. 

## Semver

`semver` stands for semantic versioning and is used for stating versions. 

1. The first numbr is a major version, meaning major changes (not easy to change)
2. The second number is a minor version, meaning minor changes, such as introducing a new feature (easy to change)
3. the third number is a patch, meaning it can be used for the tiniest changes, such as bug fixes (easy to change)

![npm-versions](https://i.imgur.com/pXiKlMy.png)

bron: https://www.geeksforgeeks.org/introduction-semantic-versioning/

## Scripts in package.json

In your `package.json` file there is a line that says `'scripts'`. You can make your own script by adding a `[SCRIPT_NAME]` below, followed by the command it needs to execute, let's say `ls -lA` . 

![screenshot](https://i.imgur.com/eErnSw2.png)

To execute the script you simply run the next code in the terminal: `npm run [SCRIPT_NAME]` and it will execute `ls -lA` . You could also type `"node index.js"` if you would want it to run `index.js` . 


bron: https://docs.npmjs.com/cli/v8/using-npm/scripts

***

# Routing
