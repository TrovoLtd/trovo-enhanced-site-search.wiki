Composer is to PHP what NuGet is to C# - i.e. a software component package manager.

I used the [[cUrl]] implementation in Windows GIT Bash to install it. Well, what happens is that it downloads a build script, then builds a PHP archive (.phar) file with it. I've now moved that to the C:\PHP\extras directory.

You invoke it from the command line by cding to the extras directory, then entering:

    php composer.phar

... doing so without any parameters gives you the help file.

## Managing Composer packages in projects

The [Modern PHP book](http://shop.oreilly.com/product/0636920033868.do) suggests that Composer should be used to handle project dependencies. This has implications for this GitHub project, too, obviously. What would be nice is a Composer config file of some sort that I could push here for people to pull and run to get all the dependencies? Then I could git.ignore the actual folder that they all go in so only code and dependency information gets pushed and pulled... A quick look at the Composer site indicates that yes, indeed, there is a [composer.json](https://getcomposer.org/doc/04-schema.md) file that does indeed contain all the package information. So:

1. Package dependencies exists at the project level (including [[PHPUnit]] - so a dependency will exist between the tests for the project and a project-specific version of [[PHPUnit]]).
2. Packages are stored in a dedicated folder for each project. (The book suggests that composer is going to call it "vendor" whether I like it or not. I think "packages" would have been better. "external_packages" might have been even better). Then this has a [git.ignore](http://git-scm.com/docs/gitignore) applied so none of them get pushed up here. 
3. The composer.json file sits in the root of the project and does get pushed. Then building is a case of pulling, composing and running. (Just like that...)

Here goes nothing - let's add the PHPUnit package to my project...

... well, some stuff happened and now I have a "vendor" directory in the root of my project folder, with what can only be described as "a whole pile of stuff" in it. Initially I thought there was something of a degree of overkill going on, as loads of stuff was downloaded. Next, I thought that the --dev switch the book told me to use was the problem (i.e. it had downloaded all the source code because of the switch), so I tried again without it - but a very similar big pile of stuff downloaded. Turns out (I think), according to the clear as day [Composer documentation](https://getcomposer.org/doc/03-cli.md) that --dev is the default behaviour. If you add a --no-dev switch then it still downloads tons of stuff, but slightly fewer tons (i.e. tests etc).

However, it turns out that the key directory to put on the path, where all the binaries of everything downloaded with Composer go, is vendor/bin. Having them all in one place is handy when it comes to setting [[Eclipse]] up.

Composer spat a load of stuff out to the command line, too, about the [[PHPUnit]] installation, which I've added to the [[PHPUnit]] Wiki page.

## Composer Lock Files

The point of the lock file is to fix the dependency state to a known set of versions. Why composer.json doesn't do this, I don't know - I guess they were applying the Single Responsibility Principle. Anyway here's the documentation on it [[https://getcomposer.org/doc/01-basic-usage.md#composer-lock-the-lock-file]] - and it says you need to check the lock file in too.

## Autoloading your own code...

This was the nastiest thing I've had to do with a computer for a **LONG TIME**. The idea is that the namespaces in the PHP files are mapped onto the file system. Then the composer.json file has the following added to it...

	"autoload":{
    		"psr-4": {
    			"Trovo\\TESS\\": "src/"
    		}
    	}

... this tells the autoload.php file in the root of the vendor directory, that Composer creates, to map the vendor end of the Trovo namespaces in all the files to the src directory in the project. Thus the namespace:

    Trovo\TESS\Core\Interfaces

... maps onto the directory:

    <<Project_Root>>/src/Core/Interfaces

...**BUT ONLY** and I repeat... **BUT BLOODY ONLY** if composer is called from the command line from project root with the dump-autoload switch:

    php C:\PHP\extras\composer.phar dump-autoload

... after it, to reload the autoload files. I shall be billing Josh Lockhart, author of Modern PHP, for my bloody time!