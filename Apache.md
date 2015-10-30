First things first - since last I looked they've got a bit more explicit about [how a Windows download / install is a little bit different] (http://httpd.apache.org/docs/current/platform/windows.html#down). So rather than overthinking things (or indeed thinking at all) I went to the first link and had a look at [ApacheHaus] (http://www.apachehaus.com/)...

Here's the [ApacheHaus downloads page] (http://www.apachehaus.com/cgi-bin/download.plx). It's a case of downloading a .zip, putting it in the root of a drive (I'll go c: and then create symbolic links (mklnk?) to subfolders stored elsewhere, like in my Eclipse workspaces / GIT directories where necessary) and then starting / installing the service from the command line from the bin directory, as per the instructions in the readme that comes in the .zip.

Installing the service adds the server to the Windows services with an Automatic startup type, too. So I should hopefully not have to start it again unless I need to restart.

These are in the readme too:

## Other Command line options:

**Stop Apache** httpd -k stop

**Restart Apache** httpd -k restart

**Uninstall Apache Service** httpd -k uninstall

**Test Config Syntax** httpd -t

**Version Details** httpd -V

**Command Line Options List** httpd -h

Running the version command confirms that the version I've got is 2.4.17, released on 9th October 2015.
