# Laravel Exam Cheat sheet

## Table of Contents

- [Cloning a repository](#cloning-a-repository)
- [Routes explanation](#routes-explanation)
- [Views](#views)
- [Controllers](#controllers)
- [Models](#model)
- [Database](#database)
- [Migrations and seeders](#migrations-and-seeders)
- [Simple CRUD](#simple-crud)

---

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

***

## Controllers
Instead of defining all of your request handling logic as closures in your route files, you may wish to organize this behaviour using `controller` classes. Controllers can group related request handling logic into a single class. For example, a `UserController` class might handle all incoming requests related to users, including showing, creating, updating, and deleting users. By default, controllers are stored in the `app/Http/Controllers` directory and are named: `ItemController`.

You can make them directly from the terminal:
```php
php artisan make:controller UserController
```

***

## Models

***

## Database
> [!NOTE]  
> How to create or connect to a database?

***

## Migrations and seeders

***

## Simple CRUD