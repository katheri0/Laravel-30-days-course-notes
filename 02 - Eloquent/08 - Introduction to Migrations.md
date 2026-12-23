---
title: "Day 08 - Introduction to Migrations"
course: "30 Days to Learn Laravel"
course_version: "Laravel 11"
episode: 8
section: "Eloquent"
status: "not-started"
source: "https://laracasts.com/series/30-days-to-learn-laravel-11/episodes/8"
---

# Day 08 — Introduction to Migrations

> [!info] Course source
> Jeffrey Way · 30 Days to Learn Laravel · Episode 08 · 17m 00s  
> [Watch this lesson on Laracasts](https://laracasts.com/series/30-days-to-learn-laravel-11/episodes/8)

## Learning goal

Describe a database schema in PHP migrations and apply it consistently across environments.

## What the lesson covers

Explains why the growing job-board example needs a database and introduces migrations as version-controlled database structure.

## Important concepts

- A database stores application records beyond the lifetime of a single request or PHP process.
- A migration is a version-controlled description of a schema change.
- `Schema::create()` defines a new table; Blueprint methods define columns and indexes.
- `php artisan migrate` applies pending migrations; `php artisan migrate:rollback` reverses the latest batch when possible. and other commands ,`fresh` , `refresh`... search for them .
- Laravel migrations commonly use `$table->id()` and timestamps, and can define foreign keys and constraints.

## Laravel example

> [!example] Illustrative code
> The code below is a study example showing the relevant Laravel 11 concept. It is not a verbatim transcript or a claim that Jeffrey typed this exact code.

```bash
php artisan make:migration create_jobs_listings_table
php artisan migrate
```

```php
use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration {
    public function up(): void
    {
        Schema::create('jobs', function (Blueprint $table) {
            $table->id();
            $table->string('title');
            $table->string('salary')->nullable();
            $table->timestamps();
        });
    }

    public function down(): void
    {
        Schema::dropIfExists('jobs');
    }
};
```

## Common mistakes and important details

- A migration changes schema; it is not the same as inserting ordinary application records.
- The `down()` method should reverse the change made by `up()`.
- `migrate:fresh` drops all tables before migrating. Never run it casually against a database containing valuable data.
- A migration file is not applied simply because it exists; it must be executed by Artisan.

## Remember

- Migrations make schema changes repeatable and reviewable.
- The database schema should be kept in source control alongside the application.

## Try it locally

Create a `courses` table with a title, description, nullable published date, and timestamps. Inspect it in your database client.

## Related lessons

[[07 - Autoloading, Namespaces, and Models]] · [[09 - Meet Eloquent]]
