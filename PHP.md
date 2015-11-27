## Downloading and installing basic PHP

First thing was installing. According to the Modern PHP book I should be using a Linux distro (even a virtual one) but I'm not turning my back on C# just yet, so I found the 14 lines of the book about Windows. That told me to go to [[http://php.net/windows]], download the .zip (from the actual download page [[http://windows.php.net/download#php-5.6]], and install it "to a directory of my choice" (i.e. "c:\PHP").

It was here that I found out that I'd probably installed the wrong version of [[Apache]]. So the trials and tribulations of getting a more compatible version are documented on the [[Apache]] page. (The version I had might have been OK, but now I know you need to get a version of Apache and a version of PHP built with the same Visual C++ compiler - I stuck with V11 (VS 2012) though might go for the V14 (VS 2015) one when I rebuild my machine upstairs.

Next important thing - the PHP for Windows download page insists that you use the **thread safe** version of PHP with Apache. (You can use the non-thread-safe one with IIS).

You just download it, put it in a directory (C:\PHP) and add the directory name to the path variable. The book also suggests adding .PHP to the pathtext variable, too. (Close and reopen your command line to let the environment variable kick in). Then you have to get PHP and [[Apache]] to play nicely. (As it's strictly speaking an Apache config change, not a PHP one, I've put how to do it on the [[Apache]] page.

## Loading extensions

The next hurdle was getting extensions to load. (I needed to get the OpenSSL extension to load so I could setup composer using [[cUrl]] (remember kids, use the GIT bash). There's TONS of guff about getting extensions working... Basically, it **should just be a case of uncommenting stuff in php.ini (i.e. deleting semi-colons) - though one gotcha is that the path to the extensions folder is commented out, too. Genius.

The other, major gotcha is that PHP probably isn't even loading the .ini file anyway when you first set it up. You can tell this (sort of - if you know where to look) by looking at the output of phpInfo(). The default location on a Windows machine is c:/Windows - but you'd have to be some sort of lunatic to put anything in there - it's Uncle Bill's domain so leave it alone.

So - there's a few ways of resetting Windows to point to the actual location (c:\PHP). Some of these involve fiddling with the Registry (which would be the way to do it if you wanted to run different versions of PHP on your machine) - but the way I chose was to add a PHPRC environment level system variable set to the path, then reboot my machine. Now phpInfo() is outputting that OpenSSL is installed OK.

I expect enabling other extensions will be a matter of uncommenting bits and restarting Apache from now on. Here's hoping.

## Installing the MySQL extension

So here's the next one that's missing. My Dev machine already has MySQL on it, but PHP doesn't know that yet. I found this out when trying to get [[WordPress]] going and got this error. 

    Your PHP installation appears to be missing the MySQL extension which is required by WordPress.

I'm going to follow my advice above and see if I can wing it just by looking at php.ini and uncommenting something.

Oooh. Easy as you like. :)
