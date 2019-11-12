# PROTOTYPE

## API Call
The web API that NuBay has incorporated is the eBay Finding API using a custom developed backend Java Server. This API is used to match a buyers search to postings on eBay.  The Finding API can allow a user to see a rich selection of elements with a simple keyword or category search. The API returns a list of items as well as an item summary for each item. The eBay API allows users to have 5,000 free API requests a day which should be enough for our application. There is really no limitation on the search criteria for our website since it's dependent on the ebay api. If no results show up for given keywords, our website will generate the response body from the api call, which will most likely be an empty body.

## Summary Results
The ebay Finding API provides by default up to 100 search results for a given keyword provided. Based on this response body the user instantaneously views a grid of card views that depict an item followed by key information such as price and location, similar to what one would actually see on ebay.com. The items are provided in a neat and tidy fashion and makes it easy for the user to quickly glimpse and view all items.

Searching "Lebron James" in the search box followed by clicking the red search button should populate 100 results relating to the key term.

Searching "Northeastern university" in the search box followed by clicking the red search button should populate 100 results relating to the university

## Details Results
The detail results page can be accessed by simply clicking on any of the items that populate from searching a keyword. The details page shows an enlarged title of the posting name, followed by a picture of the item, category of the item, condition of the item, location of where the item is being shipped from, price of the item, and the seller of the item and his/her rating. The details page also provides a link to the item on the ebay website, providing the user with the option to view the item in even more detail! This detail page is quite significant as it provides the user with pertinent information when it comes to shopping for an item. It's quite valuable to understand the item's worth and condition and location is also a key factor to consider when buying an item. All in all, the developers of NuBay feel like this prototype only guarantees its potential as a project and are excited by what they can accomplish by the next checkpoint.

## Heroku Link
https://cs4550-f19-nubay-react-client.herokuapp.com/

 
