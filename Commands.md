Op deze pagina, zal ik een lijstje maken van commands die ik o.a. gebruik. Dit is puur en alleen voor mezelf.

De windows path naar je WSL directory is: `\\wsl$`

# Inhoud

- [WSL](#wsl)
- [Git](#git)
- [Node.js](#nodejs)
- [Vscode](#vscode)
- [Javascript](#Javascript)
- [Aantekeningen over commands](#aantekeningen-over-commands)

# WSL

- `pwd` = print working directory
- `cd [FOLDER]` = change directory
- `mkdir [FOLDER NAME]` = make directory
- `ls -l` = list folder -long (information)
- `ls -la` = show hidden folders
- `touch [FILE NAME].js` = creates file
- `cd ..` = go back 1 directory up (folder back)
- `rm [FILE NAME]` = final delete, not in the bin
- `rm -rf [FILE]` = force remove
- `rm -d [FOLDER NAME]` = removes directory
- `open [FILE NAME]` = opens file in default program for it
- `less [FILE NAME]` = bestand als text lezen
- `explorer.exe` = kijken in welke map je zit buiten je WSL
- `echo [INSERT STRING TEXT]` = printing a string
- `echo [STRING TEXT] > [FILE NAME].txt` = printing text into a file
- `clear` = clear the terminal

- `mv [FILE NAME].txt [FOLDER]/[FILE NAME].txt` = move files from current directory to [FOLDER]
- `mv [FILE NAME].txt [NEW FILE NAME].txt` = renames [FILE NAME].txt to [NEW FILE NAME].txt
- `cat [FILENAME OR STRINGS]` = to concatenate files
- `cp [FILENAME 1] [FILENAME 2]`= copy file 1 into file 2

## Locations

- `cd /` = for root directory
- `cd ~` = for user directory
- `cd .` = for current directory

# Git

- `git pull` = fetch + merge from your project on github
- `git add`
- `git commit`
- `git push`
- `git fetch` = Looking at the changes of your project and putting them on your local computer, without merging any files

- `git init` = make directory a repo
- `git clone [LINK REPO]` = clone a repo
- `git remote -v` = informatie over origin
- `git remote add [NAME OF THE COMMIT] [LINK OF REPO]` = to stage your repo into the `origin` (the remote repo)
- `git push -u [NAME OF THE COMMIT] master` = to push your commit into the `origin`

- `git status` laat zien of je bestand is gewijzigd & `unstaged ` is (door rood), of wel `staged` is (groen)
- `git checkout [BRANCH NAME]` is for when you want to move your `HEAD` pointer to a different `branch` or `commit`

# Node.js

- `node [FILENAME.js]` = runs code in node ; access the REPL (Read Evalutation Print Loop)
- `npm run [SCRIPTNAME]` = in package.json there are `"scripts"`, below is the `[SCRIPTNAME]` and it will run the command stated next to it

- `nmp init` = create package.json
- `npm install [NPM MODULE]` = to install a npm module, read the guide tho
- `npm install [NPM PACKAGE] --save` = this package will be installed in your project and added in your package.json as dependency

- `npm list -g --depth 0` = see which packages are globally in your system
- `npm -v` = check node version
- `.exit` = exit some process (if you're stuck in a screen)
- (ctrl + c) 2x = exit some process (if you're stuck in a screen)

# Vscode

- `module.exports = literal | function | object` or `module.exports = sum` = to export a module, put it below in your `.js` file
- `var sum = require('./sum.js')` = to import the `sum` module

- `.gitignore` = bestand, waarin je de modules moet typen die je niet mee wilt exporteren of pushen naar je github

# Javascript

- `const = [VALUE]` = for values that never change
- `let = [VALUE]` = block level {} variables, does not exist outside the scope
- `let [NAME FUNCTION/OBJECT] => {}` = arrow function

bron: https://www.youtube.com/watch?v=1mgLWu69ijU

# EJS

- `<% %>` = to run code
- `<%= %>` = replace code with text
- `<%- %>` = to include parials

# Heroku

- `heroku --version` = check heroku version
- `heroku login` = login with heroku on the browser
- `heroku create -a example-app` = to make a new heroku remote and an empty heroku git repo
- `git remote -v` = check remotes
- `heroku git:remote -a example-app` = to make a heroku remote for the existing example-app
- `git remote rename heroku heroku-staging` = rename a remote (this case heroku to heroku-staging)
- `git push heroku main` = to deploy code after commiting
