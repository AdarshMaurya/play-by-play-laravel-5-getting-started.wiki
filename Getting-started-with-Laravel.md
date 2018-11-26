> # Install Composer 
[https://getcomposer.org/download/](https://getcomposer.org/download/)

**Adarsh:play-by-play-laravel-5-getting-started adarshmaurya$** `php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"`

**Adarsh:play-by-play-laravel-5-getting-started adarshmaurya$** `php -r "if (hash_file('sha384', 'composer-setup.php') === '93b54496392c062774670ac18b134c3b3a95e5a5e5c8f1a9f115f203b75bf9a129d5daa8ba6a13e2cc8a1da0806388a8') { echo 'Installer verified'; } else { echo 'Installer corrupt'; unlink('composer-setup.php'); } echo PHP_EOL;"`

Installer verified

**Adarsh:play-by-play-laravel-5-getting-started adarshmaurya$** `php composer-setup.php`

All settings correct for using Composer

Downloading...

Composer (version 1.7.3) successfully installed to: /Users/adarshmaurya/Playground/play-by-play-laravel-5-getting-started/composer.phar

Use it: php composer.phar


> # Install Laravel and create a project using composer

**Adarsh:play-by-play-laravel-5-getting-started adarshmaurya$** `./composer.phar create-project laravel/laravel --prefer-dist product-service`

Installing laravel/laravel (v5.7.15)
  - Installing laravel/laravel (v5.7.15): Downloading (100%)         
Created project in product-service
> @php -r "file_exists('.env') || copy('.env.example', '.env');"

Loading composer repositories with package information
Updating dependencies (including require-dev)
Package operations: 72 installs, 0 updates, 0 removals
  - Installing vlucas/phpdotenv (v2.5.1): Downloading (100%)         
  - Installing symfony/css-selector (v4.1.8): Downloading (100%)         
  - Installing tijsverkoyen/css-to-inline-styles (2.2.1): Downloading (100%)      
  - Installing symfony/polyfill-php72 (v1.10.0): Downloading (100%)         
  - Installing symfony/polyfill-mbstring (v1.10.0): Downloading (100%)         
  - Installing symfony/var-dumper (v4.1.8): Downloading (100%)         
  - Installing symfony/routing (v4.1.8): Downloading (100%)         
  - Installing symfony/process (v4.1.8): Downloading (100%)         
  - Installing symfony/polyfill-ctype (v1.10.0): Downloading (100%)         
  - Installing symfony/http-foundation (v4.1.8): Downloading (100%)         
  - Installing symfony/event-dispatcher (v4.1.8): Downloading (100%)         
  ...
  ...
  - Installing phpunit/phpunit (7.4.4): Downloading (100%)         
Writing lock file
Generating optimized autoload files
 Illuminate\Foundation\ComposerScripts::postAutoloadDump
 >@php artisan package:discover --ansi
 
 Discovered Package: beyondcode/laravel-dump-server
Discovered Package: fideloper/proxy
Discovered Package: laravel/tinker
Discovered Package: nesbot/carbon
Discovered Package: nunomaduro/collision
Package manifest generated successfully.
 @php artisan key:generate --ansi
Application key set successfully.

> Change the directory to product-service

**Adarsh:play-by-play-laravel-5-getting-started adarshmaurya$** `cd product-service`

> # It shows the list of commands which makes our life easier.
**Adarsh:product-service$** `php artisan`
Laravel Framework 5.7.15
Usage:
command [options] [arguments]
Options:

-h, --help Display this help message

-q, --quiet Do not output any message

-V, --version Display this application version

--ansi Force ANSI output

--no-ansi Disable ANSI output

-n, --no-interaction Do not ask any interactive question

--env[=ENV] The environment the command should run under

-v|vv|vvv, --verbose Increase the verbosity of messages: 1 for normal output, 2 for more verbose output and 3 for debug

**Available commands:**

**clear-compiled** Remove the compiled class file

**down** Put the application into maintenance mode

**dump-server** Start the dump server to collect dump information.

**env** Display the current framework environment

**help** Displays help for a command

**inspire** Display an inspiring quote

**list** Lists commands

**migrate** Run the database migrations

**optimize** Cache the framework bootstrap files

**preset** Swap the front-end scaffolding for the application

**serve** Serve the application on the PHP development server

**tinker** Interact with your application

**up** Bring the application out of maintenance mode

**app**

app:name Set the application namespace

**auth**

auth:clear-resets Flush expired password reset tokens

**cache**

cache:clear Flush the application cache

cache:forget Remove an item from the cache

cache:table Create a migration for the cache database table

**config**

config:cache Create a cache file for faster configuration loading

config:clear Remove the configuration cache file

**db**

db:seed Seed the database with records

**event**

event:generate Generate the missing events and listeners based on registration

**key**

key:generate Set the application key

**make**

make:auth Scaffold basic login and registration views and routes

make:channel Create a new channel class

make:command Create a new Artisan command

make:controller Create a new controller class

make:event Create a new event class

make:exception Create a new custom exception class

make:factory Create a new model factory

make:job Create a new job class

make:listener Create a new event listener class

make:mail Create a new email class

make:middleware Create a new middleware class

make:migration Create a new migration file

make:model Create a new Eloquent model class

make:notification Create a new notification class

make:observer Create a new observer class

make:policy Create a new policy class

make:provider Create a new service provider class

make:request Create a new form request class

make:resource Create a new resource

make:rule Create a new validation rule

make:seeder Create a new seeder class

make:test Create a new test class

**migrate**

migrate:fresh Drop all tables and re-run all migrations

migrate:install Create the migration repository

migrate:refresh Reset and re-run all migrations

migrate:reset Rollback all database migrations

migrate:rollback Rollback the last database migration

migrate:status Show the status of each migration

**notifications**

notifications:table Create a migration for the notifications table

**optimize**

optimize:clear Remove the cached bootstrap files

**package**

package:discover Rebuild the cached package manifest

**queue**

queue:failed List all of the failed queue jobs

queue:failed-table Create a migration for the failed queue jobs database table

queue:flush Flush all of the failed queue jobs

queue:forget Delete a failed queue job

queue:listen Listen to a given queue

queue:restart Restart queue worker daemons after their current job

queue:retry Retry a failed queue job

queue:table Create a migration for the queue jobs database table

queue:work Start processing jobs on the queue as a daemon

**route**

route:cache Create a route cache file for faster route registration

route:clear Remove the route cache file

route:list List all registered routes

**schedule**

schedule:finish Handle the completion of a scheduled command

schedule:run Run the scheduled commands

**session**

session:table Create a migration for the session database table

**storage**

storage:link Create a symbolic link from "public/storage" to "storage/app/public"

**vendor**

vendor:publish Publish any publishable assets from vendor packages

**view**

view:cache Compile all of the application's Blade templates

view:clear Clear all compiled view files