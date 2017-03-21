

## run the dev server

Point it at the API module's YAML file.

    $ dev_appserver.py api.yaml 


## visit the local server

    http://localhost:8080/_ah/api/roomApi/v1/program_list

try curl

    $ curl http://localhost:8080/_ah/api/roomApi/v1/program_list

## use API Explorer

Visit the page http://localhost:8080/_ah/api/explorer

redirects me to 
https://apis-explorer.appspot.com/apis-explorer/?base=http%3A%2F%2Flocalhost%3A8080%2F_ah%2Fapi#p/
with a mixed-content warning and banner

Run an unsafe browser that will trust the origin

This hint comes from the [Endpoints FAQ](https://developers.google.com/explorer-help/#hitting_local_api)

    $ /Applications/Google\ Chrome.app/Contents/MacOS/Google\ Chrome --user-data-dir=test --unsafely-treat-insecure-origin-as-secure=http://localhost:8080
