# Design Decisions


## 1. /contact-form/:id (route):

Feature's File Structure
```md
├── services
│   ├── nodemailer
│       ├── email.js
|
├── views
│   ├── contact-form.handlebars
│   ├── success.handlebars
├── routes
│   ├── contactForm.js

```

## I. Execution Plan

### Requirements:
1. store message for portfolio user in the DB
2. send the message to portfolio user through email (Nodemailer).

### Implementation: 
1. separate try...catch for validation of each form field. but one error object which would aggregate each separate validation result errors, if any.
2. try...catch handling the email delivery with a nested try...catch at the top of the scope handling DB queries and insertions.
3. modularized Nodemailer in a services/nodemailer directory and importing those functions into route handler
4. Nodemailer with Gmail requires an email for the service. Originally, tested the service with my own and then created a new email for the project.

#### I. On Deciding to add a finally block after DB transaction (managing connections):
* Usually when interacting with DBs we use libraries i.e Mongoose. In this project it's raw Mongo. 
* These libraries usually handle the pool of connections. When it's raw Mongo, you have to manage connections.
* The team has built the DB connections cleverly by always returning the same connection if it exists. 
* What I didn't see is the closing of connections when interacting with DBs - So rather than closing my implementation with a finally block. I added the db closure in the end of server file to close connection to DB when the app is shut down. 
* This management is clean. The connection almost like a Singleton without polluting the global name space. If it exists, the connection, is the only one returned and the db is shut down when the app closes.


## II.Troubleshooting/Random Notes

### A. Pulling updates from main into feature branch
#### The normal workflow: 
* usually from local main to compare with origin/main - `git fetch`
* to actually pull those changes - `git pull`
* go to local active feature branches and rebase (on solo features, merge on shared features) - `git rebase main`

The above usually takes care of syncing changes. Not this time, tried running dev server and received reference error in a file. The bug was properly referenced in origin/main and was also in my local main. But for some reason the rebase did not bring that change in. 

#### Steps that fixed the divergence b/w local main and feature branch (run in feature branch):
* `git check main --<path/to/diffed/file>`
* `git status` - shows that the file I needed to update with the correct reference has been updated (modified).
* this brought in the necessary changes I needed to avoid the reference error when starting the dev server

### B. Nodemailer + OAuth2.0

#### UPDATE: 

When application is in test mode in GCP, OAuth refresh token expires every 7 days. When in "Production," the token is live indefinitely. Thus, had to change implementation to use app specific password. 

_App Specific Passwords_:

* Configure in your google account for the profile you want to set it up for.
* This one password gives your app access to ALL google features - precisely why it's recommended to use it ONLY for internal tools (as per Nodemailer docs). 


---
It's recommended to use OAuth for sending emails with gmail. Well I've never worked with OAuth, although I have worked with JWT libraries and am aware of what OAuth is and what it's used for. Lets just say placing your gmail credentials in a local .env is not enough to send your nodemailer mail. 

#### I. OAuth - GCP/GMail Process:
Note: Gmail Client ID and secret are NOT enough to send mail.
1. access Google Cloud console (thankfully I've used GCP services before)
2. creating a new project in the console and searching for 'Google Auth Platform'
3. configure by placing name and choose type of application (web app in my case)
4. in 'Audience' tab: make user type external (which will place it in testing status - until approved), enter the email you'll use to send nodemailer mail with, in the 'Test users' section.
5. in 'Clients' tab: enter your dev url with port assignment - (http://localhost:3000) - under 'Authorized JavaScript origins', finally under 'Authorized redirect URIs' add the following URI - (https://developers.google.com/oauthplayground - this is how we get the refreshToken so this is vital). To ensure we scope this service we go to Data > add or remove scopes > Manually add scopes. I added, `https://mail.google.com` scope.
6. click 'create' button and you'll be given the client ID and secret key here, but it's always available when you go to this service in GCP.
7. we now have the client ID and secret key, the only thing missing is the refreshToken. This requires visiting https://developers.google.com/oauthplayground
8. click top right settings wheel, click 'use your own oauth credentials' and enter client ID and secret key. On the left are the APIs you can authorize. I chose https://mail.google.com and clicked 'Authorize APIs'. This resulted in response from the API in Step 2 with a generated authorization code, followed by a click to, 'Exchange authorization code for tokens' button.
9. This generates a refreshToken and an accessToken. Now we have the last piece we needed (refresh token). 

_Note: Nodemailer advises to use the `sendMail()` method within an IIFE function to execute it asynchronously. Well IIFE functions are not often used in new code. The solution? There are 2 implementations of the same solutions._

1. Essentially an async function with a try...catch - a.) can either be its own function or 2.) I could create a re-usable function like `backgroundTask(func)` and pass a function to make it async (async function and internal try...catch) and it can work to make non-async code, async. 
* decided to go with its own function. why? it's not an arbitrary function that I want to make async, it's an important feature for the project. Thus it should be treated as such.

 #### II. Nodejs + .env files
Nodemailer returned `undefined` for credentials in the `.env.local` file. I needed to tell Node.js where to find the .env file. 
So when running .env files with Nodejs include the following in your npm script - `node --env-file=path/to/file <entry-into-app>`

_Note: Also watch out for collisions b/w global environment variables and development environment variables, i.e - using USER in any `.env` file will output the name of the global USER not the user in your environment file._


#### Other Important Docs I've come across:
* [Google & OAuth2](https://developers.google.com/identity/protocols/oauth2)
* []()