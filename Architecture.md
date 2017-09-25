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

