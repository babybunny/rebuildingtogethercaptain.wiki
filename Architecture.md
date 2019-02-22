At a high level, it's a Python app on Google App Engine, with a browser client using Backbone.js.

The big chunks of the App Engine app are:
* App Engine Datastore with all the data, models defined with ndb interface
* dynamically generated pages for displaying data in HTML and CSV formats, in simple webapp2 and jinja2
* API, defined with Google Protocol RPC and presented as a WSGI service passing JSON over HTTP
* static file server including images and the Javascript app
* a few manual actions done at http://console.cloud.google.com or via the remote_api module

There are a few kinds of pages:
* login page, no auth required
* Staff pages, view the data and do various tasks for RTP staff
* Captain pages, for volunteer captains to do various tasks like entering expenses 
* CSV exports
* a few very simple autocomplete APIs that are not part of the larger API

If you visit a page with a form for entering data, you get a minimal page from the server which loads the Javascript app, which then reads and writes object data using the API.

The request flow for a simple (read-only) page is:
* hostname of HTTP request is used to select App Engine module and version
* path from HTTP request is mapped to a handler in app.yaml
* most paths are handled by main.py's app which is a webapp2 WSGI app.  The routes are in main.py.
* many of the WSGI handlers are in staff.py, these are authenticated in a base class
* these tend to end with a call to common.Respond, this includes the server-side template name.
* the server-side template is rendered with Jinja

The flow is more complex for a form page:
* in the server-side template you'll see a script tag with a `data-main` that loads the app via `require.js`
* this invokes `routes.js` which will load the correct model and view JS class
* the view looks for a well-known DOM element and renders into it
* any data needed is fetched via an overridden Backbone.sync() method which makes the AJAX call compatible with the conventions of the protorpc-based APIs in *_api.py.

## Common data structures and terminology
 
"NDB Model" - the form of an object stored in the datastore. The definitions are in `ndb_models.py`. These are subclasses of `google.appengine.ext.ndb.Model` because we are storing in AppEngine's Datastore using the NDB interface. They often have helper methods for convenience or for implementation of datastore-specific stuff like managing datastore keys. Model is used throughout the server code, both in rendering HTML and in APIs. 
 
"Protorpc Message" - the form of an object passed over the APIs. The definitions are in `protorpc_messages.py` or other API files like `custom_api.py`.  These are subclasses of `protorpc.messages.Message` because we are using the [WSGI Service Library](https://cloud.google.com/appengine/docs/standard/python/tools/protorpc/wsgi) as the implementation of the API. These serialize to JSON for clients to consume.

"Backbone Model" - the form of an object in the client-side Backbone.js application. The definitions are in `gae/js/app/models/` and they don't have much detail because the form is based on the JSON returned by the API, as specified by the Protorpc Message.  This is where you can set client-side defaults for missing fields and do client-side validation. 



