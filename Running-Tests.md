# Running the unit tests

From the project directory, type:

    phpunit

The tests are located in:

partez/tests

## Some additional information

#### sqlite

When the application runs unit tests, it switches to sqlite so that it can store the data in memory (allows the tests to run faster). This is accomplished with a change in the database.php file in the config folder. If anybody runs in to problems, try installing sqlite.

Here is the documentation used for the database tests:

https://laravel.com/docs/5.2/testing#working-with-databases

### Additional Documentaton

Note, taking a look at the unit tests might give a good idea about how to access data objects in Laravel. For more about this, take a look at: 

https://laravel.com/docs/5.2/eloquent#inserting-and-updating-models