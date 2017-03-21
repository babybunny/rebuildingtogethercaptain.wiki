

## run the dev server

Point it at the API module's YAML file.

    $ dev_appserver.py api.yaml 


## visit the local server

    http://localhost:8080/_ah/api/roomApi/v1/program_list

try curl

    $ curl http://localhost:8080/_ah/api/roomApi/v1/program_list

## use API Explorer

    $ /Applications/Google\ Chrome.app/Contents/MacOS/Google\ Chrome --user-data-dir=/tmp/foo --allow-running-insecure-content http://localhost:8080/_ah/api/explorer


## also see 

https://cloud.google.com/appengine/docs/standard/python/endpoints/test_deploy#running_and_testing_api_backends_locally

https://cloud.google.com/appengine/docs/standard/python/endpoints/consume_js#testing_a_javascript_client_against_a_local_development_server

https://cloud.google.com/endpoints/docs/frameworks/python/test-deploy