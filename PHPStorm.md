Playing with PHPStorm... So I tried to just get the codebase in this project working in PHPStorm from the get-go, but that seemed to be TOO HARD. 

I don't want to dismiss the thing out of hand, though - so I thought I'd set up an empty project from scratch and try and get some Unit Tests running with PHPUnit in the debugger. That's all I ask. It shouldn't be that hard, should it?

So the first thing it asks for when setting up a blank PHP project is for "The Interpreter"... I know that that's what Barcelona fans call Jose Mourinho, but as far as PHP goes I was none the wiser. Turns out that, according to this: [what they meant was the PHP exe](https://www.jetbrains.com/phpstorm/help/interpreters.html). Pointing it at the PHP.exe in my root PHP folder not only got it going, but it also picked up that I had XDebug going on from my php.ini file. So far, so splendid, and all very handy for developing against multiple PHP versions on one box.

I also had an option to add 'include paths' to the project, as well... So I took the opportunity to find out a bit more about them (particularly as getting autoloaders to play nice seems to be a bit of an art-form). So here's a bit about [include paths from the JetBrains site](https://www.jetbrains.com/phpstorm/help/configuring-include-paths.html?search=include), and here's the much more heart-sapping [big bundle of crap about includes](http://www.php.net/manual/en/ini.core.php#ini.include-path) from PHP.net's own documentation. By the looks of things, these are all core directives, so you would need proper access to the ini file of a production machine to be able to set them. So not much use if you're building plugins.

Then I was setup with a project folder containing a folder called .idea, which contained a whole bunch of config. Some of the settings in this config were taken from my previous half-arsed attempt to just get something running quick, in particular a deployment.xml file contained a path to the local Apache server, which I'd entered to just get a project running. So it looks as if the software would _rather_ I just had one root for serving websites from on a dev machine, instead of various virtual http servers running different websites. (I'd rather do the second one...)

Anyway - so far so good - now it was time to try and...

## Set up a Unit Test in PHPStorm

I started off by working through this [tutorial on setting up Unit Tests in PHPStorm](https://confluence.jetbrains.com/display/PhpStorm/PHPUnit+support+in+PhpStorm) - though I ignored the bits about Namespaces for the time being, and kept everything global, with the global namespace. I tried to do it properly test first, too, at first - by setting up a test class, but I think that might be a step too far - who knows, maybe later... So I created a customer class first, created a private variable, and then generated getters and setters for it.

Then it suggested three ways to get PHPUnit up and running with the IDE. The first was "use PEAR", which is a total no-no these days, it seems. The second was "using Composer", which is the way I'd _like_ to do it, because it means you can tie the dependency to PHPUnit to the project with composer.json, and make it easier for people to get the version that's going to work with the project when they fork it. The final one was "use the PHPUnit phar" - which is the one it recommended doing first.

Anyway - eventually I got it working, some tests passing and the debugger running against those tests - but it wasn't exactly elegant... Find out the whole sorry story in: [[PHPUnit in PHPStorm]].