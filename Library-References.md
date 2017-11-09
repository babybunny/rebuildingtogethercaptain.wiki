Links to reference material useful for understanding the libraries used to build ROOMS.

## Server App

### Google App Engine Standard
Python2.7 runtime

### NDB 
Interface to App Engine's datastore.

[DB to NDB guide](https://cloud.google.com/appengine/docs/standard/python/ndb/db_to_ndb)

### API framework

The API is implemented using Google Protocol RPC to define the messages and service methods. 

[Google Protocol RPC library overview](https://cloud.google.com/appengine/docs/standard/python/tools/protorpc/)

[WSGI service in App Engine](https://cloud.google.com/appengine/docs/standard/python/tools/protorpc/wsgi)

### webapp2 
Lightweight WSGI web application toolkit
http://webapp2.readthedocs.io/en/latest/index.html

### jinja2 
Server-side template engine
http://jinja.pocoo.org/docs/2.9/templates/#

## Browser App

### Backbone.js
Lightweight Javascript MVC primitives
http://backbonejs.org/

### forms
Backform is a small library which implements HTML forms bound to Backbone models.
https://amiliaapp.github.io/backform/

### Underscore.js
Minimalist Javascript utility library

### require.js  
Javascript module loader
http://requirejs.org/docs/api.html

[Example Backbone app using requirejs](https://github.com/tastejs/todomvc/tree/gh-pages/examples/backbone_require)

## Unit testing

### Python

[nose2](http://nose2.readthedocs.io/en/latest/configuration.html) is the unit test framework. 

[nose2-gae](https://github.com/udacity/nose2-gae) is a nose2 plugin which allows tests to run within the [App Engine test environment](https://cloud.google.com/appengine/docs/standard/python/tools/localunittesting).

### Javascript

There are a few tests using mocha and chai.  There is a development server stub which just serves static files from appropriate dirs.



