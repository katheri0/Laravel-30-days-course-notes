---
title: "Day 14 - All You Need to Know About Pagination"
course: "30 Days to Learn Laravel"
course_version: "Laravel 11"
episode: 14
section: "Eloquent"
status: "not-started"
source: "https://laracasts.com/series/30-days-to-learn-laravel-11/episodes/14"
---
 
# Day 14 — All You Need to Know About Pagination

> [!info] Course source
> Jeffrey Way · 30 Days to Learn Laravel · Episode 14  
> [Watch this lesson on Laracasts](https://laracasts.com/series/30-days-to-learn-laravel-11/episodes/14)

## Learning goal

Return manageable slices of database records and let users navigate between pages.

## What the lesson covers

Replaces fetching every job record with paginated results and adds navigation links to the view.

## Important concepts

- Pagination limits the number of records returned for one page.
- `paginate()` calculates totals and generates page navigation; `simplePaginate()` uses a lighter previous/next approach.
- The paginator instance can be looped over in Blade.
- `links()` renders pagination controls using the configured pagination view.
- Pagination keeps applications responsive when tables grow.

## Laravel example

> [!example] Illustrative code
> The code below is a study example showing the relevant Laravel 11 concept. It is not a verbatim transcript or a claim that Jeffrey typed this exact code.

```php
// Controller or route action
$jobs = Job::with('employer')
    ->latest()
    ->paginate(10);

return view('jobs.index', [
    'jobs' => $jobs,
]);
```

```blade
@foreach ($jobs as $job)
    <article>
        <h2>{{ $job->title }}</h2>
    </article>
@endforeach

{{ $jobs->links() }}
```

## Common mistakes and important details

- Do not call `all()` before pagination; that loads the complete table into memory.
- Use the paginator returned from `paginate()` in the view, not a separately transformed array unless you intentionally preserve pagination metadata.
- Make sure your layout includes the styles required by the selected pagination theme.
- For a large dataset and simple next/previous navigation, consider cursor pagination when appropriate.

## Remember

- Paginate at the database query level.
- The paginator carries both the current records and metadata needed to render navigation.

## Try it locally

Display courses ten per page, retain a filter query string, and verify that page two shows a different slice of records.

## Related lessons

[[13 - Eager Loading and the N+1 Problem]] · [[15 - Understanding Database Seeders]]
