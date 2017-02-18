If ROOMS is giving a code error (like [this example](https://github.com/babybunny/rebuildingtogethercaptain/issues/240)) then there may be a bug in the serving version. We can fix the bug eventually, but the first priority is to get ROOMS working again as quickly as possible. Our best technique is to "roll back" to an earlier version, presuming that the bug was introduced in the serving version.

Go to the [App Engine console, versions page](https://console.cloud.google.com/appengine/versions?project=rebuildingtogethercaptain-hrd&serviceId=default). 

There will be one version with `Traffic Allocation` at 100%. This is the serving version. The other versions are standing by and you can migrate traffic to one of them.  Look in the `Deployed` column to find a version that's relatively recent. 

You can test any version by going to ROOMS and adding the version name to the hostname in the URL.  

If the serving version is called 'issue248' then you're using that version if you go to

`http://issue248.rebuildingtogethercaptain.appspot.com/room/staff_home`

or the default ROOMS location

`http://rebuildingtogethercaptain.appspot.com/room/staff_home`

and you can test version `issue246` at 

`http://issue246.rebuildingtogethercaptain.appspot.com/room/staff_home`

Try to reproduce the bug in a few recent versions if necessary. Once you've found a version that doesn't have the bug, migrate traffic to it. Check the corresponding box on the left and click `Migrate Traffic` on the top. After a few moments it will become the serving version.

Keep in mind the rolling back to a previous version might bring back other bugs that were recently fixed. We have a convention of naming our versions after the issues that were solved, so you can also look at the [issues page](https://github.com/babybunny/rebuildingtogethercaptain/issues) to get a sense of what was going on with each version. Be aware that issue numbers don't necessarily reflect the order that the issues were solved or the order that the versions were deployed.
