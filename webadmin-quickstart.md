# WebAdmin Quick Start
## Platform setup
After checking out, it's necessary to execute `composer install` in the .../WebAdmin web root folder
( if composer is missing, see https://getcomposer.org/download/ )

## App debugging
A webserver should point its document root to `.../WebAdmin/www` folder.

If there are errors, you should be greeted with Tracy's debug screen. If even that is not the case and you are getting a '500 server error', you have to whitelist [your IP](http://whatismyip.cz/) for debugging in `.../WebAdmin/app/bootstrap.php`. After that it should be more clear what is the problem.

## App initialization
If everything went ok, the web should load up. Hooray! There are no user accounts though and you need to create one by following these simple steps:
* 1. open your server in a browser, for example powa.dev
* 2. go to powa.dev/sign/init
* III. Submit user data for admin account
* Z. You are ready to use the application