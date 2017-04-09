## The Situation

The original architecture of ROOMS is a Django application running on Google App Engine, with some isolated client-side Javascript features. App Engine is a basically maintenance-free and I've spent only about one hour per year on operations (backups, reading notices), which is fantastic. One of the notices said that the python2.7 runtime is deprecated and will be disabled in May 2017 which leads to a cascading series of required changes to the architecture.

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
