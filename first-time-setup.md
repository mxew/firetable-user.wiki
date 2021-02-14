## introduction
These steps assume you already have git and node.js installed locally.

## create new firebase project
* [make a new Firebase project to use for your firetable room](https://console.firebase.google.com/)

## firebase authentication
* switch to "Authentication" under the "Build" menu in the Firebase console
* enable email/password sign in method

## firebase realtime database
* switch to "Realtime Database" under the "Build" menu in the Firebase console
* select create database
* select either test or locked mode (doesn't matter what you pick here... we're about to set our own rules anyways)
* switch to the "rules" tab and replace the existing JSON content with the entire JSON file found [here](https://github.com/mxew/firetable-hostbot/blob/master/firebase-rules.json).
* hit publish

## front end configs
* `git clone https://github.com/mxew/firetable-user.git`
* make a copy of config.js.example (found at root of firetable-user)
* rename copy to config.js
* edit contents of config.js with [your own configs/api keys](https://github.com/mxew/firetable-user/wiki/firebase-config-settings)
* make sure your config.js file is located at the root of your front end (same level as index.html)

## set up firetable user login for hostbot
* we need a firetable login for your hostbot to use. navigate to your new firetable site (you can navigate to index.html locally if you haven't deployed the front end to a webhost yet) in a web browser to make an account.
* at this stage, it should say Loading firetable... at the top of the page, but the sign up form will already work. choose an email address, username (this will be the bot's username), and password.
* you can use the importer to import a playlist for your bot user to use (with the !upbot and !downbot commands). you can also log back in as the bot user later to do this.
* make note of the email you password you chose for the bot, and log out

## set up your own firetable user login
* follow the previous steps to set up an additional account for yourself

## set hostbot and supermod roles
* for this step, open the [Firebase Console](https://console.firebase.google.com/), and navigate to the Realtime Database section for your project
* under the data tab, you should see some data has already been populated.
* expand the `users` data tree to find the listings for both yourself and the hostbot user accounts
* for the hostbot account, add a child named `hostbot` with value `true` (don't give anyone else this role... ever. there should only be one hostbot account.)
* for your own account, add a child named `supermod` with value `true` (SIDE NOTE! Currently, this is the only way to assign supermods. You can do this in the future to create additional admins. Regular mods can be assigned in the firetable chat by a supermod typing `/mod username`.

## setting up hostbot
* `git clone https://github.com/mxew/firetable-hostbot.git`
* cd to created directory and npm install to get dependencies
* make copy of .env.example, rename to .env, add in your api keys and the bot's firetable login credentials (use the firetable login credentials you set up earlier for the `FIRETABLE_USER` and `FIRETABLE_PASS` fields).
* ADAM_URL, LASTFM_SESSIONKEY, and LASTFM_APIKEY are optional. Remove/don't set these if you aren't using them. (The last.fm creds are for scrobbling all room plays to a last.fm account, and ADAM_URL is an Indie Discotheque specific feature)
* SIDE NOTE: if you are using Heroku or another server environment for hosting, you will need to set the environment variables through their console/process instead. 
* node app.js to run

## final steps
* with the hostbot running, you should now see the hostbot show up in the users list (with the ROBOT role)
* type !addme in chat. the bot will then kick you off the table for not having any tracks in your queue, but this step initializes the rest of the realtime db. you should now see the "Nothing is playing" message in place of the "Firetable Loading..." message. 
* setup is complete!

## hosting
### front end (firetable-user)
The front end is all static files! You can host this anywhere that hosts static files (github pages, [firebase hosting](https://github.com/mxew/firetable-user/wiki/Deploy-to-Firebase-Hosting), traditional shared webhost)
### hostbot (firetable-hostbot)
This can be hosted locally on a machine with node.js installed, or any hosting provider with node.js support (Heroku free dynos work great!)