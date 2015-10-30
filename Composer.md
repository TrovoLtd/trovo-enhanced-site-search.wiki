Composer is to PHP what NuGet is to C# - i.e. a software component package manager.

I used the [[cUrl]] implementation in Windows GIT Bash to install it. Well, what happens is that it downloads a build script, then builds a PHP archive (.phar) file with it. I've now moved that to the C:\PHP\extras directory.

You invoke it from the command line by cding to the extras directory, then entering:

    php composer.phar

... doing so without any parameters gives you the help file.