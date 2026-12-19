---
title: "Day 06 - View Data and Route Wildcards"
course: "30 Days to Learn Laravel"
course_version: "Laravel 11"
episode: 6
section: "Baby Steps"
status: "not-started"
source: "https://laracasts.com/series/30-days-to-learn-laravel-11/episodes/6"
---

# Day 06 — View Data and Route Wildcards

> [!info] Course source
> Jeffrey Way · 30 Days to Learn Laravel · Episode 06  
> [Watch this lesson on Laracasts](https://laracasts.com/series/30-days-to-learn-laravel-11/episodes/6)

## Learning goal

Render dynamic content by combining route parameters with data passed to a Blade template.

## What the lesson covers

Passes data from a route into a view and introduces dynamic URL segments for individual job pages.

## Important concepts

- The second argument to `view()` can be an associative array; its keys become variables in the view.
- A route wildcard such as `{job}` captures one segment of the URL.
- A route closure can receive the captured route parameter as an argument.
- Route parameters and query-string parameters are different: `/jobs/12` contains a path parameter; `/jobs?page=2` contains a query parameter.
- The course begins with a simple job-listing example to demonstrate dynamic page content.

## Laravel example

> [!example] Illustrative code
> The code below is a study example showing the relevant Laravel 11 concept. It is not a verbatim transcript or a claim that Jeffrey typed this exact code.

```php
// routes/web.php
Route::get('/jobs/{job}', function (string $job) {
    $jobs = [
        1 => ['title' => 'Developer', 'salary' => '$80,000'],
        2 => ['title' => 'Designer', 'salary' => '$72,000'],
    ];

    abort_unless(isset($jobs[$job]), 404);

    return view('jobs.show', [
        'job' => $jobs[$job],
    ]);
});
```

```blade
{{-- resources/views/jobs/show.blade.php --}}
<h1>{{ $job['title'] }}</h1>
<p>{{ $job['salary'] }}</p>
```

## Common mistakes and important details

- Do not assume a URL parameter is a valid database record. Validate or resolve it and return a 404 when it does not exist.
- Associative keys must match the variables expected in the Blade view.
- Escape displayed strings with Blade’s `{{ }}` syntax.
- A wildcard captures one path segment, not an arbitrary multi-segment path.

## Remember

- Pass view data explicitly and use clear variable names.
- A dynamic route can serve many records through one route definition.

## Try it locally

Create `/courses/{course}` using an in-memory array of courses. Render the selected course title and return 404 for an unknown ID.

## Related lessons

[[05 - Style the Currently Active Navigation Link]] · [[07 - Autoloading, Namespaces, and Models]]
