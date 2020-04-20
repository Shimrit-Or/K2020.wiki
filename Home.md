# **Filters**

## Filter in Orlando or before
<img width="360" alt="Screen Shot 2020-04-19 at 16 06 38" src="https://user-images.githubusercontent.com/60840514/79719818-02401880-82e8-11ea-882a-7c60578175bc.png">

filter are showing in a drawer view

## Filter in Paris version or later
<img width="360" alt="Screen Shot 2020-04-20 at 9 24 14" src="https://user-images.githubusercontent.com/60840514/79720232-d3767200-82e8-11ea-8f2c-9f9c814c4615.png">

filter act as activity and open in a full screen

### Why do we have different behaviour?
Since we now using pagination (infinite scroll) and we make a request to BE for a specific page to load, we have a problem in the filter screen.

Only after reaching the page in pagination, we will get the current filters fields.That is the reason filters fields needs to come from the BE, so we get all of them and not the current page display filters.

## Connection to old view model
We use the same Cell filter (CellFilter class), for both old and new model. The new filters (ListFilter, BoxFilter, SliderFilter, DateFilter and TextFilter extend the class) 

We also use the same component to search list view that we have in the old filter model.
### Diagram showing the connection

![Untitled Document (1)](https://user-images.githubusercontent.com/60840514/79719937-49c6a480-82e8-11ea-81d4-6e8ddffbac54.png)

## Added functionality in Paris or later to filter:
We currently have new features in the filter view which didn't exist before:
1. Filter numbers range (Boxes and slider view)
2. Filter for  range of Dates
3. Filter by Categories (union of categories will give only common fileds)

## Optional behaviour to get old filter
We have some option to get the old filter, which create locally:
1. Offline mode (then user can use filter without having an internet connection require to server BE filter)
2. Flag in the BE that admin can configure in order to use the old filter.
 
