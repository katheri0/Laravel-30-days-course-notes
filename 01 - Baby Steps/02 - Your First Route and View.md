---
title: "Day 02 - Your First Route and View"
course: "30 Days to Learn Laravel"
course_version: "Laravel 11"
episode: 2
section: "Baby Steps"
status: "not-started"
source: "https://laracasts.com/series/30-days-to-learn-laravel-11/episodes/2"
---

# Day 02 — Your First Route and View

> [!info] Course source
> Jeffrey Way · 30 Days to Learn Laravel · Episode 02 · 6m 48s  
> [Watch this lesson on Laracasts](https://laracasts.com/series/30-days-to-learn-laravel-11/episodes/2)

## Learning goal

Connect a browser URL to a Laravel response and render HTML from a Blade template.

## What the lesson covers

Introduces web routing and Blade views by creating simple pages and following a request into the application.

## Important concepts

- A route maps an HTTP method and URI to code that returns a response.
- `routes/web.php` is the normal home for browser-facing routes; these routes use the web middleware group.
- `view()` renders a Blade template from `resources/views`.
- A Blade file uses the `.blade.php` extension. Laravel compiles Blade directives into PHP.
- A route closure is useful for small examples; controllers become preferable as behavior grows.

## Laravel example

> [!example] Illustrative code
> The code below is a study example showing the relevant Laravel 11 concept. It is not a verbatim transcript or a claim that Jeffrey typed this exact code.

```php
// routes/web.php
use Illuminate\Support\Facades\Route;

Route::get('/', function () {
    return view('home');
});

Route::get('/about', function () {
    return view('about');
});
```

```blade
{{-- resources/views/home.blade.php --}}
<h1>Home page</h1>
<p>Welcome to the application.</p>
```

## Common mistakes and important details

- The route URI `/about` and view name `about` are different things: the view name maps to `resources/views/about.blade.php`.
- Use `Route::get` for a page read; do not use a GET route to perform a destructive action.
- A route returning a view is still returning an HTTP response; the browser receives rendered HTML, not the Blade source.
- Avoid putting substantial application logic in route closures. Extract it when the route becomes difficult to scan or test.

## Remember

- Route = URL/method mapping; view = presentation template.
- A typical request flows through the web server, Laravel routing, route logic/controller, view rendering, and back to the browser.

## Try it locally

Add `/contact` and render `contact.blade.php`. Then inspect `php artisan route:list` and locate the route you created.

## Related lessons

[[01 - Hello, Laravel]] · [[03 - Create a Layout File Using Laravel Components]]
