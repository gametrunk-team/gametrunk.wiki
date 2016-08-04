## Begin by installing these prerequisites:
* PostgreSQL 9.4 or MySQL, MariaDB, SQLite and MSSQL (Depending on your project but SEAN.JS defaults to PostgreSQL 9.4)
  * start PostgreSQL on your local machine and go ahead and initialize a database for your dev environment to connect to
* Redis Server
* Node.js
* NPM

## Install [Yeoman](http://yeoman.io/) and run the SEAN generator
    $ npm install -g yo
    $ yo seanjs

Follow the generator's prompts to create a base app. It will offer to go ahead and set up the database and redis server for you, but I have been unable to get this to work. To run the project on localhost, type:

    $ grunt

The burner page should now be running at localhost:3000

Edit development.js, production.js, etc., in the config/env folder to configure database and redis connections for your different environments.

## Project Structure

    core
       ├── client
       │   ├── app
       │   ├── config
       │   ├── controllers
       │   ├── css
       │   ├── directives
       │   ├── img
       │   ├── scss
       │   ├── services
       │   └── views
       ├── server
       │   ├── controllers
       │   ├── routes
       │   ├── templates
       │   └── views
       └── tests
           └── client

The project files are divided up into modules. **core** includes the homepage and other error pages. **users** includes the login/authentication views and controllers. Inside each module are client and server folders. The client folder contains:

1. routing info in the config folder
2. controllers
3. html files in the views folder
4. the services, directives, and scss folders with their respective information.

The server folder is structure in a similar fashion. The css folder is dynamically generated from the scss file.

To run the project in production mode:

    $ grunt prod

## Troubleshooting Issues

If you are receiving a sequelize connection error, make sure your redis server is running. To initialize a local redis-server if you already have redis installed, open a terminal and type:

    $ redis-server

If grunt has issues connecting to your PostgreSQL database or Redis server, check the config files for your project to ensure the project is not defaulting to localhost parameters if your database/server is configured differently.

## Notes on the SEAN generator

The SEAN generator we used for Gametrunk allowed us to rapidly prototype our app. Also, it gave us a built-in user authentication system with passport already configured for us. However, the project structure the generator creates is extremely large and complex. For this reason, it might be worth looking for a simpler, lighter-weight method of generating the stack.