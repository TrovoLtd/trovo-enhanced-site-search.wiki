## Getting Selenium and the Facebook web driver working.

So cleverclogs here just got the Selenium Webdriver working with PHPUnit and the Facebook Webdriver interface.

This is the main page I referred to: [[https://github.com/facebook/php-webdriver]].

The way I got it going was:

1. Downloaded the all in one [Selenium Server .jar](http://docs.seleniumhq.org/download/) - click the "standalone server" link near the top.
2. Use [[Composer]] to add the following dependencies to your project:
  * PHPUnit/PHPUnit
  * Facebook/Webdriver
