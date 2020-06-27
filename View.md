## Creating Views

Views contain the HTML served by your application and separate your controller / application logic from your presentation logic. Views are stored in the app/views directory. A simple view might look something like this:

```html
<!-- View stored in app/views/greeting.blade.php -->

<html>
    <body>
        <h1>Hello, {{ $name }}</h1>
    </body>
</html>
```

Since this view is stored at app/views/greeting.blade.php, we may return it using the global view helper like so:

Route::get('/', function () {
    return view('greeting', ['name' => 'James']);
});