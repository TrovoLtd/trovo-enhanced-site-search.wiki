## Class Diagram for the TESS Google Site Search provider code

![](https://github.com/TrovoLtd/trovo-enhanced-site-search/blob/master/WikiResources/TESS_GoogleSiteSearch.png)

This is the version 0.0.0.1 class diagram for the Google Site Search provider code. The idea is that the GoogleResultSet has a helper class (GoogleResultPageBuilder). GoogleResultSet's private search() method then uses the information in the GoogleQuery to load some XML from Google Site Search into a native PHP XMLReader object, which is then passed to the constructor of the GoogleResultPageBuilder. This reads the XML and returns a GoogleResultPage, which GoogleResultSet sets as its currentResultPage. (As noted on the [[Trovo Search Core]] page, we have to work one page at a time because we're not allowed to cache results locally).

There's some mess, currently, around the GoogleQuery. I'm going to need to wrap some more Selenium tests around it before I can fix that, though.