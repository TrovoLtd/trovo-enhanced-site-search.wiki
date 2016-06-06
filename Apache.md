## Installing on Windows

First things first - since last I looked they've got a bit more explicit about [how a Windows download / install is a little bit different] (http://httpd.apache.org/docs/current/platform/windows.html#down). So rather than overthinking things (or indeed thinking at all) I went to the first link and had a look at [ApacheHaus] (http://www.apachehaus.com/)...

This turned out to be a big mistake, because the ApacheHaus release is built with C++ from Visual Studio 2008, and hence there are compatibility issues with up-to-date Windows [[PHP]]. So I had to try and take the pigging thing back off my machine. (rmdir /s Apache24). (As it turns out, there is still a version of PHP for Windows that's compatible, but just barely).

Then I went to the Windows Apache Distribution recommended on the PHP Windows Download page: [Apache Lounge](http://www.apachelounge.com/). The download page gives you three versions to choose from:

1. VC 14 (built with the VS 2015 C++ compiler).
2. VC 11 (built with VS 2012).
3. VC 9 (built with VS 2008).

So I could have used the VC9 one. However, I've got VS 2013 on my dev laptop (I should have 2015 by now but I've been busy) - so I went for the VC11 one (64 bit).

It has the same command line instructions as the ApacheHaus version, the key ones being:

**Start:** httpd -k start
**Stop:** httpd -k stop
**Install the service:** httpd -k install
**Uninstall the service:** httpd -k uninstall

and most importantly:

**Get all the other options:** httpd -h

Other than that, very similar - apart from the documentation that came with ApacheHaus was much nicer. :(

## Getting Apache to play with PHP

The Modern PHP book recommends using another server entirely (and indeed another Operating System entirely, too) - so I got the details quite a long way down this page: [[http://www.thesitewizard.com/php/install-php-5-apache-windows.shtml]] In a nutshell, add the following two lines to C:\Apache24\conf\httpd.conf, just after the last example of other calls to the same function...

**LoadModule php5_module "c:/php/php5apache2_XXX.dll"**
(XXX was version 4 in my case).

**AddType application/x-httpd-php .php**

Then restart the server from the Apache24/bin directory with httpd -k restart

The tried and trusted way to test it's working is to put a file containing:

    <?php 
           phpInfo();
    ?>

called test.php in the root directory (htdocs by default) and browse to it. If it works, you should see the whole PHP config output very smartly. 

## Setting up a Virtual Host for WordPress

Here's motherlode of info from Apache about [Virtual Hosts](https://httpd.apache.org/docs/2.2/vhosts/index.html). I want a [Name-based Virtual Host](https://httpd.apache.org/docs/2.2/vhosts/index.html), so that involves adding some Virtual Host config to Apache's configuration. However the page I've just linked to DOESN'T mention adding the config to the Virtual Hosts config file, in Apache's extras folder. More on this later.

First things first - adding a local domain name to the dev machine's hosts file in:

    C:\Windows\System32\drivers\etc 

... you have to run Notepad as an Admin to open hosts so you can edit it. Then add a line at the foot...

    127.0.0.1     wordpress-dev.local.domain

To check it's worked, open a command window and: 

    ping wordpress-dev.local.domain

... and you should see four packets of data returned from 127.0.0.1. So this means that your local machine can process requests for the wordpress-dev.local.domain domain name. The next thing, then, is to tell Apache to listen for that domain name and root those requests to the [[WordPress]] folder that you've gitted all the WordPress files into. To do that:

1. Open the file C:\Apache24\conf\extra\http-d-vhosts.conf in Notepad
2. Edit one of the bits of sample Virtual Host config as per the code snippet below (with the path to the actual WordPress location obvs):
3. You might also need to uncomment the line that includes http-d-vhosts.conf in the main httpd.conf file (one directory back up in the Apache config). 


    <VirtualHost *:80>
          ServerAdmin david.gerrard@trovo.co.uk
          DocumentRoot "C:\GIT\Wordpress\WordPress"
          ServerName wordpress-dev.local.domain
          ServerAlias wordpress-dev.local.domain
          ErrorLog "logs/wordpress-dev-error.log"
          CustomLog "logs/wordpress-dev-custom.log" common
    </VirtualHost>



### Getting the permissions right

The next hurdle was getting the directory permissions sorted for the folder that WordPress was in. (I must say, Apache is a LOT better locked down than it used to be in 2003). This problem manifested itself in a big fat 403 error (i.e. "Forbidden - permission denied") when I browsed to wordpress-dev.local.domain.

To unlock the permissions, you need to add an extra <Directory> directive to the Apache config. I put the directory into the http-d-vhosts.conf file right underneath the Virtual Host directive. For speed I copied the default one from httpd.conf, but I realise I may have to go back and edit it later when certain things don't work (e.g. .htaccess address forwarding, for example, which is pretty fundamental to WordPress and everything else these days).

Here's what I put in:

    <Directory "d:/GIT/Wordpress">

        Options Indexes FollowSymLinks

        AllowOverride None

        Require all granted
    
    </Directory>

I've taken the comments out - there are links to the proper documentation in them, i.e.: [[http://httpd.apache.org/docs/2.4/mod/core.html#options]] - which according to the comment I took this from is both "complicated **and** important". Oh joy.

Next error - [[PHP]] didn't have it's MySQL module installed. So at least Apache seems to have stopped barking (for now...)

## Getting .htaccess URL Rewriting to work

I got the basic how to for this from here:

[Enabling mod_rewrite on Windows Apache](https://webdevdoor.com/php/mod_rewrite-windows-apache-url-rewriting#comment-485522)

It's basically a process of:

1. Uncommenting the mod_rewrite line in httpd.conf
2. Editing the extra directory info for the WordPress directory that I added to extras/httpd-vhosts.conf so that AllowOverride is set to all.
3. Restarting apache from c:\Apache24\bin with httpd -k restart

And as if by magic, my local Wordpress site's links all started working. Hurray!


