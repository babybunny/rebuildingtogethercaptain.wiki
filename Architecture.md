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
 
"Model" - the form of an object stored in the datastore.  The definitions are in `ndb_models.py`.   