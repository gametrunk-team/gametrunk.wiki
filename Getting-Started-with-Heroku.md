## Introduction to Heroku

Heroku is a site that allows you to deploy and host your web application on the internet. You can also use Heroku to host database and Redis server instances. This guide will walk you through how to setup a Node.js app on Heroku and configure automatic branch deployment with Travis CI and GitHub.

## Introduction to Travis CI

Travis CI is a continuous integration (CI) service that runs automatic tests on your project before it is deployed. This way, if you commit something that breaks your app, Travis CI will run tests and will likely discover that the app is broken and will not deploy the app onto Heroku. Think of it as a safety net for automatic deployment.

### Start by Creating a Heroku Account

Once you create a Heroku account, you will be able to log into heroku.com and create a new app. Give your app a name and a runtime selection, and you will be prompted to set up deployment options for your app. Head to the "Settings" tab, scroll down to "Buildpacks" and add the build pack for the language that you will use for your app (we are going to use Node.js).

### Connect your GitHub Account

1. Click on the GitHub image that says "Connect to GitHub"
2. Click on the button at the bottom that says "Connect to GitHub"
3. You will be asked to enter your GitHub credentials (if you are not already logged into GitHub)
4. Search for the repository that you want to connect to your Heroku app and choose "connect"

### Configure Travis CI

1. Go to http://travis-ci.com and sign in with your GitHub account
2. Go to the profile page and activate the repository that you connected to your Heroku app
3. Add a .travis.yml file to your repository

Your [.travis.yml](https://docs.travis-ci.com/user/language-specific/) file is what Travis CI uses to decide what tests to run on your application. You will need to add environment specific variables into the .travis.yml file so that Travis CI doesn't fail. Because some variables such as API keys and database credentials are private, Travis CI will encrypt them so that no one can see them in plain text.  

You can add environment variables from the settings page on your repository's build page on the Travis CI website.

### Enable Automatic Deployment

1. Head back to Heroku and choose the "Deployment" tab.
2. In the "Automatic Deployment" row, choose a branch to deploy from (usually "master")
3. Check the "Wait for CI to pass before deploy" option and choose "Enable Automatic Deploys"

### Push to GitHub

Now, every time you push to your "master" branch on GitHub, Travis CI will begin running tests on master. If those tests pass, your app will be automatically deployed onto Heroku. You can access your app after it deploys at `yourappname.herokuapp.com`.

## Finishing Notes

This is just the beginning with Heroku! You can configure database and other add-ons in the "Recourses" tab of the Heroku dashboard. You can also add environment variables in the "Settings" tab under "Config Variables". When Heroku runs your app, it will use these values as the environment variables that you specify in your project.