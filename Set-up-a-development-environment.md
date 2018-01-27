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
~/rebuildingtogethercaptain$ virtualenv virtualenv
New python executable in /home/babybunny/rebuildingtogethercaptain/virtualenv/bin/python
Installing setuptools, pip, wheel...done.
~/rebuildingtogethercaptain$ cat > virtualenv/lib/python2.7/site-packages/google-sdk.pth
/google/google-cloud-sdk/platform/google_appengine
~/rebuildingtogethercaptain$ . virtualenv/bin/activate.sh
~/rebuildingtogethercaptain$ pip install -r requirements.txt
```

Set up browser application's JavaScript and CSS dependencies.
```
~/rebuildingtogethercaptain$ npm install
~/rebuildingtogethercaptain$ npm run-script grunt
```

Run the dev server!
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