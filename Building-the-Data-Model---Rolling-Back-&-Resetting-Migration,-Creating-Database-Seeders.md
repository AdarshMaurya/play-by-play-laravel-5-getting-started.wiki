## Rolling Back, Resetting & Refreshing Migration

So right now we’ve run our migrations, we have these two tables in the database, and that’s great, we can move forward with our project, but I want to take some time to show you some other features that are built in to Laravel that help you manage these on a continuous basis. So we have these two tables that were part of a single migration and so sometimes you might want to roll back that migration, right? So the Artisan toolkit offers a way to do that. So if we actually want to go pull that back down, go back one migration, which is in this case is actually just one step anyway, we can run PHP Artisan migrate and then add rollback. There’s a separate command in there called rollback, and when you run that it will actually go through and remove those migrations. Before you execute the command below make sure you do have your servers running.
```console
Adarsh:product-service adarshmaurya$ php artisan migrate:rollback
Rolling back: 2018_11_26_234437_create_descriptions_table
Rolled back:  2018_11_26_234437_create_descriptions_table
Rolling back: 2018_11_26_233429_create_product_table
Rolled back:  2018_11_26_233429_create_product_table
```
It just goes back one step and gets rid of them. There’s another alternative which is reset. Reset is going to be rollback forever. 

So rollback is just going to be one at a time. Reset’s going to take you all the way back.

Let's migrate our database again.
```console
Adarsh:product-service adarshmaurya$ php artisan migrate
Migrating: 2018_11_26_233429_create_product_table
Migrated:  2018_11_26_233429_create_product_table
Migrating: 2018_11_26_234437_create_descriptions_table
Migrated:  2018_11_26_234437_create_descriptions_table
```
So if we migrate our database again, we’ve created our tables, we can actually do PHP Artisan `reset`, and that’s going to get us PHP Artisan migrate reset, that’s going to take us all the way back.
```console
Adarsh:product-service adarshmaurya$ php artisan migrate:reset
Rolling back: 2018_11_26_234437_create_descriptions_table
Rolled back:  2018_11_26_234437_create_descriptions_table
Rolling back: 2018_11_26_233429_create_product_table
Rolled back:  2018_11_26_233429_create_product_table
```
So, for our demonstration is difficult because we only have one migration that we’re dealing with, but that’ll take you all the way back, and if you want to go all the way back and then build right back up to where you need to be, there’s an additional one called `refresh`, that will do that for you. 
```console
Adarsh:product-service adarshmaurya$ php artisan migrate:refresh
Nothing to rollback.
Migrating: 2018_11_26_233429_create_product_table
Migrated:  2018_11_26_233429_create_product_table
Migrating: 2018_11_26_234437_create_descriptions_table
Migrated:  2018_11_26_234437_create_descriptions_table
```

So when we run it, we’ve already reset, we’ve already rolled back, it says there’s nothing to migrate, or nothing to roll back, and then it actually has migrated our tables again. 

So we mentioned a little bit about seeds, seeding the database.
These are pieces of infrastructure that are part of the project that let you actually define some pre-data that you want to be inside the database whenever you’re actually either deploying the code or for testing purposes. 

I usually use them, especially when I’m building a service, I build them to seed the database with a lot of values that I might need, so that I can, again, testing the service really quickly. So Artisan has some commands that you can use to help us generate those seeders, which we’ll run right now. 

So again, we can do PHP Artisan. We go into our make namespace, and then we look for a seeder and so all we need here is just to name the seeder, so we’re going to do a product table seeder. So because the products are kind of the key of all this, I just want to make sure that we can put a few values in there.

```console
Adarsh:product-service adarshmaurya$ php artisan make:seeder ProductTableSeeder
Seeder created successfully.
```
So we run that and it says seeder created successfully. We can go look at our code and go see those. So inside of that `database` directory, there’s migrations, which we’ve been looking at, but there’s also a `seeds` directory, and inside here we have our `ProductTableSeeder`. So this is included in the project, but as of right now is not actually active, it’s not doing very much.
```php
<?php

use Illuminate\Database\Seeder;

class ProductTableSeeder extends Seeder
{
    /**
     * Run the database seeds.
     *
     * @return void
     */
    public function run()
    {
        //
    }
}
```
 So there’s a class that already exists in the project, whenever you install it, called `DatabaseSeeder`, and inside here there’s a run method, and you can see that it comes stock with a commented out command to actually run a user `TableSeeder`. And what we want to do is just include ours. So we created a `Product TableSeeder`. 
```php
<?php

use Illuminate\Database\Seeder;

class DatabaseSeeder extends Seeder
{
    /**
     * Seed the application's database.
     *
     * @return void
     */
    public function run()
    {
        // $this->call(UsersTableSeeder::class);
        $this->call(ProductTableSeeder::class);
    }
}
```

And that run function is what’s going to be called when you’re doing the `reset` Or the `refresh` rather? 

Yes, so whenever you’re actually using the command line to run your seeds, there’s a separate db namespace that you can actually say okay I want to run the seed method to actually go in and put the data in there. So when you do `refresh` you can actually include an extra option that would like force it to go in and say run, kill everything back down to nothing, go to right back up and include the seeds that are configured. But anything inside of the run method, inside of this database seeder class is just going to run. So this is kind of way to control what’s going to happen. 

So right now we’ve created our `ProductTableSeeder` class. It’s currently empty, but we’ve told the framework that we want it to run whenever we run our seed method. And so what we want to do is just populate it with a little bit of code that will help us actually build some value. 

