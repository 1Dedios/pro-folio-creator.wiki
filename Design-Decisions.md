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