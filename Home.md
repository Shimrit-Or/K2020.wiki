# **Filter**

## Filter in Orlando or before
<img width="360" alt="Screen Shot 2020-04-19 at 16 06 38" src="https://user-images.githubusercontent.com/60840514/79719818-02401880-82e8-11ea-882a-7c60578175bc.png">

filter are showing in a drawer view

## Filter in Paris version or later

Since we now using pagination (infinite scroll) and we make a request to BE for a specific page to load, we have a problem in the filter screen.

Only after reaching the page in pagination, we will get the current filters fields.That is the reason filters fields needs to come from the BE, so we get all of them and not the current page display filters.

The filters in Paris will also have a new view, the below diagram will show the two flaws of the different version

![Untitled Document (1)](https://user-images.githubusercontent.com/60840514/79719937-49c6a480-82e8-11ea-81d4-6e8ddffbac54.png)