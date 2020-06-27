## Displaying Data

You may display data passed to your Blade views by wrapping the variable in curly braces. For example, given the following route:

```PHP
Route::get('greeting', function () {
    return view('welcome', ['name' => 'Samantha']);
});
```
<br>

You may display the contents of the name variable like so:

```HTML
Hello, {{ $name }}.
```

By default, Blade {{ }} statements are automatically sent through PHP's htmlspecialchars function to prevent XSS attacks. If you do not want your data to be escaped, you may use the following syntax:

```HTML
Hello, {!! $name !!}.
```