I’ve just included some values for our run method within our product table seeder that will go through and populate the database with a few pre-built products for us. 
```php
<?php

use Illuminate\Database\Seeder;

class ProductTableSeeder extends Seeder
{
    /**
     * Run the database seeds.
     *
     * @return void
     */
    public function run()
    {
        $products =['beats', 'meats', 'greets'];
        array_map(function($name){
          $now = date('Y-m-d H:i:s', strtotime('now'));
          DB::table('products')->insert([
            'name' => $name,
            'created_at' => $now,
            'updated_at' => $now,
          ]);
        });
    }
}
```

If we take a look at what’s been included here, we’ve just got an array that we’ve said is products variable that includes three product names. We have beats, meats and greets. And then we have an array map method that’s just going to go through and iterate over that array and then create the data inside of the database. And so when we take a look at what that method actually does, we’re creating a timestamp that is for now, so that we can put that in. And then we’re actually just putting the name in. So what it’s going to do when we run this, is it’s going to go through, it’s going to loop through this, go through all three of the values in our array, and it’s going to make three insert statements in the database and we should see beats, meats, greets. 

```console
Adarsh:product-service adarshmaurya$ php artisan db:seed
Seeding: ProductTableSeeder
Database seeding completed successfully.
Adarsh:product-service adarshmaurya$ 
```
Please note if there is an exception try running `composer dump-autoload`
```console
Adarsh:product-service adarshmaurya$ ../composer.phar dump-autoload
Generating optimized autoload files
> Illuminate\Foundation\ComposerScripts::postAutoloadDump
> @php artisan package:discover --ansi
Discovered Package: beyondcode/laravel-dump-server
Discovered Package: fideloper/proxy
Discovered Package: laravel/tinker
Discovered Package: nesbot/carbon
Discovered Package: nunomaduro/collision
Package manifest generated successfully.
```
So to make, to actually run a seeder, just by itself, you do PHP Artisan db namespace and then seed, and then what this is going to do is it’s actually just going to go through and run everything that’s inside of the database seeder so you can see that it said seeded, product table seeder, and if we go back and look at our database, you can see that we have our products table and we’ll look at the content and you can see here that we have beats, meats and greets already in the database. 

The thing that’s different about this than with the migrations is that every time you seed it always inserts. If you want it to be more complex, if you wanted it to be aware of what data’s in there and decide if it should include them or not, you can certainly use this db, it’s a facade inside of Laravel to check to see okay, I want to see is there already a product called beats? If there is don’t insert another one, but as it is right now we could run that command several times and what we would have is many records with those exact same values in them. 

So one of the other downfalls of just doing PHP Artisan db seed is that it’s just going to run everything that’s been configured inside of that main database seeder. If we decided, for instance, that we didn’t want to seed product data every time we seeded, we could remove this, 

```php
<?php

use Illuminate\Database\Seeder;

class DatabaseSeeder extends Seeder
{
    /**
     * Seed the application's database.
     *
     * @return void
     */
    public function run()
    {
        // $this->call(UsersTableSeeder::class);
        //$this->call(ProductTableSeeder::class);
    }
}

```
This call to say okay every time we run the database seeder, run the product table seeder as well, we could remove that, but we could tell the command line itself that we actually want to run specifically that class.

```console
Adarsh:product-service adarshmaurya$ php artisan db:seed --class=ProductTableSeeder
Database seeding completed successfully.
```
So we can add an option that’s called class to the db seed method. And then we’ll just tell it which class we want, which is `ProductTableSeeder`. So now when we run that guy, should have six.

```console
Adarsh:product-service adarshmaurya$ php artisan db:seed
Database seeding completed successfully.
Adarsh:product-service adarshmaurya$ php artisan db:seed
Database seeding completed successfully.
Adarsh:product-service adarshmaurya$ php artisan db:seed
Database seeding completed successfully.
```

So we already had the three main ones in there, we had beats, meats and greets one time, and then we ran the seed again and we said run only this particular class, and so if we decided that we wanted to run the main seeder over and over and over again, we would not see multiple records now, because it’s not included in the actual primary seeder. So the `class` method is good, it lets you kind of fine-tune what seeders you want to run. If you want to let them run all the time, you would just include them in that main `DatabaseSeeder` class, and then if you needed to be more sophisticated about when you want the data to show up, how you want it to be in there, whatever, you’d have to build some more logic inside of the seeder itself. 

>A quick point about that is that whenever you do the Artisan command to refresh the database and you tell it you want it to seed, it’s going to try and seed only the ones that are configured inside of the main DatabaseSeeder class, so right now that would not work for us because we don’t actually have our seeder built into the main one.

It’s a lot about seeding, but it’s a cool tool. I don’t, like I said, I only use it for development, if I’m building an API and I want thousands of records, so I can kind of check and see how it’s working, is it working well, that’s when I’ll use it. I very rarely use it to actually put production data in the database. But there are people that do that and that’s totally your call. Cool.

## Creating Models

So now that we’ve spent a lot of time making sure the database is all configured and we have all the migrations all ready to go, we’ll shift over and spend a little bit more time in the code. So we’ll start off by building some models that will work with the database tables that we’ve created. 

So we’re going to build a product model and a description model and we’re going to be using Artisan to build those as well. 

One of the first things that we need to do though, just like we deleted the default migrations that came with Laravel when we installed it, there’s also a user model that’s been installed that we don’t need any longer. 

```console
Adarsh:product-service adarshmaurya$ rm -f app/User.php
```

So we’ll delete that guy first. Now if we go take a look at our App directory in our project you can see that we don’t have any models configured right away. So we’ll jump back over to the terminal and then we’ll use Artisan to generate a couple models for us. 

So we’re going to use that `make` namespace again. So PHP Artisan `make` and in this case we’re going to use the `model` command. So this one only takes the one argument that just tells it what’s the name of the model we want. So we’ll do one for `Product`. And then we’ll do one for `Description`.

