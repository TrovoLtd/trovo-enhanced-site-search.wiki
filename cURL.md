The first thing to know about cUrl is that it's built into GIT, so rather than downloading vague looking exe files from various random-looking contributors on the [cUrl website](http://curl.haxx.se/) itself, I just ran cUrl in the GIT Bash and it behaved fine... 

... if you call 'behaving fine' telling me that I was missing PHP's OpenSSL extension. (Obviously, that was behaving fine, really - it had an understandable error message).

Incidentally, the cUrl command the Modern PHP book lists to install Composer, which is the thing I needed to install PHPUnit was:

    curl -sS https://getcomposer.org/installer | php

This works fine in the GIT bash, once the Open SSL module was enabled (as described in the [[PHP]] page).
