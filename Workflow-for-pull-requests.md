### Set up
 
We are currently merging all issues into the *service* branch.

Make sure your .git/config includes the following:
```
[remote "origin"]
        url = https://github.com/babybunny/rebuildingtogethercaptain
        fetch = +refs/heads/*:refs/remotes/origin/*
[branch "service"]
        remote = origin
        merge = refs/heads/service
```
### Tracking issues and branches
 
We use the github issue tracker to record the purpose of all changes, no matter how small.
We'll use a convention of using the issue number to create a name for a git branch and app version. 

Create an issue and it will automatically get an ID.

    https://github.com/babybunny/rebuildingtogethercaptain/issues/216

In this example it's 216 and our branch and version will be `issue216`.

Start on the service branch, nothing pending.


```
$ git co service
$ git pull
$ git status
On branch service
Your branch is up-to-date with 'origin/service'.
nothing to commit, working directory clean
```
Make a new branch.

    $ git co -b issue216   


### Deploy and test cycle.  

If you haven't initialized the javascript app, 

```
$ npm install
$ npm run-script grunt
```

You can test locally using 'dev_appserver.py' or you can deploy to endpoints branch.

Here's the command to deploy the endpoints branch:

    $ gcloud app deploy --no-promote --version issue216 app.yaml


Make some changes to the code.


Commit every time you have something that looks like progress.

    $ git commit -a -m "description of my change"

You can compare with the default version at https://rebuildingtogethercaptain.appspot.com    

Repeat as desired.  Change, deploy, commit.

    $ git commit -a -m "oops, fix something"   


Once everything looks good we want to submit a pull request.

### Submit a pull request.

Deploy your version to the endpoints branch with the following command:

    $ gcloud app deploy --no-promote --version issue216 app.yaml

Make note of your 'target url' which prints out in your terminal.  
It will look something like https://issue216-dot-rebuildingtogethercaptain-hrd.appspot.com/   



### Push your local branch to *github* remote branch for review.


```
$ git status
On branch issue216
nothing to commit, working tree clean

$ git push origin issue216
```
    
**Go to:** [rebuildingtogethercaptain-pull-request-section](https://github.com/babybunny/rebuildingtogethercaptain/pulls)


**Click:** New pull request


In the drop-down select which branch you want to compare. 

    base: service ... compare: issue216


GitHub takes our branch name and automatically generates a pull request title.

       <issue216>/<title_of_pull_request>



Paste your 'test url' in the comment section. 



**Click:** Create pull request
    
     