```console
Adarsh:product-service adarshmaurya$ php artisan make:model Product
Model created successfully.
Adarsh:product-service adarshmaurya$ php artisan make:model Description
Model created successfully.
```
Now when we go over and take a look at our project again, you can see now that we have a couple classes in the root of our App directory. We have our `Description` model and we have our `Product` model. 

So, for the sake of our project, we don’t need to do a lot to change these models because there’s a lot of default behavior that’s baked into the core Eloquent model that do a lot of work for us. 

> One of the things that’s already baked in is that it attempts to decide what the database table is that you might be using based on the name of the class itself. 

> So in this case, because our database tables are descriptions and products, and we have a model called product and description, it’s already going to assume that we’re using the lowercase pluralized form of the model, so we actually don’t make a declaration for that. However, if we were using a different database table that was not the automatically inferred version of that, we could add some attributes here to help direct the model to the correct database. 

> So, for the most part, we don’t need to make any adjustments to these models to get stock behavior, but what we want to do now is we actually want to make sure that these models know about those relationships that we configured. 

So the first thing that we’re going to do, is we’re going to tell the product model what we need to do to define the descriptions relationship.

So in order to do that we just need to add a quick method, a quick public method to the `Product` model. And the name of this method is going to be `descriptions()`. And so what this method’s job is is to define the relationship with descriptions. So one of the built in features of Eloquent is that they have these relationship objects already built in, so there’s a very handy syntax that we can just say the descriptions simply need to return an object called has many.

So this has many object is doing a lot of work for us, but all we have to do is pass in one parameter which tells the ORM which other model is actually the relationship with. So to do this, we could use some PHP syntax to make sure that we’re just saying description class and this shorthand that I’m using here is something that showed up in PHP 5.5. And so it basically just turns into a string that is the entire namespace and class name of that class. But it’s shorthand, it’s a lot shorter to do this. So we just do description colon colon class and that will turn into the full path for the description class.

Description is just a keyword? It is a class in the App namespace. It is the other model. But it has to be named descriptions? Where does that get referenced from? How does it know that `Descriptions` is going to return an object?

 So if we work our way in and then back out, `Description` is the actual class name in the namespace App, so it shares the namespace with the current model, which is `Product`. And what we basically want to do is we want to pass a string that is the namespace path for the `Description` model so that Eloquent knows which model to assign to that relationship for has many, and then this `Descriptions` method itself on the `Product` model is going to return the relationship object.There’s a lot more sort of magic to how Eloquent works, that you could spend an entire afternoon kind of learning about that, but the thing that you want to remember is that it just is a relationship object that’s being returned, it’s not actually doing any sort of math or returning the actual collection itself at this time. It’s simply making a reference to the `descriptions()` method being a kind of a pointer to the relationship that it has with the `Description` model.
 
```php
<?php

namespace App;

use Illuminate\Database\Eloquent\Model;

class Product extends Model
{
    public function descriptions(){
      return $this->hasMany(Description::class);
    }
}
```

So this is the one way relationship from `Product` to `Descriptions`, and again we just need to pass in the path to where the ORM can find the other model that needs to have the other side of the relationship. 

But this is only one way. So to build the counterpart to this, what we want to do is we want to go into the `Description` model and we want to create a public method that’s called `Product`, singular because it only belongs to one product and in this similar case here, we want to do this belongs to and then here we’ll pass in, much like we did on the other side, the `Product` class. 
```php
<?php

namespace App;

use Illuminate\Database\Eloquent\Model;

class Description extends Model
{
    public function producy(){
      $this->belongsTo(Product::class);
    }
}
```

So now we’ve configured both sides of the relationship such that if we have in our possession a `product`, we can get all of its descriptions and if we have ourselves a `description`, we can get its corresponding product.

So it’s very lightweight on the syntax side, and like I said there’s a lot of like internal plumbing that’s going on to make it work, and right now this is kind of what we need to just move forward. Does it make sense? Makes sense. Cool.

## Creating Routes

We’ve built our two models and we have our relationships configured, our basic relationships, we can actually get to making the application work.

So we don’t have to do too much more to the actual application to make it function. So the next thing that we’ve got to do is we’ve got to be able to tell the application what to do when it receives an http request. So for that, what we’ll need to do is we’ll need to configure some routes. 

So inside of our http directory and namespace, there is a routes.php file and so this is the place that we just go to create all the routes that we need for the actual application itself. To kind of get started we have Laravel gives you by default this basic route path, which is when you run the application you can go to just the route path and you’ll see this welcome screen. 

We’ll leave that alone for a minute. We’ll start building some things outside of it. So in order to build a route, you can use this route facade that’s built into Laravel and you just kind of tell it what method you’re looking for, so you can do like GET, you can do POST, you can do PUT, you can do all of the http verbs to let it know what types of requests to look for. 

So in this particular case we can just build a route method and for the moment let’s just make it be for products and in order to get it working, at a bare minimum, you can include what is a called a closure, so basically any request that comes to the application for slash products is going to attempt to return the results of this closure and the closure itself can be as something as simple as just returning the results of a model query. It doesn’t have to do anything crazy. So at a bare minimum we can get this application to return a list of all of the products that are configured in our database already.

```php
<?php

/*
|--------------------------------------------------------------------------
| Web Routes
|--------------------------------------------------------------------------
|
| Here is where you can register web routes for your application. These
| routes are loaded by the RouteServiceProvider within a group which
| contains the "web" middleware group. Now create something great!
|
*/

Route::get('/', function () {
    return view('welcome');
});

Routr::get('products',function(){
  return App\Product::all();
});

```

