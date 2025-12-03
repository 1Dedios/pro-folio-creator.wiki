# Design Decisions


## 1. /contact-form route:

### 1.Troubleshooting/Random Notes

#### I. Pulling updates from main into feature branch
The normal workflow: 
* usually from local main to compare with origin/main - `git fetch`
* to actually pull those changes - `git pull`
* go to local active feature branches and rebase (on solo features, merge on shared features) - `git rebase main`

The above usually takes care of syncing changes. Not this time, tried running dev server and recieved reference error in a file. The bug was properly referenced in origin/main and was also in my local main. But for some reason the rebase did not bring that change in. 

Steps that fixed the divergence b/w local main and feature branch (run in feature branch):
* `git check main -- <path/to/diffed/file>`
* `git status` - shows that the file I needed to update with the correct reference has been updated (modified).
* this brought in the necessary changes I needed to avoid the reference error when starting the dev server

#### II. Nodemailer + OAuth2.0
It's recommended to use OAuth for sending emails with gmail. Well I've never worked with OAuth, although I have worked with JWT libraries and am aware of what OAuth is and what it's used for. Lets just say placing credentials in a local .env is not enough to send your nodemailer mail. 

OAuth Process:
* access Google Cloud console (thankfully I've used GCP services before)
* creating a new project in the console and searching for 'Google Auth Platform'
* configure by placing name and choose type of application (web app in my case)
* click 'create' button and you'll be given the client ID but it's always available when you go to this service in GCP
* client secret can be found in the same place

Client ID and secret were not enough to send mail. Error response received from the attempt - `Can't create new access token for user`