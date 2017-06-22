****Instructions for using the Google App Engine development server with ROOMS. 

## service branch

Set up your PYTHONPATH.

```
# Mac OS
export PYTHONPATH="/Users/babybunny/google-cloud-sdk/platform/google_appengine" 

# Cloud shell
export PYTHONPATH="/google/google-cloud-sdk/platform/google_appengine" 
```


This helpful script starts the dev_appserver on port 8080 (which is cloud-shell friendly) and puts some test data in it.  The test data is from `test/test_models.py`. Log in with one of the email addresses from a Staff or Captain record in test_models.

```
$ ./dev_server.sh
INFO     2017-06-22 23:19:30,639 devappserver2.py:116] Skipping SDK update check.
INFO     2017-06-22 23:19:30,688 api_server.py:297] Starting API server at: http://0.0.0.0:8082
INFO     2017-06-22 23:19:30,742 dispatcher.py:209] Starting module "default" running at: http://0.0.0.0:8080
INFO     2017-06-22 23:19:30,745 admin_server.py:116] Starting admin server at: http://0.0.0.0:8081
localhost:8082
ERROR    2017-06-22 23:19:36,041 api_server.py:181] Received a request without request_id: service_name: "datastore_v3"
method: "RunQuery"
request: "\n!dev~rebuildingtogethercaptain-hrd\200\001\n\250\001\001\270\001\n"
ERROR    2017-06-22 23:19:36,253 api_server.py:181] Received a request without request_id: service_name: "datastore_v3"
method: "Put"
```

http://localhost:8080/ should serve the welcome page.


## endpoints branch

This applies to the endpoints branch.  The master branch doesn't work with `dev_appserver.py` because it relies on python2.5 runtime, which is deprecated.  Which is why we need to re-write the application to python2.7 runtime.

This is pretty normal. See docs [Using the Local Development Server](https://cloud.google.com/appengine/docs/standard/python/tools/using-local-server).  

## Starting the dev server

The command below starts the dev server with an empty datastore on some rarely-used ports.  We use 9084 because it's configured in the API credentials.  If you change it you'll get an `invalid origin` error.

```
$ dev_appserver.py --clear_datastore=yes --port 9084 --admin_port 9085 --api_port 9086 app.yaml 
INFO     2017-04-05 05:19:48,685 devappserver2.py:764] Skipping SDK update check.
INFO     2017-04-05 05:19:48,757 api_server.py:268] Starting API server at: http://localhost:9086
INFO     2017-04-05 05:19:48,768 dispatcher.py:199] Starting module "website" running at: http://localhost:9084
INFO     2017-04-05 05:19:48,773 admin_server.py:116] Starting admin server at: http://localhost:9085
WARNING  2017-04-05 05:19:48,774 devappserver2.py:836] No default module found. Ignoring.
```

Visit the main page at http://localhost:9084/

If you are logged in to your Google Account you should see your email address.

### Becoming a captain or staff

The ROOMS sign-in mechanism is implemented with OAuth, which works with the browser. The prod server can also talk OAuth to get the identity of the signed-in user.  But the dev server just uses a fake OAuth, so it has a separate idea of who's signed in. You can fake out the dev server by editing app.yaml and setting the `ROOMS_DEV_SIGNIN_EMAIL` environment variable to the email you'd like to become.  Look in `test_models.py` to see the emails for the Staff and Captain records that are part of the test data.

## Adding test data

The dev server runs on a workstation and doesn't have the data from the production app.  So we put some example data into it so we can test changes in dev before we deploy them to production.

###  Try visiting one of the ROOMS API endpoints

If on a workstation, use `http://localhost:9084`.  

If on Cloud Shell, use the web preview feature and it will give you a URL like `https://9084-dot-2229090-dot-devshell.appspot.com/`

Add an API path like `_ah/api/roomApi/v1/program_list` to get something like

`https://9084-dot-2229090-dot-devshell.appspot.com/_ah/api/roomApi/v1/program_list`

or 

`http://localhost:9084/_ah/api/roomApi/v1/program_list`

It should give you an empty response because there is not data in there yet. Not an error, but an empty JSON object like `{}`.


### Connect remote API shell

The remote_api_shell.py file is in the same directory as `appcfg.py`.  You may be able to find it with something like `ls $(dirname $(which appcfg.py))`.

```
/google/google-cloud-sdk/platform/google_appengine/remote_api_shell.py -s localhost:9086
```

Hit ENTER a couple times to get past the Email: and Password: prompts.  On the dev server you don't need to log in to use the AppEngine API. It should give you a prompt like `dev~rebuildingtogethercaptain-hrd>`

## Create some models

Import the `test_models` module and use its `CreateAll()` method to create some models and put them to the dev server's datastore.

```
dev~rebuildingtogethercaptain-hrd> import test_models
dev~rebuildingtogethercaptain-hrd> test_models.CreateAll()
```

## Try the ROOMS API endpoint again.

Now you should see some data in the result of URL you tried earlier. For example:

`https://9084-dot-2229090-dot-devshell.appspot.com/_ah/api/roomApi/v1/program_list`

Returns

```
{
 "program": [
  {
   "name": "TEST", 
   "year": "2011"
  }
 ]
}
```

Or try getting the data from the command line:

    $ curl http://localhost:9084/_ah/api/roomApi/v1/program_list

## use API Explorer with dev server on localhost

This is tricky because you have to start up Chrome in a special way that allows it to by pass normal security features.  Close this Chrome when you're done and don't use it for any other sites. 

    $ /Applications/Google\ Chrome.app/Contents/MacOS/Google\ Chrome --user-data-dir=/tmp/foo --allow-running-insecure-content http://localhost:9084/_ah/api/explorer


## use the local admin server to inspect the datastore

The admin server is at http://localhost:9085/


## also see 

https://cloud.google.com/appengine/docs/standard/python/endpoints/test_deploy#running_and_testing_api_backends_locally

https://cloud.google.com/appengine/docs/standard/python/endpoints/consume_js#testing_a_javascript_client_against_a_local_development_server

https://cloud.google.com/endpoints/docs/frameworks/python/test-deploy

## in progress

A `dev_utilities.py` module to connect to the dev appserver and insert the test models in a single step. 

Set PYTHONPATH environment variable first, per instructions at https://cloud.google.com/appengine/docs/standard/python/tools/remoteapi

For me, I added this to my `.bash_profile`: 
```
export PYTHONPATH="/Users/babybunny/google-cloud-sdk/platform/google_appengine" 
```


Then run it like this 

```python dev_utilities.py```.