So what we’re telling the application to do now is that okay we’ve got our products route, any GET request to the products route should return the full collection of all of the products that are in the database and what we’re using is we’re using the product model and there’s an all method that sits on top of that so that’s some of that Eloquent magic that’s kind of baked in there. 

Kind of like a select all query. Correct, that’s exactly what that one is. That one is just get me everything that you’ve got and it has some default behavior that will attempt to try and paginate the results for you so that you don’t. 

Oh really? So you don’t like blow up the application if there’s millions of records but by default this all is basically exactly that. Select * from table and return all the results. 

So if you were to hit that from a web just a browser, is it going to return any kind of formatted list or anything or is it just going to be like PHP objects?

> So that’s actually something great that’s built into Laravel is that if a route simply returns say a collection from Eloquent, then it will turn it into JSON by default. 

> So if you actually want HTML, you can create view objects and return those responses, but by default it tries to help make sure that your development speed is much faster so it’s going to carry the opinion that this collections object that gets return needs to be serialized down to JSON. So if you actually went to this route right now in a browser or even in something like Postman it will return a JSON collection of all of the products that are in the database. 

Great. Do you want to try it out? All right, let’s check it out. Cool. So in order to get it so that you can access it, I’m going to start a small web server that’s going to serve the project. 
```console
Adarsh:product-service adarshmaurya$ php artisan serve --host=192.168.0.6
Laravel development server started: <http://192.168.0.6:8000>
```
So to do that, we just do PHP Artisan serve and then I’m going to tell it to serve from a host name that is local to my machine so that way you can access it from across the network. So now if you actually, do you have your Postman? 
```http
http://192.168.0.6:8000/products
```
So inside of Postman, so right now we just have products. So you can actually run a `GET` request here and it should pull up the nine products that we’ve got in the database.

```json
[
    {
        "id": 1,
        "name": "beats",
        "created_at": "2018-11-27 21:48:56",
        "updated_at": "2018-11-27 21:48:56"
    },
    {
        "id": 2,
        "name": "meats",
        "created_at": "2018-11-27 21:48:56",
        "updated_at": "2018-11-27 21:48:56"
    },
    {
        "id": 3,
        "name": "greets",
        "created_at": "2018-11-27 21:48:56",
        "updated_at": "2018-11-27 21:48:56"
    },
    {
        "id": 4,
        "name": "beats",
        "created_at": "2018-11-27 22:00:02",
        "updated_at": "2018-11-27 22:00:02"
    },
    {
        "id": 5,
        "name": "meats",
        "created_at": "2018-11-27 22:00:02",
        "updated_at": "2018-11-27 22:00:02"
    },
    {
        "id": 6,
        "name": "greets",
        "created_at": "2018-11-27 22:00:02",
        "updated_at": "2018-11-27 22:00:02"
    },
    {
        "id": 7,
        "name": "beats",
        "created_at": "2018-11-27 22:01:16",
        "updated_at": "2018-11-27 22:01:16"
    },
    {
        "id": 8,
        "name": "meats",
        "created_at": "2018-11-27 22:01:16",
        "updated_at": "2018-11-27 22:01:16"
    },
    {
        "id": 9,
        "name": "greets",
        "created_at": "2018-11-27 22:01:16",
        "updated_at": "2018-11-27 22:01:16"
    }
]
```

So that’s coming just directly from the seeds file, it’s all formatted in a JSON array? Yep. So these are the data records that the seeder put into the current database that we’ve got. But now we’re actually hosting the application. There’s a route configured to get you a collection of all of the products, so we can kind of start to see the application start to do work for us. 

So the next thing that we want to do is so whenever I’m building these routes I like to reference them in other parts of the application. So if I’m building some pads or I want to actually return a fully qualified URL for a particular resource, I want to be able to do that without hard coding those values. 

So one of the things you can do inside of Laravel when you’re configuring these routes is that you can actually include a couple parameters or a couple options that will help make this process work. So in order to do that, you can just include, instead of it just being the route path name and then a closure you can include everything inside of an array with some key value pairs and then the final item in the array should be the closure.

So here we can include one that’s called as and then you can come up with a name for it, so we can just call this like products. 

```php
<?php

/*
|--------------------------------------------------------------------------
| Web Routes
|--------------------------------------------------------------------------
|
| Here is where you can register web routes for your application. These
| routes are loaded by the RouteServiceProvider within a group which
| contains the "web" middleware group. Now create something great!
|
*/

Route::get('/', function () {
    return view('welcome');
});

Route::get('products',[
  'as' => 'products'
  function(){
    return App\Product::all();
  }
]);
```

And so now, if I ever need to reference this route anyplace else in the application, I can just use there’s a built in method that’s just called route, and it accepts a parameter that is this keyed name and it will actually just go and try and build that route for you for whatever the value actually is and then give you the full URL instead of constantly trying to like work with just the paths themselves. Right? So if this route actually changes, the other part of the application won’t need to be updated, as long as it keeps the same name. 

So I use the naming inside of these routes as just a way to keep my brain straight as far as like what I’ve built and what it’s actually doing. So we have a name, we have one that’s called products and it’s returning all of the product collection that’s inside here. 

Something else that’s pretty common to do is that you might want to build route groups. So route groups just let you kind of collect individual routes and assign some kind of blanket default behavior to them. 

So in this case, what we’re actually looking to do is you know, we want all of our API end points to live underneath this API sort of directory in the URL so we can go through and we can add we could say okay well, for each of these routes we want it to be `api/products` and we could build more routes like that. But we don’t really need to do that because we actually have these route groups available to us. 

