---
title: "Day 15 - Understanding Database Seeders"
course: "30 Days to Learn Laravel"
course_version: "Laravel 11"
episode: 15
section: "Eloquent"
status: "not-started"
source: "https://laracasts.com/series/30-days-to-learn-laravel-11/episodes/15"
---

# Day 15 — Understanding Database Seeders

> [!info] Course source
> Jeffrey Way · 30 Days to Learn Laravel · Episode 15  
> [Watch this lesson on Laracasts](https://laracasts.com/series/30-days-to-learn-laravel-11/episodes/15)

## Learning goal

Create a repeatable database population workflow that can call factories and seed related records.

## What the lesson covers

Introduces database seeders as a repeatable way to populate tables with initial or sample records.

## Important concepts

- A seeder inserts known records into the database.
- `DatabaseSeeder` is the central seeder Laravel invokes by default.
- Seeders can call model factories to generate repeatable sample data.
- Seeders can call other seed classes to keep setup organized.
- `php artisan db:seed` runs the seeder; `migrate:fresh --seed` drops tables, recreates them, and seeds them.

## Laravel example

> [!example] Illustrative code
> The code below is a study example showing the relevant Laravel 11 concept. It is not a verbatim transcript or a claim that Jeffrey typed this exact code.

```php
// database/seeders/DatabaseSeeder.php
use App\Models\Job;
use Illuminate\Database\Seeder;

public function run(): void
{
    Job::factory()->count(20)->create();
}
```

```bash
php artisan db:seed
# Destructive for existing tables/data: development only
php artisan migrate:fresh --seed
```

## Common mistakes and important details

- Seeders are not migrations: migrations define schema; seeders insert data.
- `migrate:fresh` drops all tables. Never use it against a database whose data must be preserved.
- Do not place real passwords, tokens, or sensitive personal information in seed data.
- Keep production reference data and local-only fake data distinguishable.

## Remember

- Factories describe records; seeders coordinate inserting them.
- A seeded database makes local development and tests reproducible.

## Try it locally

Create a `CourseSeeder` that inserts a small set of fixed categories and uses a factory to generate sample courses.

## Related lessons

[[14 - All You Need to Know About Pagination]] · [[16 - Forms and CSRF Explained (with Examples)]]
