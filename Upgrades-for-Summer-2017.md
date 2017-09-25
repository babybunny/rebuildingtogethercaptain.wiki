
_Note: This is of historical interest only, it doesn't describe the current state of the application._

## The Situation

The original architecture of ROOMS is a Django application running on Google App Engine, with some isolated client-side Javascript features. App Engine is a basically maintenance-free and I've spent only about one hour per year on operations (backups, reading notices), which is fantastic. One of the notices said that the python2.7 runtime is deprecated and will be disabled in May 2017 which leads to a cascading series of required changes to the architecture.

ROOMS itself is working fairly well for RTP, and the development workflow is good based on github issue tracking and version control. Missing a good system for unit and functional tests. The data import system is OK. The layout of the datastore could be improved, it's too slow for large lists. The user interface is adequate. 

### Future directions

Ultimately we'd like to have ROOMS in use by more chapters of Rebuilding Together. We'd like to be able to support a mobile app, too. We'd like to integrate with systems for inventory management and captain/volunteer management. 

## Original architecture (September 2009?)

App Engine because it provides a ton of useful stuff for running a low-touch system
   * maintenance-free web serving and database
   * integrated with Google Accounts for sign-in (don't have to maintain user passwords)
   * facilities for bulk upload and download of data
   * admin consoles for database, logging, version control ...

Django is a popular web application framework which speeds development by providing solutions to several common problems:
   * data models for objects in code
   * templates for HMTL pages
   * HTML forms with server-side validation
   * URL routing and resolving
   * common HTTP request/response utilities

I used a couple extra libraries to glue things together:
   * `appengine_django` library for binding App Engine datastore models to Django models
   * Guido's `djangoforms` module as a super fast way to create HTML forms based on the models

Django also has a few features that we don't use like the admin app, automatic ORM to common SQL databases, authentication, internationalization, some security features.

The frontend has a few isolated dynamic features implemented in Javascript, using jQuery and JQuery-UI libraries. There is no Javascript web app framework and most of the pages are static HTML.

## Python 2.5 deprecation

In 2013, Google [announced](http://googleappengine.blogspot.com/2013/03/python-25-thanks-for-good-times.html) that the Python 2.5 runtime was deprecated.  Four years later, they are serious about turning it off.  The supported version of Python is 2.7. This means a bunch of ancient things need to be upgraded - [full list](https://cloud.google.com/appengine/docs/standard/python/python25/diff27).

The main problem is that `djangoforms` goes away. Without that there is little use to Django.

Also, it's time to move forward in technology by about 8 years since the original architecture was defined. The choices I would if starting from scratch today:
   * a better datastore interface (ndb)
   * a better web application interface (WSGI)
   * modern web applications tend to use a Javascript framework which talks to a server API
   * use OAuth for authentication
   * use jinja2 templates instead of Django templates
   * use webapp2 instead of Django routing and HTTP handling

The main gap is the binding between data objects and HTML forms. The modern technique is to use a Javascript app that can react quickly to user inputs and a REST API to deliver data back and forth between the server and the browser. We'll get there.

## Re-architecture plan

### Phase 0 - get onto python2.7 runtime

Eliminate `djangoforms`. Re-write datastore models from `db` to `ndb` interface. Create test data as we go. 

Browser-side forms for editing data. Implement models and views in Backbone.js. A library like Backform.js for forms.

Implement a REST API to serve data objects to the browser, using Google Protocol RPC (like Google Cloud Endpoints for example).

Convert from Django URL routing to webapp2 routes. Convert from Django HTTP handling to webapp2. Convert to jinja2 templates. Drop Django.

Use gcloud to deploy instead of the old App Engine Launcher.

### Phase 1 - simplify

Scan for unused features and drop them. I have the feeling that Scoreboard and email updates are not used. Look at logs.

### Phase 2 - modernize

Implement OAuth for authentication. We don't want to have two auth mechanisms at the same time because people will get into weird states like being signed in with different accounts or getting signed out of only one. Maybe we can avoid OAuth if we don't use Endpoints.

Search would be very helpful.

Re-architect the datastore with proper keys and ancestors (program should be a root ancestor). Enforce unique fields and clean up broken records.

### Phase 3 - integrate inventory management

Backend API integrations with inventory management system. 

### Phase 4 - web application

Upgrade interface to make objects editable in-place. Make application more responsive by pushing more functionality to the browser.





