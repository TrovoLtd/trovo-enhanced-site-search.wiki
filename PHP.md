## Downloading and installing basic PHP

First thing was installing. According to the Modern PHP book I should be using a Linux distro (even a virtual one) but I'm not turning my back on C# just yet, so I found the 14 lines of the book about Windows. That told me to go to [[http://php.net/windows]], download the .zip (from the actual download page [[http://windows.php.net/download#php-5.6]], and install it "to a directory of my choice" (i.e. "c:\PHP").

It was here that I found out that I'd probably installed the wrong version of [[Apache]]. So the trials and tribulations of getting a more compatible version are documented on the [[Apache]] page. (The version I had might have been OK, but now I know you need to get a version of Apache and a version of PHP built with the same Visual C++ compiler - I stuck with V11 (VS 2012) though might go for the V14 (VS 2015) one when I rebuild my machine upstairs.

Next important thing - the PHP for Windows download page insists that you use the **thread safe** version of PHP with Apache. (You can use the non-thread-safe one with IIS).

You just download it, put it in a directory (C:\PHP) and add the directory name to the path variable. The book also suggests adding .PHP to the pathtext variable, too. (Close and reopen your command line to let the environment variable kick in). Then you have to get PHP and [[Apache]] to play nicely. (As it's strictly speaking an Apache config change, not a PHP one, I've put how to do it on the [[Apache]] page.