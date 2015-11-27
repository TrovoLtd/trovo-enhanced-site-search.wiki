So as I'm doing this to build Wordpress and Drupal plugins in the first instance, I need a WAMP stack, an IDE, stuff that enables a decent level of automated testing, and the CMS applications themselves.

What I'm thinking at the moment is:

1. Windows as I'm really a C# developer - I should be doing this in Umbraco really - in fact, I already have, but I haven't opened the source of that, yet.
   * At time of writing I'm on Win 7 on my laptop, and Win 8 on the desktop, but (because I just love the idea of adverts infesting my operating system) the days before I jump to Win 10 are numbered. This is partly the motivation for writing all this down now, as I'll have to set two machines up consistently, and then potentially reset one of them after that, too. 
2. [[Apache]] - could run PHP in IIS but not many people do that in the real world. (OK, not many people run Apache under Windows in production either... But my main client's site is hosted under LAMP, and I'd rather be consistent from the web server upwards).
3. MySQL - I can see the tight coupling to MySQL causing the downfall of Wordpress in the fulness of time, but for the time being we're stuck with it. Though at least we can all bask in a small warm glow whenever we think of Larry Ellison having to give stuff away for free.
4. [[PHP]] - was the biggest enigma, as my overall impression is that there's a lot of cruft around it. I've been muddling through with the setup on my desktop, but I've hit version compatibility problems with PHP Unit, Eclipse and Selenium. So I also need to work out a plan for updating it.
   * I think what I really needed was a more up-to-date PHP book. So I picked [Modern PHP] (http://shop.oreilly.com/product/0636920033868.do) - it's a bit Linuxy, but basically it does what I wanted it to do - it tells you how to run PHP development like a proper pro. And there's a related [Github codebase](https://github.com/codeguy/modern-php)that goes with it. 
  * The first thing I came across that was irritating enough to be considered a pain in the arse was [[cURL]]. I was working backwards from PHPUnit, which (in the book) needed [[Composer]] to install. According to the book, [[Composer]] needed cUrl to install. Kind of ironic that a dependency manager (at least seemingly) needed so many dependencies to install. Ho ho not.

So that's the underlying stack. I could have gone for an all-in-one WAMP stack installation (like BitNami or something) but I already had MySQL on my machine, plus I probably won't ever use about 50-75% of the stuff that it would install. And I'd like to know more about the bits that I am going to use. So (for the time being at least) I'll do the four parts bit by bit.

Then next comes the IDE choice, of which there are a few.

1. Could pay for a PHP plugin for Visual Studio, and indeed I've been muddling through with Visual Studio for producing Wordpress themes and simple plugins. But you can't seem to do Unit Testing very easily with PHP in VS, so now I'm writing proper OO code thats a no-no.
2. There's NetBeans, but I also do bits of Java here and there (for Lucene related stuff, mostly), so...
3. [[Eclipse]] seemed functional (if a bit clunky), and lets me do PHP and Java in one IDE. So originally I went for [[Eclipse]]. BIG MISTAKE - Eclipse is all out of date, you can't do anything with [[Composer]] or [[PHPUnit]] in it really...
   * NetBeans might let me do this now, too - but I seem to recall that last time I looked only PHP was free..?
4. So I went for [[PHPStorm]] instead. Going to have to pay for it, (£150) but I got a debugger and some unit tests working together with it. Never managed that in Eclipse.

Then - the testing tools:

1. [[PHPUnit]].
2. MakeGood (which allows you to run tests more gracefully in Eclipse:
   * I couldn't get PHPUnit and MakeGood to play nice on my other box, which is why muddling through has to stop and I need to formalise this). TURNS OUT - I couldn't get this working here, either, cos it's borked. Wish the people that have left documentation about it online would take it down, really.
3. [[Selenium]].
4. The Facebook web driver.

If I ever get this to the point where there's multiple people working on it, then Jenkins might be necessary, too. But you don't really need an integration testing platform to integrate one person's code with their own code. (My code is nearly bad enough to need that, but not quite...)

Finally - I'll go and get Wordpress and Drupal - but that's for another day I think...