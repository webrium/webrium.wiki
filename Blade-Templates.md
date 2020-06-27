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

## If Statements

You may construct if statements using the @if, @elseif, @else, and @endif directives. These directives function identically to their PHP counterparts:

```PHP
@if (count($records) === 1)
    I have one record!
@elseif (count($records) > 1)
    I have multiple records!
@else
    I don't have any records!
@endif
```

## Loops

In addition to conditional statements, Blade provides simple directives for working with PHP's loop structures. Again, each of these directives functions identically to their PHP counterparts:

```PHP
@for ($i = 0; $i < 10; $i++)
    The current value is {{ $i }}
@endfor

@foreach ($users as $user)
    <p>This is user {{ $user->id }}</p>
@endforeach
```

## PHP

In some situations, it's useful to embed PHP code into your views. You can use the Blade @php directive to execute a block of plain PHP within your template:

```PHP
@php
//
@endphp
```

## URL

```
@url("path")
```

sample

```PHP
  <!-- Bootstrap CSS -->
  <link rel="stylesheet" href="@url('css/bootstrap.min.css')">
```

## View

When you want to use the content of another html file, we use @view

```HTML
<!DOCTYPE html>
<html lang="en" dir="ltr">
<head>
  <title>boot</title>
</head>
<body>

 @view('nav')

 @view('content',['content'=>$content])

 @view('bottom')

</body>
</html>

```