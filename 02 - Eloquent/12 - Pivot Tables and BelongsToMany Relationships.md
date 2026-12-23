---
title: "Day 12 - Pivot Tables and BelongsToMany Relationships"
course: "30 Days to Learn Laravel"
course_version: "Laravel 11"
episode: 12
section: "Eloquent"
status: "not-started"
source: "https://laracasts.com/series/30-days-to-learn-laravel-11/episodes/12"
---

# Day 12 — Pivot Tables and BelongsToMany Relationships

> [!info] Course source
> Jeffrey Way · 30 Days to Learn Laravel · Episode 12  
> [Watch this lesson on Laracasts](https://laracasts.com/series/30-days-to-learn-laravel-11/episodes/12)

## Learning goal

Represent many-to-many data and use Eloquent’s `belongsToMany()` relationship.

## What the lesson covers

Introduces many-to-many relationships with jobs and tags, connected through an intermediate pivot table.

## Important concepts

- A many-to-many relationship means each job may have several tags and each tag may belong to several jobs.
- A pivot table stores the pairings, commonly with `job_id` and `tag_id`.
- `belongsToMany()` defines the relationship from each model.
- Eloquent follows a conventional pivot-table name based on the related model names; explicit names and keys can be supplied when needed.
- Relationship methods support operations such as `attach`, `detach`, and `sync`.

## Laravel example

> [!example] Illustrative code
> The code below is a study example showing the relevant Laravel 11 concept. It is not a verbatim transcript or a claim that Jeffrey typed this exact code.

```php
// app/Models/Job.php
public function tags()
{
    return $this->belongsToMany(Tag::class);
}
```

```php
// app/Models/Tag.php
public function jobs()
{
    return $this->belongsToMany(Job::class);
}
```

```php
$job->tags()->attach($tagId);
$job->tags()->sync([$phpTagId, $laravelTagId]);
$job->tags()->detach($tagId);
```

## Common mistakes and important details

- Do not store a comma-separated list of tag IDs in one column; use a pivot table for a relational many-to-many association.
- `attach()` can create duplicate pairings if the pivot table does not enforce uniqueness; `sync()` replaces the attached set.
- A pivot table needs the correct foreign keys and should normally prevent duplicate pairs.
- Use the relationship query method with parentheses when performing relationship operations.

## Remember

- A pivot table stores the association between two entity tables.
- `belongsToMany()` gives both models access to the shared relationship.

## Try it locally

Build a many-to-many relationship between `Course` and `Skill` with a `course_skill` pivot table. Attach and synchronize skills for a course.

## Related lessons

[[11 - Two Key Eloquent Relationship Types]] · [[13 - Eager Loading and the N+1 Problem]]
