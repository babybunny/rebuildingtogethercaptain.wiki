The remote API is a way to access the App Engine runtime from a remote client, like your workstation. It's useful for doing one-off tasks like changing a few datastore entities or uploading data. You can connect to the production app, or to your development server.

See the [documentation](https://cloud.google.com/appengine/docs/standard/python/tools/remoteapi).

## Set up

Create application-default credentials on your workstation. These are used to identify you to the remote API.

```
bash$ gcloud auth application-default login

Credentials saved to file: [/Users/babybunny/.config/gcloud/application_default_credentials.json]

These credentials will be used by any library that requests
Application Default Credentials.
```

Find the location of the `remote_api_shell.py` file in your Google App Engine SDK.  Mine is at:

`/Users/babybunny/google-cloud-sdk/platform/google_appengine/remote_api_shell.py`

## Ad-hoc session

Here we use `rebuildingtogethercaptain-hrd.appspot.com` as the server name, so we're using production.

Connect to your local development server using `localhost:8082` or whatever you have set up as the API port.

```
bash-3.2$ python /Users/babybunny/google-cloud-sdk/platform/google_appengine/remote_api_shell.py --secure -s rebuildingtogethercaptain-hrd.appspot.com
App Engine remote_api shell
Python 2.7.9 (v2.7.9:648dcafa7e5f, Dec 10 2014, 10:10:46) 
[GCC 4.2.1 (Apple Inc. build 5666) (dot 3)]
The db, ndb, users, urlfetch, and memcache modules are imported.
s~rebuildingtogethercaptain-hrd>
s~rebuildingtogethercaptain-hrd> ndb.Query().fetch(10, keys_only=True)
[Key('Captain', 1682230), Key('Captain', 1682231), Key('Captain', 1682232), Key('Captain', 1682233), Key('Captain', 1682234), Key('Captain', 1682235), Key('Captain', 1682236), Key('Captain', 1682237), Key('Captain', 1682238), Key('Captain', 1682239)]
```

At this point you can `import` at the prompt and run codes from imported modules.

```
s~rebuildingtogethercaptain-hrd> from room import ndb_models
s~rebuildingtogethercaptain-hrd> q = ndb_models.Order.query(ndb_models.Order.state == 'Submitted')
s~rebuildingtogethercaptain-hrd> a = q.fetch()
s~rebuildingtogethercaptain-hrd> len(a)
8
s~rebuildingtogethercaptain-hrd> for o in a:
...   o.state='Received'
...   o.put()
```

See `import_csv.py` as an example of creating methods that are intended to be invoked from remote API.