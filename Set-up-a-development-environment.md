Here are the steps I use to set up a new development environment. 

## Cloud Shell

Set up git local.
```
~$ git clone https://github.com/babybunny/rebuildingtogethercaptain
~$ cd rebuildingtogethercaptain
~/rebuildingtogethercaptain$ git fetch 
~/rebuildingtogethercaptain$ git checkout service
~/rebuildingtogethercaptain$ git pull
```

Set up virtualenv
```
~/rebuildingtogethercaptain$ $ virtualenv virtualenv
New python executable in /home/babybunny/rebuildingtogethercaptain/virtualenv/bin/python
Installing setuptools, pip, wheel...done.
~/rebuildingtogethercaptain$ $ cat > virtualenv/lib/python2.7/site-packages/google-sdk.pth
/google/google-cloud-sdk/platform/google_appengine
~/rebuildingtogethercaptain$ $ pip install unittest2 nose2 nose2-gae WebTest
```

Set up browser application's JavaScript and CSS dependencies.
```
~/rebuildingtogethercaptain$ npm install
~/rebuildingtogethercaptain$ npm run-script grunt
```

Hack the cloud SDK so it can find `six` module.  Do this wherever your SDK is installed.

```
~/rebuildingtogethercaptain$ cd /google/google-cloud-sdk/platform/google_appengine/lib/
/google/google-cloud-sdk/platform/google_appengine/lib$ sudo ln -s six six-1.9.0
```

Run the sev server!
```
~/rebuildingtogethercaptain$ dev_server.sh
```

Set up .gitignore 
```
cat > ~/.config/git/ignore
*~
#*#
*.pyc
```