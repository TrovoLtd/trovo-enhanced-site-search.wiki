The main PHPUnit site is at [[https://phpunit.de/]]. Version 5.0 is the current stable version, according to this. 

Now I'm in the wonderful world of Composer, it seems that its [Packagist Page](https://packagist.org/packages/phpunit/phpunit) is an important place to keep an eye on. From this it appears that from version 5 onwards you need PHP 5.6 or greater. (PHPUnit is the first thing I'm going to try and install with Composer, so I'll find out how wonderful it really when I do that...

The code is all in [GitHub](https://github.com/sebastianbergmann/phpunit) and the wiki seems to be where another big source of developer documentation is? 

## Installation

The [installation page](https://phpunit.de/manual/current/en/installation.html) in the documentation lists all the packages that need to be enabled for it to work, but I'm hoping Composer will at least tell me, or possibly even enable them (probably not), when I try and install it with that.

So at this stage, it seems as if the decision I have to make is whether or not to download one PHAR for PHPUnit, or put a different PHPUnit PHAR in each project? The Composer route would seem to indicate the latter - the Modern PHP book suggests that Composer should be used to handle project dependencies. This has implications for this GitHub project, too, obviously. What would be nice is a Composer input file of some sort that I could push here for people to pull and run to get all the dependencies? Then I could git.ignore the actual folder that they all go in so only code and dependency information gets pushed and pulled... So let's try that...

