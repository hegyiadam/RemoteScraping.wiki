# Naming conventions
## Scraping functions
* FIND: Use "find" name for functions which downloads and saves tags by a filter.
* SELECT: Use "select" name for functions which does not have effect on data or does now handle the data only marks the data. The difference between find and select is that select returns the filtered data on an actual page while find collects all data and save them permanently.
## Scraping components
* ELEMENT: Element is a general name for anything on a webpage (but the webpage itself is not an element). 
* TAG: Tag is a specific element. However an element can be a letter in a text on the webpage tags are those elements which are started abd closed which HTML tags (e.g. \<div\>...\<div\>)