# Table of Contents

- [What is Deploying](#what-is-deploying)
- [Pre-installation](#pre-installation)
- [Installation](#installation)
- [Deployment](#deployment)

# What is Deploying

For deployment I'm using Heroku, because in week 4, our teacher Ivo demonstrated how to deploy in Heroku. I figured if I'd use Heroku and something were to go wrong, I'd be able to quickly fix any issues I'm having. This is important to me, because I only have a limited amount of time to work on my feature.

# Pre-installation

Before I installed anything, I googled how to deploy Heroku with Git and found the following documentation that I used as a guide during the time of deployment: https://devcenter.heroku.com/articles/git .

# Installation

Below I'll explain the following steps I took to install everything I needed before I was able to deploy my project.

1. First I had to install Heroku CLI, which was part of the documentation that I mentioned above. I had to look at the "linux ubuntu" section, because that's what I'm using for this project. I copied and pasted the line `curl https://cli-assets.heroku.com/install-ubuntu.sh | sh` to do this.

2. I installed Heroku on my terminal within my project with `npm install heroku --save` or `npm install -g heroku --save`. Apparently this installation had issues, so I just tried to fix these issues with `npm audit fix`.

3. I then created a Heroku remote, which I'll need as "destination" for the deployment. I did this with `heroku create -a dishexchange`. `dishexchange` is the name of my app in Heroku.

4. The terminal asked me to login, so I clicked on the link, which opened my browser and I only had to click on login.

5. To check if my remotes were correct I typed into the terminal of my project: `git remote -v` which showed all of my remotes (Heroku & Git in my case).

# Deployment

Before deploying, you'll always need to commit your changes. I tried to deploy my project with `git push heroku main`, but the application didn't start. This is because I had to put the `variables` and `values` of my `dotenv` file into the config vars settings of Heroku.

## Dealing with Errors

I still had to deal with 2 errors.

1. The first one was a `error H10`. I figured I could just google what the issue was, because I didn't really understand what I was seeing in my terminal. I quickly found a website (https://dev.to/lawrence_eagles/causes-of-heroku-h10-app-crashed-error-and-how-to-solve-them-3jnl), explainging I need a procfile to tell my Heroku app what to run.

2. The second error I had was a `error H20`, which I also googled and found: https://stackoverflow.com/questions/18679690/heroku-nodejs-app-with-r10-h10-and-h20-errors. I still had my app located on `port 3000` of my `localhost`. According to the post it is explained that Heroku sets up their own post, so if you're specifying one yourself, Heroky just won't listen to you. This is why I put `app.listen(process.env.PORT || 3000);` in my `server.js`.
