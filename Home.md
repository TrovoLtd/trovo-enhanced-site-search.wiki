# The one minute explanation of this project

Trovo Enhanced Site Search (TESS) is (going to be) a universal adaptor for embedding site search into your LAMP or WAMP website / CMS. It will let you install a plugin into any of the main PHP-based CMSes (e.g. Wordpress and Drupal).

So why would you want to have such an adaptor? Well the main reason is to break **business-related dependencies**. The diagram below explains a bit more:

![The architectural pattern for TESS](https://github.com/TrovoLtd/trovo-enhanced-site-search/blob/master/WikiResources/BusinessAgility.png)

... and this is the type of scenario that TESS will help deal with:

1 - You're building a Wordpress website but you need better, more relevant search than the out-of-the-box, only does a vanilla text search on the contents of the database search that's built into Wordpress.
2 - You like the look of ![Google Site Search](https://www.google.com/work/search/products/gss.html), but you're not that sure if you're going to get enough traffic / business to warrant the $100 cost, so you settle on [Bing](http://datamarket.azure.com/dataset/bing/search) instead, as that's free to start with.

The concept is (loosely) related to the concept of [Service Granularity](https://en.wikipedia.org/wiki/Service_Granularity_Principle), or at least the bits of that which relate to business function.

## Some background

Trovo Ltd is a UK company that's been up and running since 2008 - it's my (Dave Gerrard's - @EpiphanyLboro) the consultancy firm. Trovo specialises in search for both websites and intranets. Up until now the software's been in .Net, but as my PhD research has been in the Museum Sector, and (as far as I can tell) a LOT of museums either use Wordpress or Drupal, the time has come to port it to 