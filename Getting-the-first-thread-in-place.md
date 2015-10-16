Right from the very start of a project, it's important to get one piece of functionality running end-to-end through the system, because it helps you de-risk any technical issues and bottlenecks, and forces you to get a decent build and deployment process in place from the get go. 

The deployment pipeline is as important as the actual code - see [Continuous Delivery](https://www.waterstones.com/book/continuous-delivery/jez-humble/david-farley/9780321601919) for details.

So the initial piece of work was to start getting that first thread in place - which means doing the simplest piece of work for each piece of the system. So I've to:

1. Start in the TESS core, with the IResult interface.
2. Build enough XML Parsing in the Google Site Search Module to parse one piece of Google XML into one result.
3. Build enough basic request / response functionality in the Google Site Search Module to actually get that result from Google.
4. Build enough WordPress plugin to display that result in a page somewhere.
  * And get some browser tests in place to install the plugin, test the result's in the page, and clean it all up afterwards.

That will be the first initial thread in place from end-to-end. Then you build new functions in piece by piece, and kind of 'thicken the thread out'. 

I can't take any credit for this 'thickening the thread' idea. I had it beaten into me by [Duncan McCreadie](https://www.linkedin.com/in/duncanmccreadie), and he almost certainly got it from one or more of the million or so books he reads a year.

I'm still getting my head around how to represent this "do as little a you can at a time" idea in GitHub issues and milestones, because I haven't found a way of linking issues to issues (I don't think you can). So the Agile technique of continually breaking parent chunks of work into smaller chunks isn't that easy to do. Writing this down in the Wiki has helped, though, so perhaps the way to do it is to link things together via the Wiki?