# Some Considerations

##As for any laravel project, when you first start using it you have to run a few command. 

This one reads the composer.json file, deals with the dependencies, and installs everything in the vendor folder:

    composer install

This one gets the latest versions of all the dependencies:

    composer update

In order to keep all your user sessions and other encrypted data (and to get the app to run) you will have to update your .env file with a random string. This command can help you out.

    php artisan key:generate

