# ROUGH DRAFT

Using SEAN.js generator

Steps not done by the generator: 
1. Go to Google Developer Console (https://console.developers.google.com) and create a project. Then create credentials and configure the Authorized Javascript Origins and Authorized redirect URLs for both local and as deployed. Example for Gametrunk: 
Authorized JavaScript origins
http://localhost:3000 
http://gametrunk.herokuapp.com 
Authorized redirect URIs
http://localhost:3000/api/auth/google/callback
http://gametrunk.herokuapp.com/api/auth/google/callback 

Then enable the Google+ API by clicking the Library tab and finding the Google+ API, clicking on it, and clicking enable. You might also have to click "Try this API in APIs Explorer" and enable "Authorize requests using OAuth 2.0".

2. Adding GOOGLE_ID and GOOGLE_SECRET to .env file. Get these from the Google Developer Console. 
GOOGLE_ID=***********************************************.apps.googleusercontent.com
GOOGLE_SECRET=**************************

3. Add "passport-google-oauth": "~0.2.0", to package.json and npm install


Steps done by the generator:
1. Set up the Google OAuth routes.
  app.route('/api/auth/google').get(users.oauthCall('google', {
    scope: [
      'https://www.googleapis.com/auth/userinfo.profile',
      'https://www.googleapis.com/auth/userinfo.email'
    ]
  }));
  app.route('/api/auth/google/callback').get(users.oauthCallback('google'));

2. Setting google clientID, clientSecret, and callbackURL in production/local/whatever config files
  google: {
    clientID: process.env.GOOGLE_ID || 'APP_ID',
    clientSecret: process.env.GOOGLE_SECRET || 'APP_SECRET',
    callbackURL: '/api/auth/google/callback'
  },

3. Set up the necessary exported functions to handle OAuth calls (see example in /modules/users/server/controllers/users/user.authentication.server.controller.js).

4. Create Google strategies file (see example in /modules/users/server/config/strategies/google.js).

5. Create a button with ng-click="callOauthProvider('/api/auth/google')" on desired log-in page.
