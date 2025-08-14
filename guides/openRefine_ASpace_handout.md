# Tips and Tricks for using OpenRefine with ArchivesSpace

The following are some transformations and mini workflows that I have found helpful when using [OpenRefine](https://openrefine.org/) to clean up metadata for [ArchivesSpace](https://archivesspace.org/) resources. For the most part, I have worked with the Bulk AO Updater but I have also used OpenRefine to normalize data from existing sources before moving it into a Bulk Import AO template.

## Bulk Update Tips

### Project Creation

1. Uncheck the Enums sheet - you won't need these columns in the OpenRefine project. However, you might want to have it available to refer to when changing fields which use them.
2. Modify the project name at least slightly to help distinguish the final spreadsheet you export from the one you have downloaded. A good practice is to put the date in the name (in YYYYMMDD format)

### Project start

Star the first row (the one with "id", "lock_version", etc). Then facet by star and leave that facet in place until you are ready to export the revised data.

Starring this row (rather than removing it) lets you keep the column sub-headings which the spreadsheet needs to work. It also makes it easy to find any non-ASpace columns in the spreadsheet you export.

When doing any complicated or extensive changes to a column, it is a good idea to first ["Add column based on this column"](https://openrefine.org/docs/manual/columnediting#add-column-based-on-this-column), leave the value the same, and call the new column "Field-Old" or similar (ex "oldTitle" or "Title-Old"). This ensures that you can easily refer back to the original (messy) form of the data while working in OpenRefine.

### From OpenRefine to ASpace

Be sure to un-facet the starred row, and any other facets, before you export as Excel 2007+.

In the new Excel workbook, do the following:

- Copy the Enums sheet from the original bulk update spreadsheet to the new workbook.
- Rename the sheet with the revised data to "Updates" and make sure that it is the first sheet in the workbook.
- Highlight the first row of the Updates sheet and use conditional formatting to highlight blanks. This will help you catch any extra columns you added. Leaving them in will break the update process.

## GREL Basics

Most of the approaches described in this document involve using [GREL expressions](https://openrefine.org/docs/manual/expressions) to create one-time transformations of cell values. GREL stands for ["General Refine Expression Language"](https://openrefine.org/docs/manual/grel).

The basic syntax of a GREL function  is `value.function(argument/action)` where `value` is the contents of the cells of the column being transformed, `function` is the function you are using, and `argument/action` is how you want to implement the function. For example, you can replace `Archives Space` with `ArchivesSpace` using `value.replace("Archives Space","ArchivesSpace)`.

The two main ways to implement transformations are to [transform the values of a column](https://openrefine.org/docs/manual/cellediting#transform) or [add a number column based on the original column](https://openrefine.org/docs/manual/columnediting#add-column-based-on-this-column).

## Dates

OpenRefine offers a number of ways to clean up messy or incomplete Date fields and for finding Dates in Scope and Content Notes or Titles.

I recommend making the first transformation in a [new column based on the original column](https://openrefine.org/docs/manual/columnediting#add-column-based-on-this-column) and then [transforming](https://openrefine.org/docs/manual/cellediting#transform) the working column or adding another column as makes sense for your workflow. Not only does this preserve your original data, it makes it easier to move the final result into the `Date 1 - Begin` and `Date 1 - 1 End` columns, as you can simply transform them with `cells["Your New Column Name Here"].value`.

Note: trailing or leading whitespaces will break the `toDate()` function. Use the "trim whitespace" transformation before on your date columns.

### GREL only

Two key functions for working with Dates are: `toDate()` and `toString()`. Refer to the OpenRefine User Manual for the [list of formatting operators](https://openrefine.org/docs/manual/grelfunctions#date-functions).

You can use these operators in both the `toDate()` and `toString()` functions to tell OpenRefine how to parse the source date and how to format the output. ArchivesSpace requires dates in the Date Begin and Date End fields to be formatted as year-month-day (`yyyy-MM-dd`, `yyyy-MM`, or `yyyy`).

To change a single Date Expression written in a standard date format ("August 1, 2025" or "1 Aug 2025") to an ASpace-friendly date: `value.toDate().toString('yyyy-MM-dd')`.

For Date Expressions which are written "Month Year", for example "August 2025": `value.toDate('MMM yyyy').toString('yyyy-MM')`

To find date ranges, use the text filter on the Date Expression field (or whichever using) to find indicators such as dash, the words "to", "through", or "and". You may find it useful to run the transformation `value.replace("–","-").replace("—","-").replace("--","-")` which will convert all em- and en-dashes to a standard dash.

For date ranges written with two complete dates, for example "August 13, 2025 - August 14, 2025": split on the dash; pick which half of the array to use (either `[0]` for the first in the array or `[1]` for the second); trim to remove leading or trailing whitespace; run the date to string conversion.

- For the first date (Date Begin): `value.split("-")[0].trim().toDate().toString('yyyy-MM-dd')`
- For the second date (Date End)`value.split("-")[1].trim().toDate().toString('yyyy-MM-dd')`

### Complex GREL

For dates written as "August 13-14, 2025" you can get the dates through a more complex set of transformations. It requires multiple splits, working off of the dash, comma, and spaces in the phrase. You can do this in a series of transformations or, as shown below, one transformation using the [with() expression](https://openrefine.org/docs/manual/grel#withe1-variable-v-e2).

For **Date Begin** the `with()` transformation is: `with(cells["Date 1 - Expression"].value.split("-")[0] + ", " + cells["Date 1 - Expression"].value.split(" ")[-1],newdate,newdate.toDate('MMM dd, yyyy').toString('yyyy-MM-dd'))`

Broken down:

- Use `with(` to create a new string and then transform that string
- First we create the new string
  - Split the original value at the dash and take the first value in the array to get the start Month and Day: `cells["Date 1 - Expression"].value.split("-")[0]` which returns "August 13"
  - Add a comma and space to separate the Month-Day string with the Year: `+ ", " +` adds ", "
  - Get the year by splitting the original string on space and getting the last value: `cells["Date 1 - Expression"].value.split(" ")[-1]` which returns "2025"
  - End this part of the `with()` expression with a comma `,`
- Give a name to the value we created in the first part of this expression (everything before the comma). In this case, we're calling it `newdate`,
- Transform `newdate`, which has a value of "August 13, 2025" to an ArchivesSpace-compatible format: `newdate.toDate('MMM dd, yyyy').toString('yyyy-MM-dd')`
- Close the `with` expression with a final parentheses `)`

All in one for Date End: `with(cells["Date 1 - Expression"].value.split(" ")[0] + " " + cells["Date 1 - Expression"].value.split("-")[1],newdate,newdate.toDate('MMM dd, yyyy').toString('yyyy-MM-dd'))`

### GREL and Regular Expressions

Regular Expressions can be helpful for filtering certain date types in the Date Expressions column. They are also useful for finding dates in Title and Scope-Content columns.

Be aware that unless you place delimiters on the beginning and end of your patterns, you may end up getting some unhelpful results. For example, a search for `/\d{4}/` (four digits) will not only find four-digit years but also strings of four digits which are part of a longer sequence - such as zip codes, barcodes, and phone numbers.

Useful date patterns:

- Year from 1900-2099: `(19|20)\d{2}`
  - Note: add 17, 18, etc before the 19, separated with pipe, to increase the year range.
- Dates written with full month (ex: May 28, 2025; 28 May 2025):
  - Day first: `/\{d1,2}\s(January|February|March|April|May|June|July|August|September|October|November|December)\s(19|20)\d{2}/`
  - Month first: `/(January|February|March|April|May|June|July|August|September|October|November|December)\s\{d1,2},\s(19|20)\d{2}/`
- Short-format dates (ex: 05/28/2025; 28/05/25)
  - `\d{1,2}\/\d{1,2}\/\d{2,4}` for two- and four-digit years. The `\` indicates that the `/` is part of the string - normally it is used to indicate the start or end of a RegEx pattern.
  - `\d{1,2}\/\d{1,2}\/(19|20)\d{2}` for two-digit years between 1900 and 2099.

You can use the above patterns in the [text filter](https://openrefine.org/docs/manual/facets#text-filter) for any column.

You can also use RegEx to pull out date values from an existing column. I use the `find()` and `join()` functions with the "Add new column based on this column" option. For example, to pull out all of the years from a Title column, I would add a new column based on Title, call the column "titleYears", and use the transformation `value.find(/(19|20)\d{2}/).join(";")`. Using `join()` ensures that all of the years in a Title field will be added to the titleYears column. Then I can filter on `;` in the titleYears column to find titles with more than one year.

## Learn More

Always start with the [OpenRefine User Manual](https://openrefine.org/docs). The [OpenRefine Wiki](https://github.com/OpenRefine/OpenRefine/wiki) and [Forum](https://forum.openrefine.org/) are also good places to find helpful information.

If you want to test your Regular Expressions - and understand how they work - the best place is [RegEx101](https://regex101.com/). The Library Carpentry ["Introduction to Regular Expressions"](https://librarycarpentry.github.io/lc-data-intro/index.html) is a good place to start learning the basics.

### Specific Functions

- [Date Functions](https://openrefine.org/docs/manual/grelfunctions#date-functions)
- String Functions
  - [User Manual](https://openrefine.org/docs/manual/grelfunctions#string-functions)
  - [OpenRefine Wiki Recipes](https://github.com/OpenRefine/OpenRefine/wiki/Recipes#2-string-manipulation)
- Split and Array Functions
  - ["Transformations - Handling Arrays,"](https://librarycarpentry.github.io/lc-open-refine/11-using-arrays-transformations.html) Library Carpentry: OpenRefine, June 2019 (Version v2019.06.1)
- With and complex functions
  - [with()](https://openrefine.org/docs/manual/grel#withe1-variable-v-e2) in the OpenRefine User Manual

### Other OpenRefine Resources

Erin Carillo (Ed.), Owen Stephens (Ed.), Juliane Schneider (Ed.), Paul R. Pival (Ed.), Kristin Lee (Ed.), Carmi Cronje (Ed.), James Baker, Christopher Erdmann, Tim Dennis, mhidas, Daniel Bangert, Evan Williamson, … Jeffrey Oliver. (2019, July). LibraryCarpentry/lc-open-refine: Library Carpentry: OpenRefine, June 2019 (Version v2019.06.1). Zenodo. [http://doi.org/10.5281/zenodo.3266144](http://doi.org/10.5281/zenodo.3266144).

Seth van Hooland, Ruben Verborgh, and Max De Wilde, "Cleaning Data with OpenRefine," Programming Historian 2 (2013), [https://doi.org/10.46430/phen0023](https://doi.org/10.46430/phen0023).

Evan Will, ["Handy Functions Reference"](https://evanwill.github.io/openrefine-b/content/handy.html), *Refine!*, 2021.

Evan Peter Williamson, "Fetching and Parsing Data from the Web with OpenRefine," Programming Historian 6 (2017), [https://doi.org/10.46430/phen0065](https://doi.org/10.46430/phen0065).
