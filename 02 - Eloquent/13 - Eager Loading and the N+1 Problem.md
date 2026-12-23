---
title: "Day 13 - Eager Loading and the N+1 Problem"
course: "30 Days to Learn Laravel"
course_version: "Laravel 11"
episode: 13
section: "Eloquent"
status: "not-started"
source: "https://laracasts.com/series/30-days-to-learn-laravel-11/episodes/13"
---

# Day 13 — Eager Loading and the N+1 Problem

> [!info] Course source
> Jeffrey Way · 30 Days to Learn Laravel · Episode 13  
> [Watch this lesson on Laracasts](https://laracasts.com/series/30-days-to-learn-laravel-11/episodes/13)

## Learning goal

Load related records efficiently when rendering a collection of models.

## What the lesson covers

Explains how lazy-loaded relationships can generate too many database queries and how eager loading avoids the common N+1 pattern.

## Important concepts

- Lazy loading retrieves a relationship when it is first accessed on a model.
- The N+1 problem happens when one query retrieves N parent rows and then an additional query runs for each parent’s relationship.
- `with()` eager-loads a relationship as part of the initial query process.
- Eager loading can be nested and constrained when only certain related records are needed.
- The correct strategy depends on what the view or service actually uses.

## Laravel example

> [!example] Illustrative code
> The code below is a study example showing the relevant Laravel 11 concept. It is not a verbatim transcript or a claim that Jeffrey typed this exact code.

```php
// Potential N+1: one query for jobs, then a query per employer
$jobs = Job::latest()->get();

foreach ($jobs as $job) {
    echo $job->employer->name;
}

// Eager load employers up front
$jobs = Job::with('employer')->latest()->get();

foreach ($jobs as $job) {
    echo $job->employer->name;
}
```

## Common mistakes and important details

- Eager loading is not automatically better for every query; load relationships the page actually needs.
- Adding `with()` after a collection has already been retrieved does not retroactively eager-load it; plan the relationship before retrieval or use collection loading helpers.
- The N+1 problem is about query count and access patterns, not simply the number of rows.
- Avoid fixing N+1 by writing a large manual join when Eloquent relationships already express the domain clearly.

## Remember

- Lazy loading is convenient but can produce repeated queries in loops.
- Use eager loading when you know a collection’s related data will be needed.

## Try it locally

Render a list of jobs with employer names. Compare the query pattern for lazy loading and `Job::with('employer')`.

## Related lessons

[[12 - Pivot Tables and BelongsToMany Relationships]] · [[14 - All You Need to Know About Pagination]]
