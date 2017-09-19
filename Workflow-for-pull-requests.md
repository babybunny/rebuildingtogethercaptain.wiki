### Tracking issues and branches

We use the github issue tracker to record the purpose of all changes, no matter how small. We'll use a convention of using the issue number to create a name for a git branch and app version.

Create an issue and it will automatically get an ID.

    https://github.com/babybunny/rebuildingtogethercaptain/issues/216

In this example it's 216 and our branch will be 'issue216'.

Start on the service branch, nothing pending.

'''

$ git checkout service
$ git pull
$ git status
On branch service
Your branch is up-to-date with 'gh/service'
nothing to commit, working directory clean.
'''

Make a new branch.

    $ git co -b issue216

Make some changes to the code.

### Deploy and test cycle.

You can test locally using 'dev_appserver.py' or you can deploy to endpoints branch.

Here's the command to deploy the endpoints branch:

    $ gcloud app deploy --no-promote --version issue216 app.yaml


Commit every time you have something that looks like progress.

    $ git commit -a -m "description of my change"

You can compare with the default version at https://rebuildingtogethercaptain.appspot.com    

Repeat as desired.  Change, deploy, commit.

    $ git commit -a -m "oops, fix something"   


Once everything looks good we want to submit a pull request.

### Submit a pull request.


Deploy your version to the endpoints branch with the following command:

    $ gcloud app deploy --no-promote --version issue216 app.yaml

In the output from deploying to the endpoints branch, make note of the 'target url', because you will need this when you submit your pull request.    



Push changes to github server.

Currently on branch issue216.
'''
    $ git status
    On branch issue216
    nothing to commit, working tree clean

    $ git push origin/issue216
'''
