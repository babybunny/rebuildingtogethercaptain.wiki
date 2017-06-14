## Set up

Install several unit test framework packages for Python.

```pip install unittest2 nose2 nose2-gae WebTest```

[unittest2](https://pypi.python.org/pypi/unittest2), the core Python unit test module. 

[nose2](http://nose2.readthedocs.io/en/latest/index.html) is a test runner that finds your tests and runs them.  It supports plugins. 

[nose2-gae](https://github.com/udacity/nose2-gae) is a `nose2` plugin which sets up App Engine testbed so you can use simulations of services like datastore instead of the real thing. The [previous version, nose-gae](https://github.com/Trii/NoseGAE#configuring-the-testbed) has better docs.

[WebTest](http://docs.pylonsproject.org/projects/webtest/en/latest/webtest.html) is for functional testing of a WSGI app like our server apps.  It can execute a WSGI handler without running a server and issuing a real HTTP request.

## Running tests

From the project's root dir, run `nose2`.  It will find tests and run them. 

```
$ nose2
..
----------------------------------------------------------------------
Ran 2 tests in 0.968s

OK
```

Configure it by editing the `nose2.cfg` file.  You may have to tell it where to find the `google_appengine` library.

## Writing tests

There is a dir named `test` which is separate from the app with the idea that these test files don't need to be deployed to App Engine.  Create test files in there.


