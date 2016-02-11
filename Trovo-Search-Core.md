## Class diagram for version 0.0.0.1

![Class diagram for V0.0.0.1 of TESS Core](https://github.com/TrovoLtd/trovo-enhanced-site-search/blob/master/WikiResources/TESS_Core_V0001.png)

Remember, this is just the initial thread of the search functionality, so there's a bare minimum set of functions.

The general logic behind the design is that there's:

1. An IResultSet, which will contain all the metadata for the search overall, including things like the total number of results, the query, and the current page.
2. An IResultPage, which is where data for the current page will be held. (TESS will only work on search results 'page by page', as providers like Google don't let you cache results locally).
3. An IResult - which contains all the parts of a typical search result, like a snippet of text, a heading, a page URL etc.
4. An IQuery - which is a wrapper class around the QueryArgs array, that lets you get to all the specific parts of the query as object properties. (Certain parts of a search query will be standard across providers, they'll all need a search query term, for example).

(The relationship between the query and the resultset is still a bit sketchy at this stage.)