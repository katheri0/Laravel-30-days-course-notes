---
title: "Day 10 - Model Factories"
course: "30 Days to Learn Laravel"
course_version: "Laravel 11"
episode: 10
section: "Eloquent"
status: "not-started"
source: "https://laracasts.com/series/30-days-to-learn-laravel-11/episodes/10"
---

# Day 10 — Model Factories

> [!info] Course source
> Jeffrey Way · 30 Days to Learn Laravel · Episode 10  
> [Watch this lesson on Laracasts](https://laracasts.com/series/30-days-to-learn-laravel-11/episodes/10)

## Learning goal

Generate predictable collections of fake database records without manually inserting every row.

## What the lesson covers

Uses model factories to generate realistic sample records for local development and automated tests.

## Important concepts

- A factory describes how to create a model’s attribute set.
- Laravel factories commonly use Faker helpers for names, text, dates, numbers, and other realistic-looking data.
- `Model::factory()->create()` persists generated records; `make()` creates in-memory model instances without saving.
- Factories support states for common variations and can be connected to relationships.
- Factories are useful for tests, seeders, and quickly populating a local database.

## Laravel example

> [!example] Illustrative code
> The code below is a study example showing the relevant Laravel 11 concept. It is not a verbatim transcript or a claim that Jeffrey typed this exact code.

```bash
php artisan make:factory JobFactory --model=Job
```

```php
// database/factories/JobFactory.php
public function definition(): array
{
    return [
        'title' => fake()->jobTitle(),
        'salary' => '$' . fake()->numberBetween(50000, 120000),
    ];
}
```

```php
use App\Models\Job;

Job::factory()->count(10)->create();
```

## Common mistakes and important details

- `make()` does not persist records; `create()` does.
- Factories require the model and database schema to agree on field names and types.
- Fake data should not be mistaken for production data or real user information.
- Use factories to create test fixtures instead of relying on a developer’s manually populated local database.

## Remember

- Factories describe how sample models are built.
- They make repeatable data setup fast for both testing and development.

## Try it locally

Create a factory for `Course` and generate ten records with different titles and publication statuses.

## Related lessons

[[09 - Meet Eloquent]] · [[11 - Two Key Eloquent Relationship Types]]
