## Or - how to get a debugger running while vaguely clinging to sanity...

As I'm masochistic, I've clung onto a glorious notion of using versions of PHPUnit that are installed using Composer for each project, as this means one can handle the dependency to the version of PHPUnit at the project level, check in a composer file into the code base, and then anyone who wants to contribute can check out the composer.json file, run composer and the tests _should_ pass OK. That's the golden dream, anyway.

And after much wailing and gnashing of teeth, I managed to get some Unit Tests to pass with a composed version of PHP unit from the command line, using [[Eclipse]] as my IDE. But when it came to actually debugging those tests in Eclipse, that's where the wheels fell off - as it seems support for the MakeGood plugin is, well, slow at best, dead at worse, 'had to get a job in a corporate code farm' at worst.

So I went on a hunt for fresh IDEs, and [[PHPStorm]] was the first I had a look at. (I took a look at Zend Studio too, but both of these are in the realms of having to be paid for, and PHPStorm comes under a per-seat license, while Zend is per client. As I want to be able to code on my laptop and desktop, I don't want to pay twice. So PHPStorm is in pole position currently.


So...

### Getting tests to run in PHP Storm with PHPUnit downloaded using Composer

So there's a few steps to this... 

1. Set up some test code.
2. Download PHPUnit with composer.
3. Setup PHPUnit's settings at the project level.
4. Setup a "Run Configuration" (no, I didn't know what that meant, either) to tell the IDE what to do when you want to run the tests.

The first (and refreshingly quite easy) step was to create a blank project in [[PHPStorm]], add a tests and src directory, and put a class and a test file in them. 

There are [four PHPStorm testing tutorials](https://confluence.jetbrains.com/display/PhpStorm/Testing+PHP+Applications) here by the way, none of which exactly match up with the version of the IDE I'm trialling at the moment, so I had to get a bit free-form jazz to get it working.

So - after getting a class and a test class set up, I had to tell PHPStorm to download PHPUnit with Composer. The [tutorial for doing that](https://confluence.jetbrains.com/display/PhpStorm/PHPUnit+Installation+via+Composer+in+PhpStorm) - which was written for PHPStorm v6 (mine's V10) - but the downloading from composer part still pretty much works as billed.

The next gotcha concerned the nonchalant reference to "Project Settings" which just aren't where any of the documentation suggests any more. Find the PHPSettings under File > Settings > Languages and Frameworks > PHP > PHPUnit. (Note - there are Wordpress and Drupal settings in here that might come in handy later). It looks like "Settings" means "Project Settings", and then there's a Default Settings for getting things working in the IDE more generally.

The PHPUnit settings in this Settings file needed the following, er, settings to get them to work:

1. Select "Use Custom Autoloader" and select the path to the vendor/autoload.php file setup by composer.
    * Note - if you use vendor/autoload.php then you are back in the glorious world of having to add an autoload command to composer.json and running dump-autoload to get PHPUnit to resolve the namespaces of the classes you're testing. See the [[Composer]] page for more about this. The wonderful "can't find the class" error will get spat back out of PHPUnit until it can resolve the namespaces correctly.
2. Point "default configuration file" to a phpunit.xml file created in the root directory (or wherever) as per the discussion in the [[PHPUnit]] page.
3. Setup a Run Configuration under Run > Edit Configurations > PHPUnit. I selected the Defined In The Configuration File setting and pointed it at the phpunit.xml file.
    * Then some sort of magic happened to create a PHPUnit run / debug configuration in at the top of the navigation. This needed the Test Runner "Test Scope" setting to the tests directory. Or alternatively, pointing it at the phpunit.xml file worked.

Then (after hitting the "where's the class" error a couple of times), running the tests is a matter of selecting Run > Run phpunit.xml, or hitting Shift F10 does it too.

And, glory be, getting the debugger running was a matter of **Putting a breakpoint in the code and selecting Run > Debug phpunit.xml**, or hitting Shift > F9. Then there's a watch window and all sorts of lovely stuff.

So - so far PHPStorm does what I need it too. Next stop, getting it working with GitHub.