Where do we want to take the project? Just a place to jot down my ideas and thoughts. The release notes will be the official source of what is contained in each release. This is more of a running list of reminders and planning.

## Ver 4.x
1. Handle asymmetric data (i.e. empty table cells)
2. Refactor the process method so it's less monolithic. Create smaller, focused, and testable protected methods 
3. BUG FIX: Shortened form `[ti=mytable.yaml/]` works correctly now

## TODOs and Bug fixes
* Unsure if people are still encountering [this issue](https://github.com/Perlkonig/grav-plugin-table-importer/issues/20), I was not able to repro
* shortcode interpretation of not needing the "file" in the brackets

## Feature Ideation
Just some thoughts on where we might take this plugin, just brain dumping, not all are great ideas
* ~~Rewrite of the HTML output logic to use either a lib or OO methodology rather than string concatenation~~
* Support Excel files?
* Non-symmetrical data, spanned cells
* Default tables styles
   * Just a few basic options for those that don't want/need special styling
* Support inline styles?
   * Might pair nice with overriding some of the default styling?
* Tighter integration with jQuery datatables
   * Currently doesn't play nice with the datatables plugin
   * https://github.com/finanalyst/grav-plugin-datatables
   * There are a bunch of other table plugins we could explore tighter integration with
* Sticky headers/footer rows
   * Note: position: sticky && uniqid()
* Custom attribute/value pairs
   * e.g.
      * attr=data-cell attrval=name <-- Same name/value pair for all cells
      * attr=data-cell attrval=name|age|height <-- Iterate through values
* Custom style block for the table
* Support pulling the data file from a place that cannot be accessed by the browser
   * I think the user/data directory does this, but getting the file in there isn't straightforward
* ~~Upgrade to latest version of the League CSV library, current ver incompatible with PHP 8~~
* Loading files from HTTP endpoints
  * _This will have security and performance implications_  
* Changeable rendering logic table/div output
* Check and put add integration with the [TableSorter Plugin](https://github.com/Perlkonig/grav-plugin-tablesorter)

## Historical releases

### Version 3.1.0 ([release](https://github.com/jwrobb/grav-plugin-table-importer/releases/tag/v3.1.0))
1. [Issue-7](https://github.com/jwrobb/grav-plugin-table-importer/issues/7) - Corrected issue with header defaulted to enabled from previous 2.x release
2. Added plugin admin form elements for setting site-wide default
3. Added validation for csv parameters

### Version 3.0.1 ([release](https://github.com/jwrobb/grav-plugin-table-importer/releases/tag/v3.0.1))
1. [Issue-2](https://github.com/jwrobb/grav-plugin-table-importer/issues/2) - Raw parameter not disabling escaping in cells. 
2. Undocumented bug - Caption parameter not working correctly

### Version 3.0 ([release](https://github.com/jwrobb/grav-plugin-table-importer/releases/tag/v3.0.0))
1. Move to using DOM functions rather than string concatenation to build the HTML
2. Add footer parameter and output footer section in HTML
3. Use filter_var for boolean params

### Version 2.3 ([release](https://github.com/jwrobb/grav-plugin-table-importer/releases/tag/v2.3.0))
1. New maintainer, get acquainted with the code base and developing Grav plugins
1. Get the new endpoint listed in GPM
1. Update the League CSV library to latest, doesn't currently work with PHP 8
1. Add information about adding unsupported file types to the pages in Grav config