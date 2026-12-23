---
title: Day 11 - Two Key Eloquent Relationship Types
course: 30 Days to Learn Laravel
course_version: Laravel 11
episode: 11
section: Eloquent
status: not-started
source: https://laracasts.com/series/30-days-to-learn-laravel-11/episodes/11
---

# Day 11 — Two Key Eloquent Relationship Types

> [!info] Course source
> Jeffrey Way · 30 Days to Learn Laravel · Episode 11 · 7m 47s  
> [Watch this lesson on Laracasts](https://laracasts.com/series/30-days-to-learn-laravel-11/episodes/11)

## Learning goal

Model one-to-many data relationships in both directions using Eloquent.

## What the lesson covers

Defines the relationship between a job and its employer using `belongsTo` and `hasMany`.

## Important concepts

- A job belongs to one employer; an employer can have many jobs.
- `belongsTo()` is normally defined on the model containing the foreign key.
- `hasMany()` is defined on the parent model whose related records contain the foreign key.
- The conventional foreign key for `Employer` is `employer_id` on the `jobs` table.
- Relationships are methods on models and can be used as properties for lazy-loaded results or as query builders.

## Laravel example

> [!example] Illustrative code
> The code below is a study example showing the relevant Laravel 11 concept. It is not a verbatim transcript or a claim that Jeffrey typed this exact code.

```php
// app/Models/Job.php
public function employer()
{
    return $this->belongsTo(Employer::class);
}
```

```php
// app/Models/Employer.php
public function jobs()
{
    return $this->hasMany(Job::class);
}
```

```php
$job = Job::findOrFail(1);
echo $job->employer->name;

$employer = Employer::findOrFail(1);
$jobs = $employer->jobs;
```

## Common mistakes and important details

- The foreign key usually lives on the child table (`jobs.employer_id`).
- Do not reverse the relationship methods: the job belongs to the employer, not the other way around.
- Accessing `$employer->jobs` retrieves the collection; calling `$employer->jobs()` gives a relationship query that can be further constrained.
- The related table and foreign-key names must follow Laravel conventions or be specified explicitly.

## Remember

- `belongsTo` describes the model that holds the foreign key.
- `hasMany` describes the parent-to-children direction.

## Try it locally

Add `Category` and `Course` models where one category has many courses. Define both relationship methods and retrieve records in both directions.

## Related lessons

[[10 - Model Factories]] · [[12 - Pivot Tables and BelongsToMany Relationships]]