So here, much like building a GET, a PUT, or a POST, you can just do route group and this is going to accept an array of arguments and then return and have a closure as well, and so the closer just’s how we kind of tell it what to do next, and so whenever we put our route inside of this closure, this route group is now encapsulating the previous route that we put in, right? So since our requirement is that we want the actual route itself to have the prefix of like slash API then slash products, we can use a prefix keyword in our options here, and we’ll just put API. So now our previous route has not changed, it’s still the exact same that it was before, but now in order to access this route, we won’t just do slash products, we could do slash API slash products.
 
```php
<?php

/*
|--------------------------------------------------------------------------
| Web Routes
|--------------------------------------------------------------------------
|
| Here is where you can register web routes for your application. These
| routes are loaded by the RouteServiceProvider within a group which
| contains the "web" middleware group. Now create something great!
|
*/

Route::get('/', function () {
    return view('welcome');
});

Route::group(['prefix' => 'api'],function(){
  Route::get('products',[
    'as' => 'products',
    function(){
      return App\Product::all();
    }
  ]);

});


Route::get('products',[
  'as' => 'products',
  function(){
    return App\Product::all();
  }
]);

```
So why don’t you give that a try and see how it works? Nice. Same results. Great. So there’s some other things that these groups let you do. 

> There’s some other sort of internal infrastructure to support things called middlewares inside of Laravel. And middlewares are kind of ways to apply you know you might want to check for authentication, you might want to manipulate the incoming request and these route groups give you a great way to kind of do that for buckets of routes themselves instead of going through and manually adding them to each of them. So, for instance, instead of it just being slash API we might have like slash admin, that’s where we have all of our administrative stuff, and we might need a way to say all of the routes inside of this admin group need to make sure that the people who are accessing them are logged in and have an admin role. 

>The real value of the groups are to help you apply like bulk policy to multiple routes. 

So even though we’re only going to have a couple routes in our project, it’s still good to use and still good to consider how it might be useful. Now we’ve got our products route wrapped in this route group that says okay the prefix is going to be API and what we want to do is we actually want to make sure that this is even working correctly. 

So we’re going to kind of broach a little bit of the testing that’s included in the framework, so let’s just write a very basic test that’s going to make sure that this route is actually functioning the way that we’d hoped to.

So when we go into our project here, we can go down to the tests directory and you can see that there’s already an example test that’s been configured, and this test is just out of the box, it should always pass because we haven’t actually changed the framework, but it just basically checks to see that whenever the test engine visits the route path, that it actually sees the view that is included in the project which just has that response pf 200. 

So what we’ll do in order to make our test function is that we’ll just duplicate this test and then we’ll just say test products list. We just want to bring it back down to something very basic, we want to start talking about the HTTP verbs are. 

```php
<?php

namespace Tests\Feature;

use Tests\TestCase;
use Illuminate\Foundation\Testing\RefreshDatabase;

class ExampleTest extends TestCase
{
    /**
     * A basic test example.
     *
     * @return void
     */
    public function testBasicTest()
    {
        $response = $this->get('/');

        $response->assertStatus(200);
    }

    public function testBasicExample()
    {
       $this->visit('/')
            ->see('Laravel 5');
    }

    public function testProductList()
    {
      $this->get(route('products'))
           ->assert(ResponseOk());

    }
}
```

> We configured a GET route, for our path, so we want to say GET and then for the parameter that we pass into this GET method, this is where we actually want to use our route method. So we named our route, right now it’s just `products`, so as we pass that into the GET method in our test case, we can just say route and then put products in there and then what this is going to do is it’s actually going to perform sort of a psuedo HTTP request against the application, and then we can add some assertions against that to see if it actually came up okay. 

So instead of saying See something, cause we’re not actually going to see a response, right now let’s just make sure that the response is okay. So is `see` just for when it’s returning a view? 

So `see` is some that method is kind of some helpful sugar in the framework that actually there’s like a crawler, like a DomCrawler that’s been included in the project and it starts to go in and actually investigate and try and figure out you know what all’s in there. But the framework itself is trying to give you a lot of shortcuts so you don’t actually have to go find a DomCrawler, tell it what to look for, tell it how to make sure that the assertion’s going to work correctly, so it makes testing go really, really fast. That’s great. There’s a lot of those built in to the framework and those are some new enhancements that came out with 5. 

So now we can actually, we’ve got our test built, we’re going to go and we’re going to pull down the route for products, which will actually be API slash products, but again we don’t have to tell it to do that, we’re just going to say access this route by name, and then it’s going to go perform that request and then when it comes back it’s going to check to see if the HTTP response status code is 200. 

So we’re in good shape, right? So our application is working. You’ve seen it visually work, and we now have some automated tests to let us know that it’s functioning correctly.

## Creating Controllers

So we have a basic route set up, we know that we can pull down the entire collection of products that are in our database, and we’re doing so by going to a specific path that’s API products. 

What we want to do now is we want to take that logic out of the routes file, cause right now we’re just using those closures to do all the sort of logic and make sure that we’re actually returning those model entities the way that they need to. That’s not really, you know, a great place to put things permanently. But like I said, when you’re getting started, trying to get a project up and going, it’s a really fast way to make sure that the routes are working correctly. 

Some people actually, you know, if they build simple models and they have a simple basically like CRUD application, they’ll just leave them in the routes file and never use controllers at all. And that’s okay. 

But for the sake of this, I’d like to get us into using controllers, so what we’re going to do now is let’s create a couple controllers. We’ll use the command line again to do that. 

So we’re going to use PHP Artisan and then we’re going to get in our make namespace again, and as you might imagine, there’s a controller command and so here, just like the other ones, the other commands that we used to generate code, we just need to pass in one parameter that tells us what the name of the controller should be. So let’s create a `ProductController`. 

