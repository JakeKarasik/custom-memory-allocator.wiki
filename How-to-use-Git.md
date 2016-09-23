#Commands

## To check current branch or get current info:

`$ git status`

***
## To make a new branch (and set current branch to the new branch):

(if you are on master)

`$ git checkout -b branch-name-without-spaces`

(if NOT on master do this)

`$ git checkout master`

`$ git checkout -b branch-name-without-spaces`

***
## To change branches:

`$ git checkout branch-name`

***
## To commit:

`$ git add .`
`$ git commit -m "message about commit"`

***
## To push:

`$ git push origin branch-to-push-from`

***
## To pull:

`$ git pull origin master`

***
# What to do
1. Make a new branch or switch to branch that you want to work on (do not edit master, you must work in another branch)
2. Edit files
3. Add -> Commit -> Pull (To make sure files haven't changed on github) -> Push (if ready to push, otherwise keep adding commits until ready)