Trovo Enhanced Site Search (TESS) is (going to be) a universal adaptor for embedding site search into your LAMP or WAMP website / CMS. It will let you install a plugin into any of the main PHP-based CMSes (e.g. Wordpress and Drupal).

So why would you want to have such an adaptor? Well the main reason is to **break business-related dependencies** related to website search. The diagram below explains a bit more:

![The architectural pattern for TESS](https://github.com/TrovoLtd/trovo-enhanced-site-search/blob/master/WikiResources/BusinessAgility.png)

... and this is the type of scenario that TESS will help deal with:

1 - You're building a Wordpress website but you need better, more relevant search than the out-of-the-box, "only does a vanilla text search on the contents of the database" type search that's built in.

2 - You like the look of [Google Site Search](https://www.google.com/work/search/products/gss.html), but you're not that sure if you're going to get enough traffic / business to warrant the $100 cost, so you settle on [Bing](http://datamarket.azure.com/dataset/bing/search) instead, as that's free to start with.

3 - You plug Bing into your Wordpress and use it for free for a while. But you're getting enough traffic to warrant paying for Google instead, and you want to use Google's feature set, or you just consider Google to be less evil than Microsoft (note: they aren't). So you set up a Google Site Search and switch.

4 - Then (heaven forbid) there's a major problem with Wordpress - or perhaps the Drupal crowd finally convince you to switch. (My experience is that those that use either one complain about its shortcomings and wish they used the other...) But you're used to using the Trovo system, and you've still got 9 months of your Google contract left, so you'd like to use the service you've paid for. No problem - just install the TESS plugin for Drupal instead.

5- Then, 10 months into your first $100 contract with Google, they send you an email saying you're getting near your 20,000 yearly limit and they want $250 within a fortnight or they'll switch your search off. You grumble a bit, but pay them the money.

6- Then six months later Google send you another email saying you're reaching your 50,000 limit and they want $750, again in two weeks or they'll switch your search off. This is getting expensive, and you'd like to speak to an account manager about it. But you've never actually ever been able to find a human being at Google to talk to about your account, because that's not their style. Perhaps you ought to run your own search engine? That might be cheaper? (Note - always check your Google Site Search account stats regularly folks - it's better to know in plenty of time, 'cos Google don't give you much warning. It's almost as if they do it deliberately).

7 - So you go looking for an Open Source search engine - maybe [Apache Solr](https://lucene.apache.org/solr/) or [Elastic Search](https://www.elastic.co/webinars/get-started-with-elasticsearch?elektra=home&storm=banner) to name but two. The good news is that the TESS plugin supports either one of them, so you can switch straight from Google to either platform with a bit of config, without having to make any alterations to your website theme at all.

Etc etc etc. 

**So it's all about business agility for search, basically.**

The concept is (loosely) related to the concept of [Service Granularity](https://en.wikipedia.org/wiki/Service_Granularity_Principle), or at least the bits of that which relate to business function.

## Some background

[Trovo Ltd](http://www.trovo.co.uk) is a UK company that's been up and running since 2008 - it's my (Dave Gerrard's - @EpiphanyLboro) consultancy firm. Trovo specialises in search for both websites and intranets. Up until now the software's been in .Net, but as my PhD research has been in the Museum Sector, and (as far as I can tell) a LOT of museums either use Wordpress or Drupal, the time has come to port it to PHP.

The main user of the .Net version is [Leicester City Council] (http://www.leicester.gov.uk/search?q=fireworks), who have embedded it into Umbraco. One day the source of the .Net version may find it's way onto here, but in the meantime, if you'd like to implement search in .Net then get in touch.