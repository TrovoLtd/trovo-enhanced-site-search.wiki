**OK so the deal with Eclipse is that I tried to get it running for a couple of days, and it just didn't want to play...**

The showstopper was trying to get Unit Tests running under a debugger in the IDE itself. Though it seems debugging Unit tests is just too hard full stop in PHP... Obviously it's possible, but seemingly not in any kind of straightforward way - I haven't found anything about it on the PHPUnit website itself, though, which is a worry.

Anyway - the Eclipse / MakeGood based way of doing it, as described below, just doesn't work. And reporting the issue on the MakeGood GitHub didn't get any kind of response in a whole week - so it seems to be **DEAD**.

Onto the next IDE. Trying JetBrains [[PHPStorm]] next, which costs, but it's a per-seat license, so I want one that I can pay for once and run on my desktop and laptop.

I'll keep the below in the Wiki in case anyone else is falling down the same rabbit hole I did... They may search for things, find this and then learn from my mistake. Plus I may resurrect it one day if anyone ever gets back to me...

My laptop is the more up-to-date machine as it has Eclipse Luna on it. Is it worth moving to Mars? It might be, but I'll do that on my desktop first when I nuke it (once I've got a dev env properly set up for PHP etc).

First things first... I updated Luna to Service Release 2 (4.4.2).

## Install the PHP Development Tools (PDT)

Then it was just a matter of using Help > Install New Software, selecting "All Available Sites" and searching for PHP Development Tools... which caused it to find the same plugin four times. Nice! Better than not finding it once.

And that went on like that... Easy.

## Get the source code

GIT is built into Eclipse. There's a GIT view of the world in Eclipse, accessible in the top-right hand corner (the same place where you toggle between PHP and Java). Plus you can also create a fresh PHP project and then Import from GIT (right click on the project and import). 

However, the hurdle I fell at here was that I hadn't checked the actual project files into GitHub as I hadn't got to the precise stage I'm at now - i.e. locking the developer machine spec down a bit better. (Of course, this seems a bit like the cue for a theoretical discussion about whether one should be too prescriptive about the machine spec - clearly in an Open Source project one probably shouldn't... However I'm going to save thinking about that for another day...)

So - time to go to the other machine and check the project in. (It's a Kepler project, though, and this is Luna, so heaven knows what's going to happen...) Oh lordy it worked fine.

## Add External Libraries for Composer packages

When [[Composer]] is used to add external dependencies to the project, these are put into a directory called vendor, and the binaries into vendor/bin. As the project depends on this, it needs to be added as a project property by:

1. Right clicking on the project and selecting properties.
2. Clicking PHP > Include Path
3. Adding vendor/bin as an External Directory

## Getting a debugger working

The first decision is XDebug versus Zend Debugger. A quick look showed that they have very similar functionality, so I picked XDebug based on alphabetical order. :)

Then you're back into the same Windows versioning issue you get with the main installation of PHP... (I.e. you need to pick versions that were built using the same C++ compiler - mine was the VC11, 64Bit, PHP 5.6, Thread Safe Version with a bag on the head, woofers and tweeters and slimline salad dressing).

Then I remembered that XDebug has the totally awesome [paste Your phpInfo() output into a form for instructions page](http://xdebug.org/wizard.php). So I did that. And then after saying it was totally awesome it bit me in the arse! The line it asked me to paste into php.ini was wrong... it should have been:

    zend_extension = php_xdebug-2.3.3-5.6-vc11-x86_64.dll

... but the wizard put an "ext\" before the name of the DLL file. Anyway - I knew it was working because the debugger started working in Eclipse when you ran something from the CLI (right click on the PHP file name, select Run As > PHP CLI...)

## Getting nicer looking Unit Tests to work

It didn't take too long to conclude that the command line interface for PHPUnit is a pain. So it was time to try [getting PHPUnit Tests to run in Eclipse](http://blog.loftdigital.com/running-phpunit-tests-in-eclipse-pdt). Most of the pre-requisite bits of setup had already been done - and I'd tried to do this on my other machine before but failed at the phpunit.xml part because my copy of PHPUnit was woefully out of date. 

However - still didn't bloody work. It fell over because it couldn't find a class:

    Fatal error: Class 'PHPUnit_Util_Configuration' not found in C:\eclipse\eclipse\plugins\com.piece_framework.makegood.stagehandtestrunner_3.1.1.v201409021510\resources\php\vendor\piece\stagehand-testrunner\src\DependencyInjection\PHPUnitConfigurationFactory.php on line 70