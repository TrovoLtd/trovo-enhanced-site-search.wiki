First things first - since last I looked they've got a bit more explicit about [how a Windows download / install is a little bit different] (http://httpd.apache.org/docs/current/platform/windows.html#down). So rather than overthinking things (or indeed thinking at all) I went to the first link and had a look at [ApacheHaus] (http://www.apachehaus.com/)...

This turned out to be a big mistake, because the ApacheHaus release is built with C++ from Visual Studio 2008, and hence it's not compatible with up-to-date Windows [[PHP]]. So I had to try and take the pigging thing back off my machine. (rmdir /s Apache24).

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

