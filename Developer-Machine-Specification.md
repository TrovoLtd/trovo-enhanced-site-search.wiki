So as I'm doing this to build Wordpress and Drupal plugins in the first instance, I need a WAMP stack, an IDE and stuff that enables a decent level of automated testing.

What I'm thinking at the moment is:

1. Windows as I'm really a C# developer - I should be doing this in Umbraco really - in fact, I already have, but I haven't opened the source of that, yet.
   * At time of writing I'm on Win 7 on my laptop, and Win 8 on the desktop, but (because I just love the idea of adverts infesting my operating system) the days before I jump to Win 10 are numbered. This is partly the motivation for writing all this down now, as I'll have to set two machines up consistently, and then potentially reset one of them after that, too. 
2. [[Apache]] - could run PHP in IIS but not many people do that in the real world. (OK, not many people run Apache under Windows in production either... But my main client's site is hosted under LAMP, and I'd rather be consistent from the web server upwards).
3. MySQL - I can see the tight coupling to MySQL causing the downfall of Wordpress in the fulness of time, but for the time being we're stuck with it. Though at least we can all bask in a small warm glow whenever we think of Larry Ellison having to give stuff away for free.
4. PHP - this is the biggest enigma, as my overall impression is that there's a lot of cruft around it. I've been muddling through with the setup on my desktop, but I've hit version compatibility problems with PHP Unit, Eclipse and Selenium. So I also need to work out a plan for updating it.
   * I think what I really need is a more up-to-date PHP book.

So that's the underlying stack. Then next comes the IDE choice, of which there are a few.

1. Could pay for a PHP plugin for Visual Studio, and indeed I've been muddling through with Visual Studio for producing Wordpress themes and simple plugins. But you can't seem to do Unit Testing very easily with PHP in VS, so now I'm writing proper OO code thats a no-no.
2. There's NetBeans, but I also do bits of Java here and there (for Lucene related stuff, mostly), so...
3. Eclipse is functional (if a bit clunky), and lets me do PHP and Java in one IDE. So I'm going for Eclipse.
   * NetBeans might let me do this now, too - but I seem to recall that last time I looked only PHP was free..?

Finally - the testing tools:

1. PHPUnit.
2. MakeGood (which allows you to run tests more gracefully in Eclipse:
   * I couldn't get PHPUnit and MakeGood to play nice on my other box, which is why muddling through has to stop and I need to formalise this).
3. Selenium.
4. The Facebook web driver.

If I ever get this to the point where there's multiple people working on it, then Jenkins might be necessary, too. But you don't really need an integration testing platform to integrate one person's code with their own code. (My code is nearly bad enough to need that, but not quite...)
