## Scenarios supported by the mock library

The point of the mock library is that you can install Trovo Enhanced Site Search into whichever CMS you're using (Wordpress to start with), then fire various search queries into the mock to trigger different types of behaviour, so you can design your search page's interface without having to hit your search provider over and over (which in some instances can cost you money).

So the following table gives the search terms and the scenarios / various types of behaviour they trigger. They're listed in order of complexity, so working through them from the top down is a good way to put a design together.

| Search Term | Scenario | Type | Description |
|---|---|---|---|
| striving | Returns a single result | Happy path | The most straightforward scenario - best to start with this one |
| criminal | Returns three results | Happy path | A useful scenario to get formatting between results right |
| murder | Returns ten results | Happy path | Gives a full page of ten results |
| prison | Returns 26 results | Happy path | Can be used to test result page pagination link formatting |
| business | Returns three promoted results | Alternate flow | Can be used to test promoted link formatting |
| tarffic | Returns one spelling suggestion | Alternate flow | Can be used to test individual spelling suggestions |
| tarffic jam | Returns two spelling suggestions | Alternate flow | Can be used to test when more than one spelling suggestion is returned |
| panopticon | Returns zero results | Alternate flow | Can be used to test 'no results found' formatting |
| yikes! | Throws an error | Exception flow | Can be used to check that errors are handled properly |


All the results use dummy text from Dickens.