## Download data from production

This appears to work but I can't do anything useful with the file when I open it with sqlite3.  Perhaps I don't know what I'm doing.

    ~/testdata$ appcfg.py download_data --url=http://rebuildingtogethercaptain-hrd.appspot.com/_ah/remote_api --filename=testdata/my_data.sql3
    09:49 AM Downloading data records.
    [INFO    ] Logging to bulkloader-log-20170326.094912
    ...
    [INFO     2017-03-26 10:11:35,901 bulkloader.py] Have 22042 entities, 0 previously transferred
    [INFO     2017-03-26 10:11:35,901 bulkloader.py] 22042 entities (18040676 bytes) transferred in 1343.5 seconds

