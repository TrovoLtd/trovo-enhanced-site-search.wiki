## Getting it

I used Git rather than the official Subversion repository that Wordpress is in. Someone's kindly set up an every 15 minute clone from WordPress's svn to here: [[https://github.com/WordPress/WordPress]].

I made sure I cloned the version that the site I'm supporting is currently running in Live. So from now on, I update all plugins etc on my dev machines, then on my staging machine, and finally on the live server, to keep them all consistent.

So they store all the versions of WordPress as branches in their GitHub repository. At the time I did this, I was on 4.3.1, so I went for the 4.3 branch with this command in the Git Bash (which I'd opened from the folder I wanted to put WordPress in...

    git clone https://github.com/WordPress/WordPress.git -b 4.3-branch 

... and about 22,000 or so files later, there it was.

## Getting the local copy running properly in Apache

The next bit of fun was to try and get a Virtual Host for WordPress running in Apache. The underlying principle of this is to:

1. Edit the hosts file on my dev machine to map a local domain name (e.g. wordpress-dev.local.domain) to 127.0.0.1 (i.e. the "home" IP address).
2. Set up a virtual hosts file to listen for requests for wordpress-dev.local.domain and map them onto the root of the folder I'd just cloned WordPress into.
3. Browse to wordpress-dev.local.domain - and lo and behold it should be there...

As this is an [[Apache]] thing, basically, I've noted it on the [[Apache]] page.

Then the next thing was getting the MySQL PHP Extension switched on. Dead easy - just uncommenting another PHP extension as described in the [[PHP]] page.

Finally - setup a MySQL account and an empty database for it, give the account permissions over the database (I selected all for dev, which was probably a bit too much), browse to the Wordpress site and run the setup. Really easy.