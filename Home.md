Welcome to the rebuildingtogethercaptain wiki!
``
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

To assist in converting from the old style where there is a single hourly_rate, if the activity date is before any value in hourly_rate_after_date then the old hourly_rate is used. 

Add mileage_rate_after_date, similarly.