```console
Adarsh:product-service adarshmaurya$ php artisan make:controller ProductController
Controller created successfully.
```

And then, let’s also create a product description controller that will be responsible for the relationship between the descriptions that belong to specific products. 

```console
Adarsh:product-service adarshmaurya$ php artisan make:controller ProductDescriptionController
Controller created successfully.
```
> Please note With Laravel 5.2, the above code used to generate the stub with some extra codes in it but with Laravel 5.3 it consists only the plain stub.

> You had to explicitly pass a --plain to opt out of the stubbed methods. As of Laravel 5.3 and above, you need to add --resource in order for it to stub those methods and it defaults to the plain version:

```console
Adarsh:product-service adarshmaurya$ php artisan make:controller ProductDescriptionController --resource
Controller created successfully.
Adarsh:product-service adarshmaurya$ php artisan make:controller ProductController --resource
Controller created successfully.
```

So we’ve created those successfully and now if we go back and look at our application, we go into the App directory, we go into the HTTP directory, and now the controllers directory, and you can see now that we have a `ProductController` and we have a `ProductDescriptionController`. 

```php
<?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;

class ProductController extends Controller
{
    /**
     * Display a listing of the resource.
     *
     * @return \Illuminate\Http\Response
     */
    public function index()
    {
        //
    }

    /**
     * Show the form for creating a new resource.
     *
     * @return \Illuminate\Http\Response
     */
    public function create()
    {
        //
    }

    /**
     * Store a newly created resource in storage.
     *
     * @param  \Illuminate\Http\Request  $request
     * @return \Illuminate\Http\Response
     */
    public function store(Request $request)
    {
        //
    }

    /**
     * Display the specified resource.
     *
     * @param  int  $id
     * @return \Illuminate\Http\Response
     */
    public function show($id)
    {
        //
    }

    /**
     * Show the form for editing the specified resource.
     *
     * @param  int  $id
     * @return \Illuminate\Http\Response
     */
    public function edit($id)
    {
        //
    }

    /**
     * Update the specified resource in storage.
     *
     * @param  \Illuminate\Http\Request  $request
     * @param  int  $id
     * @return \Illuminate\Http\Response
     */
    public function update(Request $request, $id)
    {
        //
    }

    /**
     * Remove the specified resource from storage.
     *
     * @param  int  $id
     * @return \Illuminate\Http\Response
     */
    public function destroy($id)
    {
        //
    }
}
```

```php
<?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;

class ProductDescriptionController extends Controller
{
    /**
     * Display a listing of the resource.
     *
     * @return \Illuminate\Http\Response
     */
    public function index()
    {
        //
    }

    /**
     * Show the form for creating a new resource.
     *
     * @return \Illuminate\Http\Response
     */
    public function create()
    {
        //
    }

    /**
     * Store a newly created resource in storage.
     *
     * @param  \Illuminate\Http\Request  $request
     * @return \Illuminate\Http\Response
     */
    public function store(Request $request)
    {
        //
    }

    /**
     * Display the specified resource.
     *
     * @param  int  $id
     * @return \Illuminate\Http\Response
     */
    public function show($id)
    {
        //
    }

    /**
     * Show the form for editing the specified resource.
     *
     * @param  int  $id
     * @return \Illuminate\Http\Response
     */
    public function edit($id)
    {
        //
    }

    /**
     * Update the specified resource in storage.
     *
     * @param  \Illuminate\Http\Request  $request
     * @param  int  $id
     * @return \Illuminate\Http\Response
     */
    public function update(Request $request, $id)
    {
        //
    }

    /**
     * Remove the specified resource from storage.
     *
     * @param  int  $id
     * @return \Illuminate\Http\Response
     */
    public function destroy($id)
    {
        //
    }
}
```

So these controllers, they already extend the built in base `Controller` of Laravel, so there’s some just like the built in model that we’ve extended for our models, the built in `Controller` has some extra things that help us do work that we’ll find practical. And we’ll talk about a little bit what those are shortly. 

Right now you can see that the controllers are already filled up with some stubbed out methods. Things like index. Things like create. Things like store. Things like show, edit, update or destroy. Right? So, it’s making the assumption that we’re going to do some CRUD operations inside these controllers, which is appropriate. We’re not going to do all of these CRUD operations, so we can go through and kind of clean out the controllers a bit, but it is important to note that when you use these generators it’s going to spit those out and they’re very helpful to help like get a project up and going pretty quickly. 

So with these controllers in place now, what we can do is we can go back to our routes file and we can make some adjustments there to help the application know what we should do with these controllers and get rid of the closures basically, and just make sure that we’ve got the controllers kind of fixed into the application correctly. 

So let’s go back and take a look at that. So instead of explicitly defining each of these methods that we need, so like, you know, we don’t need to actually say get products and make sure that it’s going to the index method in the controller. There’s some, there’s a helpful route fixture in Laravel that’s called resource and it’s going to assume that the controller that you’re pointing at the actual path in the application, it’s going to assume that that controller is RESTful and it’s going to do all of the fun work for you that actually says okay great this is a GET request, let’s use the index because it’s for a collection. Or if it’s a GET that includes an ID in the path, it’s going to use the show.

So it’s going to do all that sort of fun stuff for us, so to make this actually work, we don’t have to do much work at all. 

So all we want to do is we want to declare a route resource, and we want to tell it what the resource is called, and in this case it’s going to be our products resource, and then we want to give it the controller name where it can find the methods for that resource. 

