### Introduction

Instead of defining all of your request handling logic as Closures in route files, you may wish to organize this behavior using Controller classes. Controllers can group related request handling logic into a single class. Controllers are stored in the app/controllers directory.

### Basic Controllers

```php
<?php
namespace app\controllers;

class indexController
{

  public function helloWorld()
  {
    return view('welcome' , [ 'name' => 'Webrium Framework' ] );
  }

}
```

You can define a route to this controller action like so:

```php
Route::get('hello', 'controllers@indexController->helloWorld');
```

Now, when a request matches the specified route URI, the helloWorld method on the indexController class will be executed.

### Action Controllers

```php
<?php
namespace app\controllers;

class UserController
{

  // First run
  function __construct() {
   // ..
  }

  // The second runs
  function __init() {
    // ..
  }

  // The third runs
  // Your Function
  public function show()
  {
    // ..
  }

 // It runs at the end
 function __end() {
    // ..
  }

}
```