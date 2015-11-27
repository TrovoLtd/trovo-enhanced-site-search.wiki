## Getting Selenium and the Facebook web driver working.

So cleverclogs here just got the Selenium Webdriver working with PHPUnit and the Facebook Webdriver interface.

This is the main page I referred to: [[https://github.com/facebook/php-webdriver]].

The way I got it going was:

1. Downloaded the all in one [Selenium Server .jar](http://docs.seleniumhq.org/download/) - click the "standalone server" link near the top.
2. Use [[Composer]] to add the following dependencies to your project:
  * PHPUnit/PHPUnit
  * Facebook/Webdriver
3. Wire up PHPUnit as described in the [[PHPUnit in PHPStorm]] page.
4. Use the code from this page: [[http://codeception.com/11-12-2013/working-with-phpunit-and-selenium-webdriver.html#.VliQ478qCT8]] to setup a WebDriver object that opens FireFox and browses to a URL with it.

Note - I also had to add "use" statements at the top of the example code for:

    use \Facebook\WebDriver\Remote\RemoteWebDriver;
    use \Facebook\WebDriver\Remote\WebDriverCapabilityType;

... and first off I got an error, because I hadn't enabled PHP's Curl module. Again, just a matter of uncommenting the correct line in php.ini. 

Then I started the Selenium server (after CDing to the folder I'd put it in, of course): 

    java -jar selenium-server-standalone-#.jar

And it worked!

Hurray!