So we’ve just told it to say okay, for anything that’s in the path of API slash products, you know, it still has the GET method, which we’ll get rid of, but anything else after that, it will now accept the index, the show, the update, the delete, all of those methods that we need to do to make the CRUD application work. It’s just going to pass them directly through to those methods. So now if we get rid of this, let’s comment it out for a moment, so for the time being, let’s just comment out our GET route that we created before and let’s work on this resource controller that we just created right now. 
```php
<?php

/*
|--------------------------------------------------------------------------
| Web Routes
|--------------------------------------------------------------------------
|
| Here is where you can register web routes for your application. These
| routes are loaded by the RouteServiceProvider within a group which
| contains the "web" middleware group. Now create something great!
|
*/

Route::get('/', function () {
    return view('welcome');
});

Route::group(['prefix' => 'api'],function(){
  // Route::get('products',[
  //   'as' => 'products',
  //   function(){
  //     return App\Product::all();
  //   }
  // ]);
    Route::resource('products','ProductController');
});


Route::get('products',[
  'as' => 'products',
  function(){
    return App\Product::all();
  }
]);
```

So like I said when we created the controllers, there’s a lot of those methods in there that we don’t need to use, so what we do actually want to use is we want to be able to isolate the methods that we care about. So right now, for the products resource, we really only need to know about the index, to get all of them, so the whole collection of the products. We need to know about store, so we can create new products. And we need to know about update so we can update those products themselves. 

This resource method that we’ve used to create the binding between this path and this controller accepts a third parameter that’s an array of these key value pairs that you can use for extra definition or extra customization. 

So we can use one keyword that’s called `only` and `only` has a value that it is an array of those method names that you want to use. So the first one that we can say is we want to use `index`. Then we can say we want to use `store`. And then we can say that we want to use `update`. 

```php
<?php

/*
|--------------------------------------------------------------------------
| Web Routes
|--------------------------------------------------------------------------
|
| Here is where you can register web routes for your application. These
| routes are loaded by the RouteServiceProvider within a group which
| contains the "web" middleware group. Now create something great!
|
*/

Route::get('/', function () {
    return view('welcome');
});

Route::group(['prefix' => 'api'],function(){
  // Route::get('products',[
  //   'as' => 'products',
  //   function(){
  //     return App\Product::all();
  //   }
  // ]);
    Route::resource('products','ProductController',['only' =>['index', 'store', 'update']]);
});


Route::get('products',[
  'as' => 'products',
  function(){
    return App\Product::all();
  }
]);
```

Your `store` is your `create` and your `save` method,  Just in one.

> So `store` is the initial creation, it’s basically an `insert` and then `update` is like an `update`. So whenever we actually have products in the database, we will use the `store` method to add new ones, always, and then if we want to `update` the values or the data that’s inside of one that exists already, we’d use the `update`. 

> And so those kind of map into the `index` would be a GET request to the resource without a resource ID. The `store` would be a POST request to the resource without an ID. And the update would be a `PUT` request to the resource with the resource ID. 
And so Laravel is doing all that sort of magic for us. It just infers it, what you’re doing?

So to kind of keep things tidy here, what we can do is we can go and remove the methods that we don’t actually need. So we can get rid of `create`. We can get rid of `show`. We can get rid of `edit`. And we can get rid of `destroy` cause we’re not going to let the microservice destroy records right now. So now our `ProductController` just has the three methods that we’re going to use and we can start to fill it in with actual logic that will make it work. 

```php
<?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;

class ProductController extends Controller
{
    /**
     * Display a listing of the resource.
     *
     * @return \Illuminate\Http\Response
     */
    public function index()
    {
        //
    }

    /**
     * Show the form for creating a new resource.
     *
     * @return \Illuminate\Http\Response
     */
    // public function create()
    // {
    //     //
    // }

    /**
     * Store a newly created resource in storage.
     *
     * @param  \Illuminate\Http\Request  $request
     * @return \Illuminate\Http\Response
     */
    public function store(Request $request)
    {
        //
    }

    /**
     * Display the specified resource.
     *
     * @param  int  $id
     * @return \Illuminate\Http\Response
     */
    // public function show($id)
    // {
    //     //
    // }

    /**
     * Show the form for editing the specified resource.
     *
     * @param  int  $id
     * @return \Illuminate\Http\Response
     */
    // public function edit($id)
    // {
    //     //
    // }

    /**
     * Update the specified resource in storage.
     *
     * @param  \Illuminate\Http\Request  $request
     * @param  int  $id
     * @return \Illuminate\Http\Response
     */
    public function update(Request $request, $id)
    {
        //
    }

    /**
     * Remove the specified resource from storage.
     *
     * @param  int  $id
     * @return \Illuminate\Http\Response
     */
    // public function destroy($id)
    // {
    //     //
    // }
}
```
So about those tests that we had before. There’s something, you know, in our tests we used that routes method to identify which path or which actual request we want to use, right? So within there, right now, we’re just saying we want to build or call the route `products`, let me get rid of this guy, we want to call the route `products` and this will work. So this is going to fail whenever we run it. It’s going to say route `products` is not defined. But in reality what’s happened here is that Laravel is automatically deciding what the name should be based off of the group. There are some ways to go in and explicitly say what you want the names to be, and you would use that, there’s another keyword inside of that third parameter that you pass into this resource controller method, but for the most part, right now, it’s okay just to use the built in route names, so the actual routes that we want to test now it’s API.products.index. 

 So when we go back to our test, if we want to make that work, we’re going to update our test to say API.products.index and then we go run our tests again and we’re back to success.  

This is, again there’s a lot of plumbing in here that’s already great, it’s already working out of the box. Like I said there’s a way to go in and reconfigure or rechange what you want it to be, so if you want a very explicit name, you can tell it what you want to name each of those individual methods, but for the most part, sticking with the convention will help you kind of move quickly. 

