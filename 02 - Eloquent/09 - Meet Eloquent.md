---
title: "Day 09 - Meet Eloquent"
course: "30 Days to Learn Laravel"
course_version: "Laravel 11"
episode: 9
section: "Eloquent"
status: "not-started"
source: "https://laracasts.com/series/30-days-to-learn-laravel-11/episodes/9"
---

# Day 09 — Meet Eloquent

> [!info] Course source
> Jeffrey Way · 30 Days to Learn Laravel · Episode 09 · 18m 16s  
> [Watch this lesson on Laracasts](https://laracasts.com/series/30-days-to-learn-laravel-11/episodes/9)

## Learning goal

Use an Eloquent model to represent a database table and work with records as PHP objects.

## What the lesson covers

Introduces Eloquent ORM and replaces hard-coded job records with database-backed models and queries.

## Important concepts

- ORM means Object-Relational Mapper: it maps relational database records to objects in application code.
- An Eloquent model typically corresponds to a database table and represents an individual row as an object.
- Models conventionally use singular StudlyCase names while tables use plural snake_case names.
- Eloquent supports retrieval, creation, updating, deletion, and query composition.
- The query builder can filter and sort records before they are retrieved.

## Laravel example

> [!example] Illustrative code
> The code below is a study example showing the relevant Laravel 11 concept. It is not a verbatim transcript or a claim that Jeffrey typed this exact code.

```bash
php artisan make:model Job
```

```php
use App\Models\Job;

// Retrieve records
$jobs = Job::all();
$recentJobs = Job::latest()->get();
$job = Job::find(1);

// Create a record (after configuring mass assignment)
$job = Job::create([
    'title' => 'Laravel Developer',
    'salary' => '$90,000',
]);

// Update and delete
$job->update(['salary' => '$95,000']);
$job->delete();
```

## Common mistakes and important details

- `all()` retrieves every matching row; it is not suitable for unbounded tables in production.
- A `Builder` query is not the same as a retrieved collection: call `get()`, `first()`, or another terminal method to execute it.
- Mass assignment is protected by default. Configure `$fillable` or `$guarded` deliberately before using `create()` or `update()` with arrays.
- A missing record from `find()` returns `null`; use `findOrFail()` when a 404-style failure is desired in a web request.

## Remember

- Eloquent is Laravel’s ORM.
- Models make database records feel like PHP objects while allowing expressive queries.

## Try it locally

Create a `Course` Eloquent model, migrate its table, insert a record, retrieve it, update a field, and delete it using Tinker.

## Related lessons

[[08 - Introduction to Migrations]] · [[10 - Model Factories]]
