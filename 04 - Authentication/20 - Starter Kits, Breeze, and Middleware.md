---
title: "Day 20 - Starter Kits, Breeze, and Middleware"
course: "30 Days to Learn Laravel"
course_version: "Laravel 11"
episode: 20
section: "Authentication"
status: "not-started"
source: "https://laracasts.com/series/30-days-to-learn-laravel-11/episodes/20"
---

# Day 20 — Starter Kits, Breeze, and Middleware

> [!info] Course source
> Jeffrey Way · 30 Days to Learn Laravel · Episode 20  
> [Watch this lesson on Laracasts](https://laracasts.com/series/30-days-to-learn-laravel-11/episodes/20)

## Learning goal

Understand what a starter kit scaffolds and how middleware protects routes that require a signed-in user.

## What the lesson covers

Introduces Laravel Breeze as an authentication starter kit and middleware as a way to filter incoming requests.

## Important concepts

- A starter kit provides a starting implementation for common interface and authentication flows.
- Laravel Breeze scaffolds login, registration, password reset, and related authentication views/routes for the selected stack.
- Middleware runs before or after a request reaches the route action and can allow, redirect, or reject a request.
- The `auth` middleware restricts routes to authenticated users; `guest` is commonly used for visitors who are not signed in.
- The course uses Breeze as a practical starting point before exploring authentication mechanics manually.

## Laravel example

> [!example] Illustrative code
> The code below is a study example showing the relevant Laravel 11 concept. It is not a verbatim transcript or a claim that Jeffrey typed this exact code.

```bash
# Typical Breeze installation flow for the Laravel 11 course stack
composer require laravel/breeze --dev
php artisan breeze:install blade
npm install
npm run build
php artisan migrate
```

```php
Route::middleware('auth')->group(function () {
    Route::get('/dashboard', function () {
        return view('dashboard');
    })->name('dashboard');
});
```

The exact Breeze prompt/options can vary with package versions; follow the Laravel 11 course’s package instructions.

## Common mistakes and important details

- Do not assume a Breeze installation for Laravel 11 is identical to starter-kit commands in newer Laravel releases.
- Installing a starter kit does not mean every application route should be protected by `auth`.
- Middleware is not the same as authorization policy: `auth` verifies sign-in, not ownership of a specific record.
- Run frontend asset installation/build steps after the scaffold changes frontend dependencies.

## Remember

- Starter kits accelerate setup but remain code you should inspect and understand.
- Middleware is a request filter; authentication middleware checks identity before protected routes run.

## Try it locally

Install or inspect Breeze in a disposable Laravel 11 project. Trace a guest request to `/dashboard` and note where the redirect is handled.

## Related lessons

[[19 - Routes Reloaded - 6 Essential Tips]] · [[21 - Make a Login and Registration System From Scratch - Part 1]]
