# Design Decisions


## 1. /contact-form (route):

## 1.Troubleshooting/Random Notes

### I. Pulling updates from main into feature branch
The normal workflow: 
* usually from local main to compare with origin/main - `git fetch`
* to actually pull those changes - `git pull`
* go to local active feature branches and rebase (on solo features, merge on shared features) - `git rebase main`

The above usually takes care of syncing changes. Not this time, tried running dev server and recieved reference error in a file. The bug was properly referenced in origin/main and was also in my local main. But for some reason the rebase did not bring that change in. 

Steps that fixed the divergence b/w local main and feature branch (run in feature branch):
* `git check main -- <path/to/diffed/file>`
* `git status` - shows that the file I needed to update with the correct reference has been updated (modified).
* this brought in the necessary changes I needed to avoid the reference error when starting the dev server

### II. Nodemailer + OAuth2.0
It's recommended to use OAuth for sending emails with gmail. Well I've never worked with OAuth, although I have worked with JWT libraries and am aware of what OAuth is and what it's used for. Lets just say placing credentials in a local .env is not enough to send your nodemailer mail. 

#### I. OAuth - GCP/GMail Process:
Note: Gmail Client ID and secret are NOT enough to send mail.
1. access Google Cloud console (thankfully I've used GCP services before)
2. creating a new project in the console and searching for 'Google Auth Platform'
3. configure by placing name and choose type of application (web app in my case)
4. in 'Audience' tab: make user type external (which will place it in testing status - until approved), enter your email in the 'Test users' section
5. in 'Clients' tab: enter your dev url with port assignment - (http://localhost:3000) - under 'Authorized JavaScript origins', finally under 'Authorized redirect URIs' add the following URI - (https://developers.google.com/oauthplayground) - I also added, https://mail.google.com as an authorized redirect (although, not required).
6. click 'create' button and you'll be given the client ID and secret key here, but it's always available when you go to this service in GCP.
7. we now have the client ID and secret key, the only thing missing is the refreshToken. This requires visiting https://developers.google.com/oauthplayground
8. click top right settings wheel, click 'use your own oauth credentials' and enter client ID and secret key. On the left are the APIs you can authorize. I chose https://mail.google.com and clicked 'Authorize APIs'. This resulted in response from the API in Step 2 with a generated authorization code, followed by a click to, 'Exchange authorization code for tokens' button.
9. This generates a refreshToken and an accessToken. Now we have the last piece we needed (refresh token). 

 #### II. Nodejs + .env files
Nodemailer returned `undefined` for credentials in the `.env.local` file. I needed to tell Node.js where to find the .env file. 
So when running .env files with Nodejs include the following in your npm script - `node --env-file=path/to/file <enry-into-app>`