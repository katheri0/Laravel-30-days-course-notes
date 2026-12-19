---
title: "Day 07 - Autoloading, Namespaces, and Models"
course: "30 Days to Learn Laravel"
course_version: "Laravel 11"
episode: 7
section: "Baby Steps"
status: "not-started"
source: "https://laracasts.com/series/30-days-to-learn-laravel-11/episodes/7"
---

# Day 07 — Autoloading, Namespaces, and Models

> [!info] Course source
> Jeffrey Way · 30 Days to Learn Laravel · Episode 07  
> [Watch this lesson on Laracasts](https://laracasts.com/series/30-days-to-learn-laravel-11/episodes/7)

## Learning goal

Move domain data and behavior out of route files and understand how PHP locates application classes.

## What the lesson covers

Introduces PSR-4 autoloading, PHP namespaces, and the Model role in the MVC pattern as the job example grows.

## Important concepts

- Composer’s PSR-4 autoloader maps namespaces to directories, so classes can be loaded without manual `require` calls.
- A namespace groups classes and prevents unrelated classes from colliding by name.
- Laravel’s application classes commonly live under the `App` namespace; models are conventionally placed in `app/Models`.
- MVC separates concerns: a model represents application data/domain behavior, a view renders presentation, and a controller coordinates a request.
- A plain PHP class used for domain data is not automatically an Eloquent model; Eloquent models extend Laravel’s Model class.

## Laravel example

> [!example] Illustrative code
> The code below is a study example showing the relevant Laravel 11 concept. It is not a verbatim transcript or a claim that Jeffrey typed this exact code.

```php
<?php
// app/Models/Job.php
namespace App\Models;

class Job
{
    public function __construct(
        public string $title,
        public string $salary,
    ) {}
}
```

```php
// routes/web.php
use App\Models\Job;
use Illuminate\Support\Facades\Route;

Route::get('/jobs', function () {
    $jobs = [
        new Job('PHP Developer', '$85,000'),
        new Job('UI Designer', '$70,000'),
    ];

    return view('jobs.index', compact('jobs'));
});
```

## Common mistakes and important details

- The namespace must agree with the class’s PSR-4 location and Composer configuration.
- A PHP class name is case-sensitive in practice across many environments; keep file and class naming consistent.
- Do not manually include every class file when Composer autoloading is configured.
- Do not confuse a simple model/domain object with an Eloquent model that communicates with a database.

## Remember

- Namespaces identify classes; PSR-4 tells Composer where to find them.
- Separating data logic from routes keeps the application easier to extend.

## Try it locally

Create a `Course` class under `App\Models`, instantiate two courses in a route, and pass them to a Blade view.

## Related lessons

[[06 - View Data and Route Wildcards]] · [[08 - Introduction to Migrations]]
