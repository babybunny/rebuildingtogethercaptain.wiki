# Automated tests

We set up CircleCI to run all the tests every time a branch is pushed to github.  Luke can see the status at:

https://circleci.com/gh/babybunny/rebuildingtogethercaptain

... but you may need to log in to Circleci.com and follow the project, too.

# Manually running tests

## Set up

A recent page for simple dev setup can be found at: https://github.com/babybunny/rebuildingtogethercaptain/blob/service/README.md

Create a `virtualenv` for local packages.  You want to install the test packages somewhere local, outside the system tree.  This will mean they are reliable and your tests won't break because of unrelated changes to your system's python environment.

```
~/rebuildingtogethercaptain$ virtualenv --system-site-packages ./virtualenv
~/rebuildingtogethercaptain$ source virtualenv/bin/activate
```

Install several unit test framework packages for Python.

```pip install unittest2 nose2 nose2-gae WebTest```

[unittest2](https://pypi.python.org/pypi/unittest2), the core Python unit test module. 

[nose2](http://nose2.readthedocs.io/en/latest/index.html) is a test runner that finds your tests and runs them.  It supports plugins. 

[nose2-gae](https://github.com/udacity/nose2-gae) is a `nose2` plugin which sets up App Engine testbed so you can use simulations of services like datastore instead of the real thing. The [previous version, nose-gae](https://github.com/Trii/NoseGAE#configuring-the-testbed) has better docs.

[WebTest](http://docs.pylonsproject.org/projects/webtest/en/latest/webtest.html) is for functional testing of a WSGI app like our server apps.  It can execute a WSGI handler without running a server and issuing a real HTTP request.

### Create config

Put a nose2.cfg file in the root of your working area.  This file is system-specific so it's not part of the repo.

Here's a sample nose2.cfg file.  Be sure to fix the path to the SDK (lib-root in the nose2-gae section).

```
[unittest]
code-directories = .
plugins = nose2gae
          nose2.plugins.mp

[nose2-gae]
always-on = True
application = gae
lib-root = ../../google-cloud-sdk/platform/google_appengine/
skip-image-stub = True
without-sandbox = True
testbed-env = ROOMS_DEV_SIGNIN_EMAIL="rebuildingtogether.nobody@gmail.com"

[coverage]
coverage-report = term-missing

[multiprocess]
processes = 2
```

## Running tests

First, whenever you create a new login shell you'll need to activate your virtualenv (see above).

```
~/rebuildingtogethercaptain$ source virtualenv/bin/activate
```

To run tests, from the project's root dir, run `nose2`.  It will find tests and run them. Do this during development and before a commit.

```
$ nose2
..
----------------------------------------------------------------------
Ran 2 tests in 0.968s

OK
```

To run a single test module or single test, specify it as a python object.  See [Using nose2 docs](https://nose2.readthedocs.io/en/latest/usage.html) for more. 
```
$ nose2 test.test_captain
.
----------------------------------------------------------------------
Ran 1 test in 5.974s

OK
```

Configure it by editing the `nose2.cfg` file.  You may have to tell it where to find the `google_appengine` library.

## Writing tests

There is a dir named `test` which is separate from the app with the idea that these test files don't need to be deployed to App Engine.  Create test files in there.  Read the docs on `unittest2` and `WebTest` for more detail.

## Coverage

Test coverage is a measurement of the number of lines of code that are exercised by tests.  It gives a sense of what code is not tested.  

To get a coverage report, install the modules:

```pip install coverage cov-core```

Then run nose2 like this:

```
ash-3.2$ nose2 -v --with-coverage
testHelp (default.test.test_app.WelcomeTest) ... ok
testRoot (default.test.test_app.WelcomeTest) ... ok
testRootXHeader (default.test.test_app.WelcomeTest) ... ok
testRootXHeaderStaff (default.test.test_app.WelcomeTest) ... ok
testOrder (default.test.test_ndb_models.OrderTest) ... ok
testOrderUnicode (default.test.test_ndb_models.OrderTest) ... ok
testCreate (default.test_models.ModelsTest) ... ok

----------------------------------------------------------------------
Ran 7 tests in 3.766s

OK
---------- coverage: platform darwin, python 2.7.9-final-0 -----------
Name                      Stmts   Miss  Cover
---------------------------------------------
__init__.py                   0      0   100%
dev_utilities.py             23     23     0%
import_csv.py               102    102     0%
main.py                      27      1    96%
more_transform.py            15     15     0%
rest/__init__.py           1405   1405     0%
room/__init__.py              0      0   100%
room/captain.py              26     21    19%
room/common.py              123     67    46%
room/ndb_models.py          624    194    69%
room/order.py               416    416     0%
room/scoreboard.py           69     69     0%
room/staff.py               113     64    43%
room/urls.py                  5      5     0%
room/views.py               639    639     0%
room/wsgi_service.py        178    178     0%
test/__init__.py              0      0   100%
test/test_app.py             26      0   100%
test/test_models.py          37      5    86%
test/test_ndb_models.py      18      0   100%
test_models.py               45      0   100%
---------------------------------------------
TOTAL                      3891   3204    18%
```

## Profiling

To see what's taking so long, use the profiler. 

```
luke-stones-macbook-pro:default babybunny$ nose2 --plugin nose2.plugins.prof -P test.test_wsgi_service.CustomApiTest &> /tmp/testprof
luke-stones-macbook-pro:default babybunny$ less /tmp/testprof
```