So let’s actually make now another resource controller for the descriptions themselves. So we don’t actually need to have one for an individual description. What we actually want to do here is we want to make sure that the relationship, which are the descriptions resources that belong to a particular product, are actually what we’re doing work against. So we don’t want people to freely add descriptions to the service, they should always want to add a description to an existing product. 


So in order to make that happen, what we’ve got to do is we add this extra, inside of our first parameter for the resource method, we just add like a .syntax with descriptions and then we tell that that we want to go to this new control that we’re creating. So here we’re saying the resource is products.descriptions and the controller is product description controller, which we created, and then here, just like we did with the first resource controller, we want to tell it what methods we want explicitly.

```php
<?php

/*
|--------------------------------------------------------------------------
| Web Routes
|--------------------------------------------------------------------------
|
| Here is where you can register web routes for your application. These
| routes are loaded by the RouteServiceProvider within a group which
| contains the "web" middleware group. Now create something great!
|
*/

Route::get('/', function () {
    return view('welcome');
});

Route::group(['prefix' => 'api'],function(){
  // Route::get('products',[
  //   'as' => 'products',
  //   function(){
  //     return App\Product::all();
  //   }
  // ]);
    Route::resource('products','ProductController',['only' =>['index', 'store', 'update']]);
    Route::resource('products.descriptions','ProductDescriptionController',['only' =>['index', 'store']]);
});


Route::get('products',[
  'as' => 'products',
  function(){
    return App\Product::all();
  }
]);

```

So in this particular case, we just want people to maybe see all of the descriptions that are attached to a product and then also insert new ones, but we don’t necessarily need to have them update existing ones, right? So we can get rid of the, we can get rid of the update method and then we’ll go into our product descriptions controller and get rid of the methods that we don’t need to have there as well. So we need index. We need store. And that’s it. 
```php
<?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;

class ProductDescriptionController extends Controller
{
    /**
     * Display a listing of the resource.
     *
     * @return \Illuminate\Http\Response
     */
    public function index()
    {
        //
    }

    /**
     * Show the form for creating a new resource.
     *
     * @return \Illuminate\Http\Response
     */
    // public function create()
    // {
    //     //
    // }

    /**
     * Store a newly created resource in storage.
     *
     * @param  \Illuminate\Http\Request  $request
     * @return \Illuminate\Http\Response
     */
    public function store(Request $request)
    {
        //
    }

    /**
     * Display the specified resource.
     *
     * @param  int  $id
     * @return \Illuminate\Http\Response
     */
    // public function show($id)
    // {
    //     //
    // }

    /**
     * Show the form for editing the specified resource.
     *
     * @param  int  $id
     * @return \Illuminate\Http\Response
     */
    // public function edit($id)
    // {
    //     //
    // }

    /**
     * Update the specified resource in storage.
     *
     * @param  \Illuminate\Http\Request  $request
     * @param  int  $id
     * @return \Illuminate\Http\Response
     */
    // public function update(Request $request, $id)
    // {
    //     //
    // }

    /**
     * Remove the specified resource from storage.
     *
     * @param  int  $id
     * @return \Illuminate\Http\Response
     */
    // public function destroy($id)
    // {
    //     //
    // }
}
```

There’s something else that I want to show you about Artisan here that is kind of helpful when you’re using these resource controllers, right? So when we were just building one route, it was easy for us to manage. We knew that one route, we could go into the code, we could see that there’s a route and it’s for a GET method, and it’s for this path and this is where it’s mapped into. 

When you start working in these resource methods, building these resource controllers, sometimes you just want to be able to go in and see what are all the configured routes that are included in the project itself. So there’s an Artisan command for that. It’s called PHP Artisan `route:list`

```console
Adarsh:product-service adarshmaurya$ php artisan route:list
+--------+-----------+-------------------------------------+-----------------------------+---------------------------------------------------------+--------------+
| Domain | Method    | URI                                 | Name                        | Action                                                  | Middleware   |
+--------+-----------+-------------------------------------+-----------------------------+---------------------------------------------------------+--------------+
|        | GET|HEAD  | /                                   |                             | Closure                                                 | web          |
|        | GET|HEAD  | api/products                        | products.index              | App\Http\Controllers\ProductController@index            | web          |
|        | POST      | api/products                        | products.store              | App\Http\Controllers\ProductController@store            | web          |
|        | PUT|PATCH | api/products/{product}              | products.update             | App\Http\Controllers\ProductController@update           | web          |
|        | GET|HEAD  | api/products/{product}/descriptions | products.descriptions.index | App\Http\Controllers\ProductDescriptionController@index | web          |
|        | POST      | api/products/{product}/descriptions | products.descriptions.store | App\Http\Controllers\ProductDescriptionController@store | web          |
|        | GET|HEAD  | api/user                            |                             | Closure                                                 | api,auth:api |
|        | GET|HEAD  | products                            | products                    | Closure                                                 | web          |
+--------+-----------+-------------------------------------+-----------------------------+---------------------------------------------------------+--------------+
```

And what this is going to do is going to give you a table that shows you all the configured routes that are in the application. So here you can see that we have our POST against the API products end point, which is for store. We have a GET which is for the index, for listing all the of products. We have a PATCH, which is the update, PATCH and PUT, updating the products themselves. And then we also have now this POST and GET method which is for the products with a product ID and then the descriptions for them, so those allow us now to add, to insert new ones, and list all the descriptions that are in there.

So this is kind of a go to place where you can go in and kind of quickly see what are all the routes that are configured and it even tell you which controllers they’re mapped into and which methods they’re mapped into. That’s great. That’s a lot like rake routes in Rails. It’s really handy to have something to go to to just see it all, especially if you’re using resourceful routes. Absolutely. And at one place too. Yeah. Sometimes you don’t want to dig around inside the code. Great.