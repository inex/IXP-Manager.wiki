We now need to use Doctrine to set up the tables (schema).

## Setting the Application Environment

A lot of the tools in `bin/` make use of `bin/utils.inc` which reads the application environment (`APPLICATION_ENV`) from `public/.htaccess` and this environment should correspond to the section in `application/config/application.ini` that you wish to use (e.g. `production`, `development`, etc).

Even if you plan to set these details in an Apache virtual host configuration, create this `.htaccess` file anyway so `utils.inc` can read the intended environment:

    cp public/.htaccess.dist public/.htaccess

and then edit as appropriate.


## Testing your Doctrine configuration

