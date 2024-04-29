# Grav CMS Table Importer plugin

Below are just some notes and other information that I didn't feel warranted being in the README. Apologies on the things being messy right now, just dumping some thoughts here for the moment.

## Common issues

### Attaching CSV/YAML files to a page

If you have tried to attach a file to a page you have probably gotten the "Unsupported file extension" error. To resolve this you need to add the to the list of supported file types in the Grav system menu.

Configuration -> Media -> Add Item _(you have to scroll to the bottom of the page)_ Don't forget to to save your changes.

### CSV Files

Add the these values to support attaching CSV files. 
|Field |Value
|:--- |:---
|File Extension |csv
|Type |file
|Thumb |media/thumb-csv.png
|Mime Type |text/csv
|Image options | <blank>

### YAML Files

Add the these values to support attaching YAML files. (extension yml) This may not be the official way of attaching yml files via the media manager but it works for the purposes of this plugin
|Field |Value
|:--- |:---
|File Extension |yml
|Type |file
|Thumb |media/thumb.png
|Mime Type |application/octet-stream
|Image options | <blank>
