## Or - how to get a debugger running while vaguely clinging to sanity...

As I'm masochistic, I've clung onto a glorious notion of using versions of PHPUnit that are installed using Composer for each project, as this means one can handle the dependency to the version of PHPUnit at the project level, check in a composer file into the code base, and then anyone who wants to contribute can check out the composer.json file, run composer and the tests _should_ pass OK. That's the golden dream, anyway.

And after much wailing and gnashing of teeth, I managed to get some Unit Tests to pass with a composed version of PHP unit from the command line, using [[Eclipse]] as my IDE. But when it came to actually debugging those tests in Eclipse, that's where the wheels fell off - as it seems support for the MakeGood plugin is, well, slow at best, dead at worse, 'had to get a job in a corporate code farm' at worst.

So I went on a hunt for fresh IDEs, and [[PHPStorm]] was the first I had a look at. (I took a look at Zend Studio too, but both of these are in the realms of having to be paid for, and PHPStorm comes under a per-seat license, while Zend is per client. As I want to be able to code on my laptop and desktop, I don't want to pay twice. So PHPStorm is in pole position currently.

So...

### Getting tests to run in PHP Storm with PHPUnit downloaded using Composer

 