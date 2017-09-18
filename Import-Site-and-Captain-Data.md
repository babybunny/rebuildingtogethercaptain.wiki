We do this annually for NRD and can do it for other programs as well. 

## Create spreadsheet with data

Make a Google Sheet like [this one from 2017](https://docs.google.com/spreadsheets/d/1TdLchjV8R3W854PaMzZxUCg8e1nFWbOeNwLeHV27MEE/edit#gid=1639560618).  Cari has a way to export it from Salesforce using a report entitled "ROOMS Site Info."  That report needs to be exported from Salesforce, then cleaned a bit first by transferring all the Organization name info to the same column as the Applicant Name info, and putting the Applicant name for the organization in parenthesis --> (Contact: ______).  

It's important that the column headings have the same values - a program will look for these later.  The order of the columns is not important. 

Remember to add two more field columns - "Announcement Subject" & "Announcement Body" - and the desired text for those fields. 

## Download data from the spreadsheet

Download to a workstation from Google Sheets, use the `File` menu, then `Download as`, then `Comma-separated values (csv, current sheet)`. Download each sheet separately.  

Then, on my workstation, I move them from the download area to some area near my code, but not in the git workspace.

```
$ mv ~/Downloads/NRD\ 2017\ upload\ ROOMS\ site\ info\ from\ Salesforce\ -\ 2017\ captain\ data.csv ../ROOMS_NRD2017_Captains.csv
```

## Use import_csv.py within the remote API shell

See the [Remote Api](Remote-API) wiki page for how to get into the shell.

```
s~rebuildingtogethercaptain-hrd> import import_csv
```

You may have to fiddle with the PYTHONPATH environment variable or do something like

```
s~rebuildingtogethercaptain-hrd> import sys; sys.path.append('.')
```

Use the functions `import_sites` and `import_captains` to perform the import.  Point them at the location of the CSV files.  Do `import_sites` first because the Captain data has links to the Sites.

```
s~rebuildingtogethercaptain-hrd> import_csv.import_sites("../ROOMS_NRD2017_Sites.csv")
[some output]
s~rebuildingtogethercaptain-hrd> import_csv.import_captains("../ROOMS_NRD2017_Captains.csv")
[more output]
```

If you encounter an error, you may need to edit `import_csv.py` and reload:
```
s~rebuildingtogethercaptain-hrd> reload(import_csv)
<module 'import_csv' from '/Users/babybunny/rebuildingtogethercaptain-hrd/default/import_csv.py'>
```

It's safe to run the imports multiple times because they will skip over records that have already been imported.

