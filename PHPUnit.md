The main PHPUnit site is at [[https://phpunit.de/]]. Version 5.0 is the current stable version, according to this. 

Now I'm in the wonderful world of Composer, it seems that its [Packagist Page](https://packagist.org/packages/phpunit/phpunit) is an important place to keep an eye on. From this it appears that from version 5 onwards you need PHP 5.6 or greater. (PHPUnit is the first thing I'm going to try and install with Composer, so I'll find out how wonderful it really when I do that...

The code is all in [GitHub](https://github.com/sebastianbergmann/phpunit) and the wiki seems to be where another big source of developer documentation is? 

## Installation

The [installation page](https://phpunit.de/manual/current/en/installation.html) in the documentation lists all the packages that need to be enabled for it to work, but I'm hoping [[Composer]] will at least tell me, or possibly even enable them (probably not), when I try and install it with that.

So at this stage, it seems as if the decision I have to make is whether or not to download one PHAR for PHPUnit, or put a different PHPUnit PHAR in each project? The [[Composer]] route indicated the latter, so take a look at the Composer page to find out what I did... 

Here's the code to get PHPUnit installed with Composer:

    php C:\PHP\extras\composer.phar require phpunit/phpunit


This is what Composer spat out when the install ran:

	Updating dependencies (including require-dev)
  		- Installing myclabs/deep-copy (1.4.0)
    		Downloading: 100%

		- Installing sebastian/version (1.0.6)
    		Downloading: 100%

		- Installing sebastian/resource-operations (1.0.0)
		Downloading: 100%

  		- Installing sebastian/global-state (1.1.1)
    		Downloading: 100%

  		- Installing sebastian/recursion-context (1.0.1)
    		Downloading: 100%

  		- Installing sebastian/exporter (1.2.1)
    		Downloading: 100%

  		- Installing sebastian/environment (1.3.2)
    		Downloading: 100%

  		- Installing sebastian/diff (1.3.0)
    		Downloading: 100%

  		- Installing sebastian/comparator (1.2.0)
    		Downloading: 100%

  		- Installing symfony/yaml (v2.7.6)
    		Downloading: 100%

  		- Installing doctrine/instantiator (1.0.5)
    		Downloading: 100%

  		- Installing phpdocumentor/reflection-docblock (2.0.4)
    		Downloading: 100%

  		- Installing phpspec/prophecy (v1.5.0)
    		Downloading: 100%

  		- Installing phpunit/php-text-template (1.2.1)
    		Downloading: 100%

  		- Installing phpunit/phpunit-mock-objects (3.0.3)
    		Downloading: 100%

  		- Installing phpunit/php-timer (1.0.7)
    		Downloading: 100%

  		- Installing phpunit/php-token-stream (1.4.8)
    		Downloading: 100%

  		- Installing phpunit/php-file-iterator (1.4.1)
    		Downloading: 100%

  		- Installing phpunit/php-code-coverage (3.0.1)
    		Downloading: 100%

  		- Installing phpunit/phpunit (5.0.8)
    		Downloading: 100%

	sebastian/global-state suggests installing ext-uopz (*)
	phpdocumentor/reflection-docblock suggests installing dflydev/markdown (~1.0)
	phpdocumentor/reflection-docblock suggests installing erusev/parsedown (~1.0)
	phpunit/phpunit-mock-objects suggests installing ext-soap (*)
	phpunit/php-code-coverage suggests installing ext-xdebug (>=2.2.1)
	phpunit/phpunit suggests installing phpunit/php-invoker (~1.1)
	Writing lock file
	Generating autoload files

So the first thing that stands out is working out what a [[Composer]] lock file is...

## Configuring PHPUnit for a project.

Oh my god this was a nightmare.