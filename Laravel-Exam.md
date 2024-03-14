# Laravel Exam Cheat sheet

## Table of Contents

- [Important for Laravel exam](#important-for-laravel-exam)
- [Cloning a repository](#cloning-a-repository)
- [Routes explanation](#routes-explanation)
- [Views](#views)
- [Controllers](#controllers)
- [Models](#models)
- [Database](#database)
- [Migrations and seeders](#migrations-and-seeders)
- [Factories](#factories)
- [Simple CRUD](#simple-crud)
- [Pagination](#pagination)
- [Derived attributes](#derived-attributes)

---

## Important for Laravel exam
> [!NOTE]  
> steps will be added soon - referencing to other parts of this document
1. First you need to [clone the repository given](#cloning-a-repository) and run all the necessary commands described.
> [!IMPORTANT]  
> If your composer is usually very slow, there might be a quick fix. <br>
> Go to your XAMPP -> Apache -> Config -> PHP php.ini -> Search for ZIP <br>
> There should be a line `;extension=zip`. Remove the `;` ad save. It should be fixed. ;)
2. Secondly, you need to create a database in `PHPMyAdmin` - you open it, click on `Database` tab, enter the name of the database you have to work with (specified in the `.env` file in `DB_DATABASE`) and the create. Your application will now have connected to a database to work with. Now you may need to run some migrations in order to render the beginning of your exam.
3. Don't forget to refactor the `README.md` - under chapter Authors, add yourself as one of the authors. Your name and GitHub account name MUST be visible. And check your list with instructions to see if there is anything specific to do before you start.
4. Create a model to handle the thing you will be adding. Add it to the navigation through the `components.main.blade.php` and make a route for it:
```php
Route::resource('/bars', BarController::class);
```
5. Now you need to implement the controller. To view all functions you need to add, run the following command in the terminal:
```sh
php artisan route:list
```
After the `/bars` in this instance, you will see 7 routes that start with it (`index`, `store`, `create`, `show`, `update`, `destroy`, `edit`). At the end of each line, you will see the name of the method you need to create. Create them in the controller and fill in the index:
```php
public function index()
    {
        return view('bars.index');
    }
```
Then create a blade file with the command `php artisan make:view bars.index`.
6. Then, you need to design your table - think about what information you need to include (look at the ERD - `Entity Relationship Diagram`, you are given - database tables diagram), what type each one should be, and what connections should be made between tables (foreign keys). Then implement the table structure in your [migrations](#migrations-and-seeders).
```sh
php artisan mike:migration create_bars_table
```
And here is the info we add (for example using the practice exam):
```php
$table->string('name');
            $table->text('waldo')->nullable();
            $table->double('grault')->default(2.71828);
```
7. You create a model - `php artisan make:model Bar` and add in a `protected $fillable = [];` all the names of the columns of your table.
8. You need to make a seeder - `php artisan make:seeder BarSeeder` and you can either implement the information with a `$data` attribute and then a `@foreach` like in [seeders](#seeders) or you can use [factories](#factories).
9. Start implementing the [CRUD](#simple-crud) by adding a loop in the index page and then the create, show, edit, delete views.
10. Update/create the extra tables you need to make a relationship with:
* either create a new table - see how to do this [here](#database)
* or update the current table with a new migration, for example `php artisan make:migration update_users_table`:
```php
public function up(): void
    {
        Schema::table('users', function (Blueprint $table) {
            $table->foreignId('bars_id')
                ->after('id')
                ->nullable()
                ->constrained()
                ->cascadeOnUpdate()
                ->cascadeOnDelete();
        });
    }


    public function down(): void
    {
        Schema::table('users', function (Blueprint $table) {
            $table->dropForeign(['bars_id']);
        });
    }
```
11. In the two models you have to specify the relationship (one-to-many) using `HasMany` and `BelongsTo`:
In the parent model:
```php
public function users(): HasMany
    {
        return $this->hasMany(User::class);
    }
```
In the child model:
```php
public function bar(): BelongsTo
    {
        return $this->belongsTo(Bar::class);
    }
```

## Cloning a repository
> [!NOTE]  
> How to clone the repository of your task from GitHub Classroom or GitHub as a whole?

1. Open the code section of the GitHub repository you want to work on. Click on the green button 'Code' and copy the given URL.

2. Open the terminal in an IDE of your choice (for Framework Project 1 we use PHPStorm):
```sh
git clone the-url-you-just-copied
```

3. Wait for the repository to copy and then open the folder it downloaded itself to:
```sh
cd name-of-repository
```

4. Find the .env.example file in the root of your directory and refactor (rename) the document to .env.
5. In the .env file, check if this is written correctly: `DB_HOST=localhost` and `DB_USERNAME=root`
6. Check if the `DB_DATABASE:name-of-database` is correctly set up and the name of the database in your .env file aligns with the name of the database you are going to be working with
> [!IMPORTANT]  
> 7. In the terminal run the following command which installs a vendor folder:
> ```sh
> composer install
> ```
8. We have to generate a key without which the application can't run. You can do this by following points 9 and 10 - on the screen, if everything is executed correctly up until this point, you should see the key error. A green button that creates a key should pop up and after refreshing everything should work just fine. You can do the same procedure from the terminal of your IDE by using this command:
```sh
php artisan key:generate
```
9. Start Apache and MySQL (in case you are using XAMPP) and you need to change the Directory Root to open your application.
* In XAMPP next to Apache, click on `Config` button and choose `Apache (httpd:conf)`
* In the text file that opens, search for DocumentRoot by clicking `Ctrl + F`.
* You will likely find this code (if you have just installed XAMPP) or just a continuation of those links:
```sh
DocumentRoot "C:\xampp\htdocs"
<Directory "C:\xampp\htdocs">
```
* Open the folder where our folder is, copy the link to it from the search box and paste it in those two lines above.
* Add `\public` at the end of both of them. It should look something like:
```sh
DocumentRoot "C:\xampp\htdocs\name-of-folder\public"
<Directory "C:\xampp\htdocs\name-of-folder\public">
```
* This procedure ensures that when you type `localhost`, the `index.php` file in your public folder that is in the root of your directory is run.
10. Write `localhost` in the browser

If everything is executed correctly, your application (or Laravel's one - if there is nothing done inside the project) should be visible on screen.

> [!WARNING]  
> If any error arise regarding @vite, you should run `npm run dev` in the terminal. This command corresponds to `npm run watch` that we used in OOP to watch all changes made in the file. <br>
> The error might arise if Bulma is used as a CSS template. <br>
> In this instance, every time you need to use the terminal, you have to click `Ctrl + C` two times, in order to exit this `watch` state, then run your commands and lastly run `npm run dev` again in order to view the application.

***

## Routes explanation
The route is a way of creating a request URL for your application. These URLs do not have to map to specific files on a website (they can redirect you to a method in a controller - which we will use a lot), and are both human readable and SEO friendly. In Laravel, routes are created inside the `routes` folder. They are are created in the `web. php` file for websites. Here are the possible routing definitions:

1. The most basic Laravel routes accept a URI and a closure, providing a very simple and expressive method of defining routes and behavior without complicated routing configuration files:
```php
Route::get('/greeting', function () {
    return 'Hello World';
});
```
2. The Default Route Files - you may access the following route by navigating to `localhost/user` in your browser
```php
Route::get('/user', [UserController::class, 'index']);
```
* This command detects whenever `/user` is entered in the search box. That can be done by adding this route to a button/link which then opens `localhost/user`.
* Then the `UserController` is called. The controller connect the views (UI - user interface) and the model (business logic).
* In this class, we call the `index` method/function, which is then executed.
* You need to create a `public function name-of-method(){}` in that controller and then fill it with the needed logic. Sometimes the method only returns a view, but sometimes, especially when using CRUD, you need to add validation, redirection, etc.

3. You can add a name at the end of the route in order to make it more accessible within the application:
```php
Route::get('/', [TaskController::class, 'index'])->name('home');
```

4. There are other requests that can be made, such as: `Route::get`, `Route::post`, `Route::put`

5. `Route::resource('posts', PostController::class);` - `resource` is Laravel's magic. It automatically creates 7 routes: `index`, `store`, `create`, `show`, `update`, `destroy`, `edit`, and automatically assumes you have methods in the specified controller with the same names.

***

## Views

Views separate your controller / application logic from your presentation logic and are stored in the `resources/views` directory. Views contain the html code required by your application, and it could be a strategy in Laravel that isolates the controller logic and domain logic from the introduction rationale. When using Laravel, view templates are usually written using the [Blade templating language](https://laravel.com/docs/10.x/blade) and you can create one with the following command:
```sh
php artisan make:view name.ofView
```
That will create a file called `ofView` in the folder 'name' in the folder `resources/views`. Basically the dot structure when writing views' names will indicate a folder-file structure.

There is an option to add classes based on in-line if statements. In the following example I am using one of the columns of the table in the database as a value (you will learn about tables, migrations, etc. later on):
```php
<div class="content @if($bar->grault >= pi()) has-background-success @endif">
```

***

## Controllers
Instead of defining all of your request handling logic as closures in your route files, you may wish to organize this behaviour using `controller` classes. Controllers can group related request handling logic into a single class. For example, a `UserController` class might handle all incoming requests related to users, including showing, creating, updating, and deleting users. By default, controllers are stored in the `app/Http/Controllers` directory and are named: `ItemController`.

You can make them directly from the terminal:
```php
php artisan make:controller UserController
```

***

## Models
A model is used as a way for questioning data to and from the table within the database. Laravel gives a basic way to do that using Eloquent ORM where each table incorporates a Model to interact with it.

It can be generated from the terminal with the following command:
```sh
php artisan make:model User
```
Models generated by the `make:model` command will be placed in the `app/Models` directory. By convention, the "snake case", plural name of the class will be used as the table name unless another name is explicitly specified. So, in this case, Eloquent will assume the `User` model stores records in the `users` table.

This is the basic structure of a model:
```php
<?php
 
namespace App\Models;
 
use Illuminate\Database\Eloquent\Model;
 
class User extends Model
{
    // ...
}
?>
```

***

## Database
> [!NOTE]  
> How to create or connect to a database?

If you are using XAMPP, you can go to `MySQL` and start it. If everything goes when and it lights in great, you have successfully started MySQL.
<br>_MySQL is an open-source relational database management system. Its name is a combination of "My", the name of co-founder Michael Widenius's daughter My, and "SQL", the acronym for Structured Query Language._<br>
Then you can click on `Admin` and it will open in the browser `PHPMyAdmin`. We are going to be using it to store our databases.

There you can click on `Databases` -> `Database-name`.

In our Laravel exam, a database will already be in mind. In the `.env` file you need to check the `DB_DATABASE=` and use the corresponding name as the name of the database you are creating.

You then can create tables that will contain the needed information. That can be done in several ways:
1. You can create tables directly from PHPMyAdmin by the click of a few buttons, but let's say that is the 'no-coding' and static way that we avoid.
2. You can use the SQL menu in PHPMyAdmin to write your script there.
3. What we do for the Laravel Exam - we will create [migrations](#migrations-and-seeders). They can be created once - you define the structure of your tables there, and then with one simple command, you can recreate those tables, on every device you clone your repository to.

Most of the actions you need to perform on a database are done with SQL statements. SQL statements consists of keywords that are easy to understand. SQL keywords are NOT case sensitive: `select` is the same as `SELECT`. Semicolon is the standard way to separate each SQL statement in database systems that allow more than one SQL statement to be executed in the same call to the server. Some of The Most Important SQL Commands
* `SELECT` - extracts data from a database
* `UPDATE` - updates data in a database
* `DELETE` - deletes data from a database
* `INSERT INTO` - inserts new data into a database
* `CREATE TABLE` - creates a new table
* `DROP TABLE` - deletes a table

***

## Migrations and seeders

### Migrations
Migrations are like version control for your database, allowing your team to define and share the application's database schema definition (= table structure). If you have ever had to tell a teammate to manually add a column to their local database schema after pulling in your changes from source control, you've faced the problem that database migrations solve.

You may use the `make:migration` Artisan command to generate a database migration. The new migration will be placed in your `database/migrations` directory. Each migration filename contains a timestamp that allows Laravel to determine the order of the migrations:
```sh
php artisan make:migration create_flights_table
```

Laravel will use the name of the migration to attempt to guess the name of the table and whether or not the migration will be creating a new table. If Laravel is able to determine the table name from the migration name, Laravel will pre-fill the generated migration file with the specified table. Otherwise, you may simply specify the table in the migration file manually.

> [!WARNING]  
> If you would like to specify a custom path for the generated migration, you may use the `--path` option when executing the `make:migration` command. The given path should be relative to your application's base path.

In the migration we `CREATE` the table we want. It is good practice to name the migration `create-nameOfTable-table`. Laravel will then be able to magically connect a table called `nameOfTable` with your migration and give you some code to start with. You then have to add the other columns to your table. Here is an example:

```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up(): void
    {
        Schema::create('tasks', function (Blueprint $table) {
            $table->id();
            $table->string('title');
            $table->text('description');
            $table->integer('priority')->default(1);
            $table->string('state')->default('new');
            $table->integer('time_estimated')->nullable();
            $table->integer('time_spent')->default(0);
            $table->timestamp('completed_at')->nullable();
            $table->foreignId('project_id')
                ->after('id')
                ->nullable()
                ->constrained()
                ->cascadeOnUpdate()
                ->cascadeOnDelete();
            $table->timestamps();
        });
    }

    /**
     * Reverse the migrations.
     */
    public function down(): void
    {
        Schema::dropIfExists('tasks');
    }
};
```

The up() function is what the migration is mainly about. There you create the structure of your table `Schema::create('tableName', function (Blueprint $table) {}`. The `Blueprint` is connecting your migration to already existing structure and commands regarding table creation. When you first create the migration, the only attributes inside will be the `$table->id();` and `$table->timestamps();`. These are Laravel generated and they basically create a primary key that autoincrements and is unique, as well as `created_at` and `updated_at` columns that can get your time of creation and in case of update, time of update, to fill in the table automatically. You don't have to worry about those. In between them you put the structure of your table. You can choose different types as `integer`, `string`, `text`, etc. This allows the database table to know what values to expect and how much space in the memory it should allocate to those cells. There are options to add `->nullable()` and `->default(some default value);` that can further make the rules more strict.

The foreign key is generally added with another migration called for example `add-anotherTableName-id-to-yourTableName-table`. The migration file follows the same structure but in the `Schema::create('tableName', function (Blueprint $table) {}` you just add the foreign key command you see in the previous code extract, see here as well:

```php
$table->foreignId('project_id')
                ->after('id')
                ->nullable()
                ->constrained()
                ->cascadeOnUpdate()
                ->cascadeOnDelete();
```

The `project_id` is again Laravel magic and it tells Laravel to search for a table called `projectS` and then get its id. The `cascade` option define that if a change is made in that table, its values, that you might find in other tables will also change.

The `down()` method basically is for reversing the migration. If you have made a mistake you can `rollback`. It is recommended to fill it in as well. Here is the php command: 
```sh
php artisan migrate:rollback
```

### Seeders

Laravel provides a simple method to seed test data into a database using seeder classes. You can perform database seeding in Laravel to add fake data into the database for testing purposes. While migrations acts on the structure of the database, seeds acts on the data itself. Furthermore, a migration can only be run once, can be undone (run down) and can have dependencies, where a seed can be run as many time as you want, don't have automatic dependencies check and can't be undone.  All seed classes are stored in the `database/seeders` directory. By default, a `DatabaseSeeder` class is defined for you. From this class, you may use the call method to run other seed classes, allowing you to control the seeding order.

For example, here is the `DatabaseSeeder` file:
```php
<?php

namespace Database\Seeders;

// use Illuminate\Database\Console\Seeds\WithoutModelEvents;
use Illuminate\Database\Seeder;

class DatabaseSeeder extends Seeder
{
    /**
     * Seed the application's database.
     */
    public function run(): void
    {
        $this->call([
            PostSeeder::class,
            TaskSeeder::class,
            ProjectSeeder::class
        ]);
    }
}
```

> [!IMPORTANT]  
> Here you can see that 3 seeder files are called. They will be executed chronologically - by the order they have been called. That is important for when you create depending tables - like Country -> Cities. A city can not be present if there is no country. So you first need to create the country, to have a city in it. In such cases, the order of the seeders is important.

Here is one of the seeders called: `ProjectSeeder`:
```php
<?php

namespace Database\Seeders;

use App\Models\Project;
use Illuminate\Database\Console\Seeds\WithoutModelEvents;
use Illuminate\Database\Seeder;

class ProjectSeeder extends Seeder
{
    private $data = [
        [
            "title" => "Secure Network Protocols",
            "description" => "<p>Develop and implement <i>secure network protocols </i>for data communication. Emphasis on encryption, authentication, and efficient data transfer. Knowledge of cryptography is essential.</p><p><strong>Prerequisites:</strong> Networking and cryptography fundamentals.</p><p><i>Duration:</i> 4 months</p>"
        ],
        [
            "title" => "High-Performance Computing",
            "description" => "<p>This project involves optimizing code for high-performance computing environments. Topics include parallel programming, GPU acceleration, and optimizing algorithms for speed.</p><p><strong>Skills:</strong> Parallel programming, CUDA, OpenMP.</p><p><i>Duration:</i> 6 months</p>"
        ]
    ];

    /**
     * Run the database seeds.
     */
    public function run(): void
    {
        foreach($this->data as $item) {
            Project::create($item);
        }
    }
}
```

You create an array with the data you want to use and then for each associative array (an array that has a structure `key` => `value` instead of only values inside) - using a foreach loop, you create a new instance of the Model. In this case the simplified Project model looks like this:
```php
<?php

namespace App\Models;

use Carbon\Carbon;
use Illuminate\Database\Eloquent\Casts\Attribute;
use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\HasMany;

class Project extends Model
{
    use HasFactory;

    protected $fillable = ['title', 'description'];
}

```

In every model that corresponds to a table, you should add `protected $fillable` and then inside of that array, the columns' names.

***

## Factories
When testing your application or seeding your database, you may need to insert a few records into your database. Instead of manually specifying the value of each column, Laravel allows you to define a set of default attributes for each of your Eloquent models using model factories. It basically is dummy data that you can insert. While the seeder can add already useful information to your database table, factories are used for testing process of development to add data that you can work with and experiment. You can create a factory:
```sh
php artisan make:factory BarFactory
```
You then need to fill in the `public function definition(): array{return [];}` with all your column names and use `'name'=>$this->faker->name()` and instead of `->name()` you can add other types of data to be imported into your table.

Afterwards you call this factory in your `BarSeeder` in the `public function run(): void {}` by:
```php
Bar::factory()->count(10)->create();
```
You can specify the amount of times you want to create that data - the `create()` allows you to write that data in the database, while the `make()` method only creates those attributes.

***

## Simple CRUD
> [!IMPORTANT]  
> CRUD is an acronym for **C**reate, **R**ead, **U**pdate, and **D**elete. CRUD operations are basic data manipulation for database.

1. You first need to create a table in your database - in FPR 1 we will do this in the migration, with the shown code above (check (migrations)[#migrations-and-seeders]). Here is the info in the `up()` function inside the `create_posts_table`:
```php
Schema::create('posts', function (Blueprint $table) {
    $table->id();
    $table->string('title');
    $table->text('excerpt');
    $table->longText('body');
    $table->timestamps();
});
```
2. Then we create a landing page for our CRUD application (usually we name this view `index.blade.php` and its route will redirect to the corresponding controller and the method `index`). This view usually have the items in the database displayed as a list (each and every one can be clicked to view its details - which goes to a view called - `show.blade.php`), and you can have a button for creation of another instance. You either have to make a separate route for each of the 7 main methods that are used in the CRUD, or create one `resource` that defines all. Here is an example of the route if its separate:
```php
Route::get('posts', [PostController::class, 'index'])->name('posts.index');
```
3. In the `PostController` you need to add the `index` method:
```php
/**
     * Display a listing of Posts.
     */
    public function index()
    {
        return view('posts.index', [
            'posts' => Post::all()
        ]);
    }
```
4. Which on its own calls the `posts.index` view and passes a parameter called $posts that is an array. That array consists of `Post:all()`. `Post` corresponds to the model that connects the view to the table in the database. `Post:all()` basically calls all rows from a table called `posts` from the database and assigns them as array values. When you go to the `posts.index` blade file (our view), you have basic HTML and CSS. The most important part of that view is the section you loop through the array you have passed. In order to show all posts, in this example, you have to go through each item in the array and make the same html structure for it. Another important part is the Create button.
```html
<div class="navbar-end">
    <a href="{{ route('posts.create') }}" class="button is-primary">Create a New Blog Post</a>
</div>
// ...
@foreach($posts as $post)
    <article class="media">
        <div class="media-content">
            <div class="content">
                <a class="is-size-5" href="{{ route('posts.show', $post) }}">
                    {{ $post->title }}
                </a>
                <br>
                <div class="is-size-7">
                    {!! $post->excerpt !!}
                </div>
            </div>
        </div>
    </article>
@endforeach
```
5. You need to create the `posts.show` route and method in the `PostController`. Here is the route in the `web.php`:
```php
Route::get('posts/{post}', [PostController::class, 'show'])->name('posts.show');
```
And the `show` method in the `PostController`:
```php
/**
* Display the specified Post.
*/
public function show(Post $post)
{
    return view('posts.show', [
        'post' => $post
    ]);
}
```
6. As you saw, we added a button that redirects the user to a view called `posts.create`. Here is the route for that:
```php
Route::get('posts/create', [PostController::class, 'create'])->name('posts.create');
```
The `create` method in the `PostController`:
```php
/**
* Show the form for creating a new Post.
*/
public function create()
{
     return view('posts.create');
}
```
The `posts.create` view we will have a form that will have input for all of the table's columns. It will mainly be HTML and CSS. Key things to know are:
* `@csrf` is added directly after the `<form>` tag - it represents cross-site request forgery (also known as CSRF) which is a web security vulnerability that allows an attacker to induce users to perform actions that they do not intend to perform. It allows an attacker to partly circumvent the same origin policy, which is designed to prevent different websites from interfering with each other. That is why we put this command after the beginning of the form, so that Laravel makes sure that every time you submit this form, a special and unique token is created and attached to your request.
* In the `action` attribute in the `<form>` tag you need to specify the location/route where the `Submit` button will lead to.
* The `method="POST"` attribute in the `<form>` tag shows that this form is sending a `post request`.
* The `name` attribute in the `input` is the most important - it should correspond to a column in your database table. In the following example you can see that the `name` attribute is called `title`. There are quite a few other places where it mentioned - recommended is that in all those places, you substitute the `title` with your specific column name.
* `value="{{ old('title') }}"` basically gives you the value you have written, if you refresh the page, so that you don't lose the text you have written, in case of accidental refreshing.
* You can add `required` to the `input` field to use client-side validation. You can add minimum and maximum attributes that will further develop your client-side validation.
* In the following example, it is also given how to handle `@error`. Basically you can copy this code and just update all the attributes that are now equal to `title`.

Here is a part of the `posts.create` blade file:
```php
<form action="{{route('posts.store')}}" method="POST">
        @csrf
        <div>
            <input type="text" name="name"
            value="{{old('name')}}">
            @error('name')<p>{{$message}}</p>@enderror
        </div>
        
        <button type="submit" class="button is-primary">Save</button>
        <button type="reset" class="button is-warning">Reset</button>
    </form>
```
7. The next step is to store the information you are trying to create. That is why in the `action` in the `<form>` tag, we have a `{{route('posts.store')}}`. That calls this route:
```php
Route::post('posts', [PostController::class, 'store'])->name('posts.store');
```
Which on its side calls the `PostController` and the `store` method:
```php
/**
     * Store a newly created Post in storage.
     */
    public function store(Request $request)
    {
        // Validate the request
        $validated = $request->validate([
            'title' => 'required',
            'excerpt' => 'required',
            'body' => 'required',
        ]);

        // Create a new Post model object, mass-assign its attributes with
        // the validated data and store it to the database
        $post = Post::create($validated);

        // Redirect to the blog index page
        return redirect()->route('posts.index');
    }
```
Here a validation of the data sent is made - this is called _**server-side validation**_. This method redirects the user to the list of posts - `posts.index` so no extra view is made for the `store` method.

8. Edit
First you need to add a button in your `show.blade.php`:
```php
<a href="{{ route('bars.edit', $bar) }}" class="button is-primary">Edit</a>
```
Then we need to specify the actions that the edit method in the `BarController`should do. We have to pass our `$bar` element to the controller in order for the next blade file to know which `$bar` to edit. In the controller you also pass the same attribute, and specify it as a parameter:
```php
public function edit(Bar $bar)
    {
        return view('bars.edit', [
            'bar' => $bar
        ]);
    }
```
Now we create an edit blade file that will contain a form - almost the same as the form as in the create file:
```php
<x-main>
    <form action="{{route('bars.update', $bar)}}" method="POST">
        @csrf
        @method('PUT')
        <div>
            Title
            <input type="text" name="name" value="{{old('title', $bar)}}">
            @error('name')<p>{{$message}}</p>@enderror
        </div>
        // ...
        <button type="submit" class="button is-primary">Save</button>
        <button type="reset" class="button is-warning">Reset</button>
    </form>
</x-main>
```
The `update` method in the controller, should be very similar to the `store` function:
```php
public function update(Request $request, Bar $bar)
    {
        // Validate the request
        $validated = $request->validate([
            'name' => 'required',
            'waldo' => '',
            'grault' => '',
        ]);

        $bar->update($validated);

        return redirect()->route('bars.show', $bar);
    }
```
With this, your edit/updating is finished! Now you can start with the delete!

9. Delete button
If you are using separate routes for each method, in the same place where you added the link to the edit button, now we have to add a delete button:
```php
<a href="{{ route('bars.delete') }}" class="button is-warning">Delete</a>
```
In the controller, you have to return a view in the `delete` method, then create a `delete.blade.php`, where you should only have a text asking the user if he actually wants to delete and a Delete + Cancel buttons. The delete button should lead to the `destroy` method.

If you are using `resource` route - it doesn't have delete method, but directly a destroy one. The idea is that you can make a pop-up that shows up (using Modals or some JavaScript), so that you don't have to create a separate method and view file. There are several ways to delete:
* The simplest way to do it is by adding a form with a button that links directly to the `destroy` method, but there is no conformation what so ever:
```sh
//you put this in the show.blade.php
<form method="POST" action="{{route('bars.destroy', $bar)}}">
    @csrf
    @method('DELETE')
    <button type="submit" class="button is-danger">Delete</button>
</form>

//and this is the destroy method from the controller
public function destroy(Bar $bar)
    {
        $bar->delete();
        return redirect()->route('bars.index');
    }
```
* There is option to use a modal. Here is how I have done it:
```php
<div class="modal">
        <div class="modal-background" onclick="toggleModal()"></div>
        <div class="modal-content">
            <div class="box">
                <p>Are you sure you want to delete the Bar?</p>
                <form method="POST" id="deleteForm" action="{{ route('bars.destroy', $bar) }}">
                    @csrf
                    @method('DELETE')
                    <button class="button is-danger" type="submit">Delete</button>
                </form>
                <button class="button is-warning" onclick="toggleModal()">Cancel</button>
            </div>
        </div>
    </div>

    <script>
        function toggleModal() {
            const modal = document.querySelector('.modal');
            modal.classList.toggle('is-active');
        }
    </script>
```
That is put in the show method for the `bars` in this instance.


***


## Pagination
Pagination, also known as paging, is the process of dividing a document into discrete pages, either electronic pages or printed pages. In our project this will basically consist of presenting the list of news/bars on the index page in several `pages` - viewing only for example 5 at a time, and then having at the bottom the number of pages shown. To do this you have to change the `index` method in the controller:
```php
public function index() {
    return view('bars.index', [
        'bars' => Bar:paginate(5)
    ]);
}
```
And then in the `index.blade.php` you have to add (after everything displayed) the html tag to display the different pages:
```php
<div>{{$bars->links('pagination::bootstrap-4')}}</div>
```


***


## Derived attributes
Derived attributes or better said "calculated fields" are columns of the table that do not exist in the database, but you define them in your model and use them in your code (as equal as a real table column). They contain some calculations based on the other columns. In order to define a derived attribute, you need to specify its logic in the model and then you can call them the same way you call other columns:
```php
/**
     * Get the derived 'ordan' attribute.
     *
     * @return string
     */
    public function ordan(): Attribute
    {
        if ($this->waldo == null) {
            $result = 'empty';
        } elseif ($this->grault < pi()) {
            $result = 'low';
        } else {
            $result = 'normal';
        }

        return Attribute::make(
            get: fn() => $result
        );
    }
```
And then in the blade files you can call that attribute just like the other columns: `{{$bar->ordan}}`.