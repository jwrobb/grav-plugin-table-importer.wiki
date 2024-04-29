Where do we want to take the project? Will include 

## Version 3.0
1. Rewrite of the HTML output logic to use either a lib or OO methodology rather than string concatenation
2. Support Excel files?

## Version 2.3 - DONE!
1. Get acquainted with the code base and building Grav plugins
2. Update the League CSV library to latest, doesn't currently work with PHP 8
3. Add information about adding unsupported file types to the pages in Grav config
4. Update the plugin to follow current Grav plugin standards

## Bug fixes
* Pulling files from the usr/data directory
* Unsure if people are still encountering [this issue](https://github.com/Perlkonig/grav-plugin-table-importer/issues/20), I was not able to repro
* shortcode interpretation of not needing the "file" in the brackets


## Ideation
Just some thoughts on where we might take this plugin, just brain dumping, not all are great ideas
* Use the League CSV XML Converter classes to generate and output the tables
* Default tables styles
   * Just a few basic options for those that don't want/need special styling
* Support inline styles?
   * Might pair nice with overriding some of the default styling?
* Tighter integration with jQuery datatables
   * Currently doesn't play nice with the datatables plugin
   * https://github.com/finanalyst/grav-plugin-datatables
   * There are a bunch of other table plugins we could explore tighter integration with
* Sticky headers/footer rows
* Custom attribute/value pairs
   * e.g.
      * attr=data-cell attrval=name <-- Same name/value pair for all cells
      * attr=data-cell attrval=name|age|height <-- Iterate through values
* Custom style block for the table
* Support pulling the data file from a place that cannot be accessed by the browser
   * I think the user/data directory does this, but getting the file in there isn't straightforward
* ~~Upgrade to latest version of the League CSV library, current ver incompatible with PHP 8~~
* Loading files from HTTP endpoints
  * This will have security and performance implications
  