Welcome to the rebuildingtogethercaptain wiki!

## Editing StaffPosition data manually

To add new staff position:
example [issue 223](https://github.com/babybunny/rebuildingtogethercaptain/issues/223)

1) go to the backend console: https://console.developers.google.com/home/dashboard?project=rebuildingtogethercaptain-hrd

2) go to the Datastore page
https://console.developers.google.com/datastore/entities/query?project=rebuildingtogethercaptain-hrd&ns=&kind=StaffPosition&queryType=kind

3) Create Entity

under Properties
Add position_name
* A string 
* Indexed
* Example value: `2015 Outreach Coordinator`

Add hourly_rate_after_date
* Type is Array 
* Not Indexed
* The value is structured like this:
```
{
  "values": [
    {
      "stringValue": "2016-01-01 10.0"
    },
    {
      "stringValue": "2017-01-01 20.0"
    }
  ]
}
```

The part you fill in is the "2017-01-01 20.0" bit - leave the rest alone. 
You're creating space-separated pairs of date and rate, to support                                         
rates that change over time. The scheme here is to list the effective date of rate changes,        
along with the new rate.  The date must be in YYYY-MM-DD format and the rate is a number.

To assist in converting from the old style where there is a single hourly_rate, if the activity date is before any value in hourly_rate_after_date then the old hourly_rate is used.  Similar for mileage_rate.

Add mileage_rate_after_date, similarly.

There is a test StaffPosition that you can play with - it's called
`Test rate-by-date` and [here](http://issue238.rebuildingtogethercaptain.appspot.com/room/stafftime/list/5302581018492928/) is an example where it's used in a StaffTime.

## Datastore backup
### Create a backup
Go to the [console](https://console.cloud.google.com/datastore/settings?project=rebuildingtogethercaptain-hrd).  Go to `Datastore`, then `Admin`, then `Open Datastore Admin`.

Select all entity types.  Select Cloud Storage as the destination.
The bucket name is rebuildingtogethercaptain_datastore_backups
Tell it to go and it will take a few minutes.