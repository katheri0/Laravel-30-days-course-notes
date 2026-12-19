---
title: "Day 05 - Style the Currently Active Navigation Link"
course: "30 Days to Learn Laravel"
course_version: "Laravel 11"
episode: 5
section: "Baby Steps"
status: "not-started"
source: "https://laracasts.com/series/30-days-to-learn-laravel-11/episodes/5"
---

# Day 05 — Style the Currently Active Navigation Link

> [!info] Course source
> Jeffrey Way · 30 Days to Learn Laravel · Episode 05  
> [Watch this lesson on Laracasts](https://laracasts.com/series/30-days-to-learn-laravel-11/episodes/5)

## Learning goal

Make navigation reflect the current route without duplicating whole navigation components.

## What the lesson covers

Uses Laravel’s request information to give the current page’s navigation item a distinct visual state.

## Important concepts

- Laravel exposes the current request through the request helper and Request object.
- `request()->is()` checks the current URL path against a pattern.
- Named routes and `request()->routeIs()` are generally more robust when route names are available.
- A component can accept a destination and label, then conditionally select active or inactive classes.
- The active state is a usability cue: it helps visitors understand where they are in the site.

## Laravel example

> [!example] Illustrative code
> The code below is a study example showing the relevant Laravel 11 concept. It is not a verbatim transcript or a claim that Jeffrey typed this exact code.

```php
// routes/web.php
Route::get('/', fn () => view('home'))->name('home');
Route::get('/about', fn () => view('about'))->name('about');
```

```blade
<a href="{{ route('about') }}"
   class="{{ request()->routeIs('about') ? 'font-bold text-blue-700' : 'text-gray-600' }}">
    About
</a>
```

For a reusable component, pass a route name and label as props and apply the same condition inside the component.

## Common mistakes and important details

- Do not compare the full absolute URL when all you need is the route name or path.
- A path check such as `request()->is('jobs/*')` may match nested URLs; check whether that breadth is intended.
- Avoid duplicating separate active/inactive anchors. Keep one link and conditionally change its classes.
- If the route is named, prefer `route()` for the link destination instead of hard-coding the path.

## Remember

- The request tells the application which page is currently being requested.
- Named-route matching is less coupled to the visible URL structure than hard-coded string comparisons.

## Try it locally

Name three routes and add an active state to each corresponding navigation link. Test a nested route and decide whether the parent navigation item should remain active.

## Related lessons

[[04 - Make a Pretty Layout Using TailwindCSS]] · [[06 - View Data and Route Wildcards]]
