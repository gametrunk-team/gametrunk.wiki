This guide uses [OAuth 2.0](http://oauth.net/) and [PassportJS](http://passportjs.org/), a client library for Node, and is from the perspective of integrating OAuth provided by Google into a Node/Angular web app created by a Yeoman generator.

## Steps Not Done by a Generator:

These steps will have to be carried out for every app and cannot really be done automatically.

### 1. Register the app with Google
Go to [Google Developer Console](https://console.developers.google.com) and create a project. Then create credentials and configure the Authorized Javascript Origins and Authorized Redirect URIs for both local and as deployed. For Gametrunk, we have the configurations set for localhost:3000 and the URL for our Heroku app:     
>**Authorized JavaScript origins**  
>http://localhost:3000  
>http://gametrunk.herokuapp.com  
  
>**Authorized redirect URIs**  
>http://localhost:3000/api/auth/google/callback  
>http://gametrunk.herokuapp.com/api/auth/google/callback

Then, enable the Google+ API by clicking the Library tab and finding the Google+ API, clicking on it, and clicking enable. You might also have to click "Try this API in APIs Explorer" and enable "Authorize requests using OAuth 2.0".

### 2. Configure the environment variables
Get your app's client ID and client secret from the Google Developer Console and add them to your environment variables:
`GOOGLE_ID=XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX.apps.googleusercontent.com`   
`GOOGLE_SECRET=XXXXXXXXXXXXXXXXXXXXXXXXXX`

---
## Steps Probably Done by a Generator:
More minimalist examples can be found on the [Google section](http://passportjs.org/docs/google) of the PassportJS website.

### 1. Import Packages 
Add the following to your package.json file and `npm install`:   
`"passport": "^0.3.2",`  
`"passport-google-oauth": "~0.2.0"`   
`"passport-oauth": "^1.0.0",`

### 2. Set Google clientID, clientSecret, and callbackURL in production/local/etc. config files
```
google: {  
    clientID: process.env.GOOGLE_ID || 'APP_ID',   
    clientSecret: process.env.GOOGLE_SECRET || 'APP_SECRET',   
    callbackURL: '/api/auth/google/callback'  
},   
```

### 2. Set up the Google OAuth routes, if necessary
```
app.route('/api/auth/google').get(users.oauthCall('google', {
  scope: [
    'https://www.googleapis.com/auth/userinfo.profile',
    'https://www.googleapis.com/auth/userinfo.email'
  ]
}));
app.route('/api/auth/google/callback').get(users.oauthCallback('google'));
```

### 3. Create Google strategies file for Passport, using passport.use()
See example in [our Google strategies file](https://github.com/gametrunk-team/gametrunk/blob/7fbefc0a71b53c68a133ec0a67fb2fb264f7e867/modules/users/server/config/strategies/google.js).

### 4. Create a function and callback function using passport.authenticate() and set up related functions, if needed
This is the function that your user clicking "sign in with Google" should route to.

See example in [our user authentication controller](https://github.com/gametrunk-team/gametrunk/blob/7fbefc0a71b53c68a133ec0a67fb2fb264f7e867/modules/users/server/controllers/users/user.authentication.server.controller.js). Of particular interest are the oauthCall() and oauthCallback() functions and the saveOAuthUserProfile() helper function. Note that saveOAuthUserProfile() uses Sequelize to access a database of users and Cloudinary to upload the profile picture imported from the user's Google profile.

### 5. Create a button
Add a button like this to desired log-in page for users to click:  
```
<a ng-click="callOauthProvider('/api/auth/google')">
    <img ng-src="/modules/users/client/img/buttons/google.png" class="img" width="225">
</a>
```