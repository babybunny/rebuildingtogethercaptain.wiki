### Set up

Clone from https://github.com/babybunny/rebuildingtogethercaptain.git

Here's a suitable .git config that works on Google Cloud Shell:

```
[core]
        repositoryformatversion = 0
        filemode = true
        bare = false
[remote "origin"]
        url = https://github.com/babybunny/rebuildingtogethercaptain
        fetch = +refs/heads/*:refs/remotes/origin/*
[branch "master"]
        remote = origin
        merge = refs/heads/master
[branch "endpoints"]
        remote = origin
        merge = refs/heads/endpoints
```

### Tracking issues and branches
 
We use the github issue tracker to record the purpose of all changes, no matter how small.
We'll use a convention of using the issue number to create a name for a git branch and app version. 

Create an issue and it will automatically get an ID.

    https://github.com/babybunny/rebuildingtogethercaptain/issues/216

In this example it's 216 and our branch and version will be `issue216`.

Start on the master branch, nothing pending.

```
$ git co master
$ git pull
$ git status
On branch master
Your branch is up-to-date with 'gh/master'.
nothing to commit, working directory clean
```

Make a new branch.

    $ git co -b issue216   

Set version in app.yaml to "issue216"

    version: issue216

Make some changes to the code.

### Deploy and test cycle.  

Commit every time you have something that looks like progress.

    $ git commit -a -m "description of my change"

If you haven't initialized the javascript app, 

```
$ npm install
$ npm run-script grunt
```

Deploy using GAE Launcher local app (Use "Control > Clear deployment credentials" if you get a 403 error) or `gcloud app deploy`.  Deploying the master branch doesn't work from gcloud because it's in python2.5 and needs to be upgraded to python2.7. Using `dev_appserver.py`  with the main branch doesn't work because it requires a bunch of stuff to be installed locally (like Django at least).  The endpoints branch can be deployed by either method, and can also be tested locally with `dev_appserver.py`.  Here's the command to deploy the endpoints branch:

    $ gcloud app deploy --no-promote --version issue216 app.yaml

Test at the version-specific URL.  You'll have to edit the "issue216" part to match your issue.  This part matches the version number you put in `app.yaml`.
https://issue216-dot-rebuildingtogethercaptain-hrd.appspot.com/

You can compare with the default version at https://rebuildingtogethercaptain.appspot.com

Repeat as desired.  Change, deploy, commit.

    $ git commit -a -m "oops, fix something"



Once everything looks good submit a pull request.

### Submit a pull request.

Push the issue216 branch to github.

```
$ git status
  On branch issue216
  nothing to commit, working tree clean

$ git push origin issue216
```

Go to: https://github.com/babybunny/rebuildingtogethercaptain/pulls

Click: `New pull request`

Select the branch you want to compare against the base branch.
```
base: master ... compare: issue216
```
If you tested your version on the endpoints branch, include the version-specific URL in comment section.

Click: `Create pull request` to have your code reviewed.
 
   
Once everything looks good we want to share with the world.

### Migrate traffic to the new version using the console:
https://console.cloud.google.com/appengine/versions?project=rebuildingtogethercaptain-hrd&moduleId=default

Click the check box next to your version and then click "Migrate Traffic" at the top of the page.  
After a few seconds your code will be serving on the main site. 

### Push your changes to the repo

Merge the issue216 branch, merge back into master branch. 

```
$ git co master
$ git pull 
$ git merge issue216
```

Enter a simple message like : "merging issue 216"

Send to the github server. 

    $ git push

Close the issue at https://github.com/babybunny/rebuildingtogethercaptain/issues/216

You're done!