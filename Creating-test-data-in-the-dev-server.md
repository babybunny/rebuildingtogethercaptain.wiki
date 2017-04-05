This applies to the endpoints branch.

The dev server runs on a workstation and doesn't have the data from the production app.  So we put some example data into it so we can test changes in dev before we deploy them to production.
 
This is only documented for the API module, not the main app.  It should work on the main app, too, but I haven't tried it.

## Start dev server

This is pretty normal. See docs [Using the Local Development Server](https://cloud.google.com/appengine/docs/standard/python/tools/using-local-server).  

Point it `at api.yaml` so it will start the ROOMS API module.

    dev_appserver.py --clear_datastore=yes --port=8080 api.yaml

It will print a bunch of stuff. Look for the line where it says "API server", you'll need that later. This is referring to App Engine's internal API server, not the ROOMS API module, don't be confused. 

```
INFO     2017-03-27 03:17:16,334 api_server.py:268] Starting **API server at: http://0.0.0.0:46316**
INFO     2017-03-27 03:17:16,343 dispatcher.py:199] Starting module "api" running at: http://0.0.0.0:8080
INFO     2017-03-27 03:17:16,344 admin_server.py:116] Starting admin server at: http://0.0.0.0:8000
```

## Try visiting one of the ROOMS API endpoints

If on a workstation, use `http://localhost:8080`.  

If on Cloud Shell, use the web preview feature and it will give you a URL like `https://8080-dot-2229090-dot-devshell.appspot.com/`

Add the path `_ah/api/roomApi/v1/program_list` to get something like

`https://8080-dot-2229090-dot-devshell.appspot.com/_ah/api/roomApi/v1/program_list`

or 

`http://localhost:8080/_ah/api/roomApi/v1/program_list`

It should give you an empty response because there is not data in there yet. Not an error, but an empty JSON object like `{}`.


## Connect remote API shell

The remote_api_shell.py file is in the same directory as `appcfg.py`.  You may be able to find it with something like `ls $(dirname $(which appcfg.py))`.

Run the remote API shell with the port that the API server started on.  In this case it's `46316`.

```
/google/google-cloud-sdk/platform/google_appengine/remote_api_shell.py -s localhost:46316
```

It should give you a prompt like `dev~rebuildingtogethercaptain-hrd>`

## Create some models

Import the `test_models` module and use its `CreateAll()` method to create some models and put them to the dev server's datastore.

```
dev~rebuildingtogethercaptain-hrd> import test_models
dev~rebuildingtogethercaptain-hrd> test_models.CreateAll()
```

## Try the ROOMS API endpoint again.

Now you should see some data in the result of URL you tried earlier. For example:

`https://8080-dot-2229090-dot-devshell.appspot.com/_ah/api/roomApi/v1/program_list`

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

