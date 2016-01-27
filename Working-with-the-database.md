
Migrations are used to set up the database. We can also use seeds to populate databases, which is useful, since it enables all of us to use the same data for testing. 

## Some Common Tasks

To run all the migrations:

    php artisan migrate

To rollback your latest migration:

    php artisan migrate:rollback

To delete all the database in your database:

    php artisan migrate:reset

To create a new migration:

    php artisan make:migration create_table_name_table


See https://laravel.com/docs/5.2/migrations for more details