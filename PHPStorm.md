Playing with PHPStorm... So I tried to just get the codebase in this project working in PHPStorm from the get-go, but that seemed to be TOO HARD. 

I don't want to dismiss the thing out of hand, though - so I thought I'd set up an empty project from scratch and try and get some Unit Tests running with PHPUnit in the debugger. That's all I ask. It shouldn't be that hard, should it?

So the first thing it asks for when setting up a blank PHP project is for "The Interpreter"... I know that that's what Barcelona fans call Jose Mourinho, but as far as PHP goes I was none the wiser. Turns out that, according to this: [what they meant was the PHP exe](https://www.jetbrains.com/phpstorm/help/interpreters.html). Pointing it at the PHP.exe in my root PHP folder not only got it going, but it also picked up that I had XDebug going on from my php.ini file. So far, so splendid, and all very handy for developing against multiple PHP versions on one box.

I also had an option to add 'include paths' to the project, as well... So I took the opportunity to find out a bit more about them (particularly as getting autoloaders to play nice seems to be a bit of an art-form). So here's a bit about [include paths from the JetBrains site](https://www.jetbrains.com/phpstorm/help/configuring-include-paths.html?search=include), and here's the much more heart-sapping [big bundle of crap about includes](http://www.php.net/manual/en/ini.core.php#ini.include-path) from PHP.net's own documentation. By the looks of things, these are all core directives, so you would need proper access to the ini file of a production machine to be able to set them. So not much use if you're building plugins.

Then I was setup with a project folder containing a folder called .idea, which contained a whole bunch of config. Some of the settings in this config were taken from my previous half-arsed attempt to just get something running quick, in particular a deployment.xml file contained a path to the local Apache server, which I'd entered to just get a project running. So it looks as if the software would _rather_ I just had one root for serving websites from on a dev machine, instead of various virtual http servers running different websites. (I'd rather do the second one...)

Anyway - so far so good - now it was time to try and...

## Set up a Unit Test in PHPStorm

I started off by working through this [tutorial on setting up Unit Tests in PHPStorm](https://confluence.jetbrains.com/display/PhpStorm/PHPUnit+support+in+PhpStorm) - though I ignored the bits about Namespaces for the time being, and kept everything global, with the global namespace. I tried to do it properly test first, too, at first - by setting up a test class, but I think that might be a step too far - who knows, maybe later... So I created a customer class first, created a private variable, and then generated getters and setters for it.

Then it suggested three ways to get PHPUnit up and running with the IDE. The first was "use PEAR", which is a total no-no these days, it seems. The second was "using Composer", which is the way I'd _like_ to do it, because it means you can tie the dependency to PHPUnit to the project with composer.json, and make it easier for people to get the version that's going to work with the project when they fork it. The final one was "use the PHPUnit phar" - which is the one it recommended doing first.

Anyway - eventually I got it working, some tests passing and the debugger running against those tests - but it wasn't exactly elegant... Find out the whole sorry story in: [[PHPUnit in PHPStorm]].

### Namespaces in PHPStorm

So - going back to the Namespaces section - here's a [clear as mud help page about Namespaces in PHPStorm](https://confluence.jetbrains.com/display/PhpStorm/PHP+Namespaces+and+PSR+Support+in+PhpStorm#PHPNamespacesandPSRSupportinPhpStorm-PSR-4support) - what I eventually worked out from it is that there are some Directory Settings in the (not 'Project' any more) Settings configuration (File > Settings). Clicking on the name of the project in the left-hand window exposes the link to open the Directories settings, and these allow you to label directories as source and test directories. Doing so then causes the directory name to appear in the left hand side of the window (under source or test), with a magic "P" next to the directory name. Clicking the P allows you to set the root of the namespace for that directory, and then this can either be added as the root of your namespace by hand in your code, or the IDE will create it for you when you set up a new class...

... **BUT** you still have to autoload the root of the namespace into the composer autoloader (if you want to use that) by editing the composer.json and running dump-autoload. You have to do this for PHPUnit to be able to find classes with those namespaces when you're testing them, if using the composer autoloader, for instance.

### Deploying with PHP Storm

The below describes deploying to WordPress, which is the first plugin I'm getting working. 

The way this project is set up I needed to:

1. Deploy a WordPress plugin to a folder in the wp-content/plugins folder in my local Wordpress instance.
2. Deploy the Core parts of the codebase (i.e. the bits that integrate with the search providers) as a sub-directory of the plugin folder (they're in a completely separate part of the codebase, as they're not specific to any one plugin).

I also need to get the namespaces working between the two parts of the project, too.

Then I need to setup [[Selenium]] tests for the WordPress plugin in the tests folder of the project, too.

So the motherlode of information about these sorts of deployments in PHPStorm is here:

[[https://confluence.jetbrains.com/display/PhpStorm/Deploying+PHP+applications+with+PhpStorm]]

From this, I worked out that...

1. You have to set up a deployment in Settings > Build / Execution / Deployment > Deployment
2. You can create multiple folder mappings for each deployment, but you have to have created the folder structure first.

Then once you've got the mappings correct, you can deploy in a few ways:

1. File by file, (or folder by folder) by right clicking on the file you want to upload in the Project browser and selecting "Upload To..."
    * If you've got the file open in the editor, Tools > Deployment > Upload To XXXX will work for that file, too.
2. Opening the Remote Host Window (Tools > Deployment > Browse Remote Host) and dragging and dropping.

## PHP Storm and Git / GitHub

The main howto is here: [[https://www.jetbrains.com/phpstorm/help/pushing-changes-to-the-upstream-git-push.html]]. The way I first got it working was by committing locally and then using the VCS > Git > Push command, after first setting my GitHub username and password up in Settings > Version Control > GitHub.

## PHP Storm moans about multiple class declarations

This is happening because I'm developing against a local instance of WordPress, and I've set PhPStorm up to reference WordPress as an external library. So now when I deploy my objects to my WordPress plugin, it refers to them there, as well as in the project. Paf! I ought to set it up to ignore them or I'll miss any real warnings. Oh - and I found this by following the advice half way down [this page](https://laracasts.com/discuss/channels/general-discussion/phpstorm-warning-multiple-definitions-exists-for-class) - click in the warning and hit CTRL+B. 