# Processing workflows
![Processing workflows](https://user-images.githubusercontent.com/25647851/86834291-f66c2300-c09a-11ea-82cc-407d16f9fcdf.png)
## RAW DATA
Raw data is a memory based data which means it cannot be serialized without formation. It can be an HTML page an HTML tag or even a condition's result. This can be serialized by using DATA FORMATTING process. RAW DATA can be the base of scraping by using it in DATA SELECTION process which can filter the raw data.
## DATA SELECTION
DATA SELECTION uses RAW DATA. This process selects for example a tag from HTML page. As the figure shows the output of DATA SELECTION is RAW DATA so the output of a DATA SELECTION process can be the input of another DATA SELECTION. The output cannot be saved because of the reason which is described in the RAW DATA section above.
## DATA FORMATTING
DATA FORMATTING is the last step of the processing workflow. This process creates serializable data out of RAW DATA. IMPORTANT!!! That this is the closing step of the workflow. Not DATA SELECTION or DATA FORMATTING should be done after it.

# Searcher functions
* _find_tag_by_css_selectors(string)_: selects tag by it's CSS selector (basically this function wraps the [BeautifulSoup's selector function](https://www.crummy.com/software/BeautifulSoup/bs4/doc/#css-selectors))