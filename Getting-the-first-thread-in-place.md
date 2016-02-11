Right from the very start of a project, it's important to get one piece of functionality running end-to-end through the system, because it helps you de-risk any technical issues and bottlenecks, and forces you to get a decent build and deployment process in place from the get go. 

That first thread is now complete, and consists of:

* A [[Trovo Search Core]] namespace, containing interfaces for the various search providers to conform to.
* A namespace of classes for the [[Google Site Search]] provider.
* A [[Google Site Search test library]].
* The initial structure for a [[Trovo Search Wordpress Plugin]].
* An initial [[Selenium Test for the Wordpress Plugin]].

This is the first initial thread in place from end-to-end - and the links in the list above describe all the moving parts of it. I'm now going to build functions in piece by piece, and kind of 'thicken the thread out'. 

The deployment pipeline is as important as the actual code - see [Continuous Delivery](https://www.waterstones.com/book/continuous-delivery/jez-humble/david-farley/9780321601919) for details. At the moment, the deployment is only being handled locally - I'm deploying to a local, development instance of WordPress using PHPStorm's built-in deployment tools. I believe (though it's proving quite hard to find out) that I'll be able to upgrade my Wordpress plugin version number and Wordpress will do the rest, as I 'thicken the thread'. All will be revealed, no doubt.

I can't take any credit for this 'thickening the thread' idea. I had it beaten into me by [Duncan McCreadie](https://www.linkedin.com/in/duncanmccreadie), and he almost certainly got it from one or more of the million or so books he reads a year.

I'm still getting my head around how to represent this "do as little a you can at a time" idea in GitHub issues and milestones, because I haven't found a way of linking issues to issues (I don't think you can). So the Agile technique of continually breaking parent chunks of work into smaller chunks isn't that easy to do. Writing this down in the Wiki has helped, though, so perhaps the way to do it is to link things together via the Wiki?