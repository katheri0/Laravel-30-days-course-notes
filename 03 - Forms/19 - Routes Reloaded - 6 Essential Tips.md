---
title: "Day 19 - Routes Reloaded - 6 Essential Tips"
course: "30 Days to Learn Laravel"
course_version: "Laravel 11"
episode: 19
section: "Forms"
status: "not-started"
source: "https://laracasts.com/series/30-days-to-learn-laravel-11/episodes/19"
---

# Day 19 — Routes Reloaded - 6 Essential Tips

> [!info] Course source
> Jeffrey Way · 30 Days to Learn Laravel · Episode 19  
> [Watch this lesson on Laracasts](https://laracasts.com/series/30-days-to-learn-laravel-11/episodes/19)

## Learning goal

Write clear, maintainable routes and use Laravel’s conventions to reduce repetitive routing code.

## What the lesson covers

Returns to routing and consolidates important techniques including implicit model binding, resource routes, and inspecting the route table.

## Important concepts

- Name routes so views and redirects can generate URLs with `route()`.
- Implicit route model binding resolves a route parameter into a model when the parameter name and type-hinted argument align.
- `Route::resource()` registers conventional CRUD routes for a controller.
- `php artisan route:list` displays registered routes and their methods, names, actions, and middleware.
- Route groups can share middleware, prefixes, and name prefixes.
- Constrain route parameters and keep specific paths from being captured by broader wildcard routes.

## Laravel example

> [!example] Illustrative code
> The code below is a study example showing the relevant Laravel 11 concept. It is not a verbatim transcript or a claim that Jeffrey typed this exact code.

```php
use App\Http\Controllers\JobController;
use App\Models\Job;
use Illuminate\Support\Facades\Route;

Route::get('/jobs/{job}', function (Job $job) {
    return view('jobs.show', ['job' => $job]);
})->name('jobs.show');

Route::resource('jobs', JobController::class);
```

```bash
php artisan route:list
php artisan route:list --name=jobs
```

## Common mistakes and important details

- Implicit model binding depends on matching parameter conventions; mismatched names may prevent the expected binding.
- A resource route generates multiple routes. Use `only()` or `except()` when not every action is needed.
- Do not define duplicate routes with the same method and URI and expect the order to be harmless.
- Route model binding is record resolution, not permission checking. Add authorization separately.

## Remember

- Use named routes instead of hard-coded URL strings.
- Use resource controllers for conventional CRUD and `route:list` to debug what Laravel has registered.

## Try it locally

Replace manually duplicated CRUD route declarations for `Course` with a resource route, then inspect the generated route names and methods.

## Related lessons

[[18 - Editing, Updating, and Deleting a Resource]] · [[20 - Starter Kits, Breeze, and Middleware]]
