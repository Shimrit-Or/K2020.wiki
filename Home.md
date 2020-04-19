# **Filter**

## Filter in Orlando or before

filter are showing in a drawer view

## Filter in Paris version or later

Since we now using pagination (infinite scroll) and we make a request to BE for a specific page to load, we have a problem in the filter screen.

Only after reaching the page in pagination, we will get the current filters fields.That is the reason filters fields needs to come from the BE, so we get all of them and not the current page display filters.

The filters in Paris will also have a new view, the below diagram will show the two flaws of the different version