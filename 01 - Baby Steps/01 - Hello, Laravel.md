---
title: "Day 01 - Hello, Laravel"
course: "30 Days to Learn Laravel"
course_version: "Laravel 11"
episode: 1
section: "Baby Steps"
status: "not-started"
source: "https://laracasts.com/series/30-days-to-learn-laravel-11/episodes/1"
---

# Day 01 — Hello, Laravel

> [!info] Course source
> Jeffrey Way · 30 Days to Learn Laravel · Episode 01 · 8m 39s  
> [Watch this lesson on Laracasts](https://laracasts.com/series/30-days-to-learn-laravel-11/episodes/1)

## Learning goal

Prepare a working Laravel environment and understand what the course will build.

## What the lesson covers

Course introduction and development-environment setup. The episode establishes the course project and gets the learner ready to work locally.

## Important concepts

- Laravel is a PHP framework: it provides conventions and reusable components for routing, database access, rendering, validation, authentication, and more.
- A local development environment needs compatible PHP, Composer, Node.js/npm for frontend assets, and a database when the project needs one.
- Composer installs PHP packages and autoloads classes. npm installs and runs frontend tooling; it is not a replacement for Composer.
- Artisan is Laravel’s command-line interface. It is commonly invoked with `php artisan`.
- The course builds toward a job-board application, so examples gradually move from simple pages to jobs, employers, users, and tags.

## Laravel example

> [!example] Illustrative code
> The code below is a study example showing the relevant Laravel 11 concept. It is not a verbatim transcript or a claim that Jeffrey typed this exact code.

```bash
# Check the tools available in your environment
php -v
composer --version
node --version
npm --version

# In an existing Laravel project
composer install
npm install
php artisan --version

# Start Laravel's local development server
php artisan serve

# Start Vite's frontend development server in another terminal
npm run dev
``` 

For a newly created project, use the Laravel installer or Composer workflow documented for your chosen Laravel 11 setup. The exact command depends on the installer and environment you use.

## Common mistakes and important details

- Do not assume the instructor’s local environment is required. Herd is one possible local environment; on Ubuntu, an existing DDEV setup is also valid.
- Do not confuse PHP dependencies (`composer install`) with JavaScript dependencies (`npm install`). They serve different parts of the application.
- Do not expose `.env` or commit secrets. The committed `.env.example` is a template, not a place for production credentials.
- Do not continue while PHP, Composer, or Node versions are incompatible with the project; check the course-era requirements first.

## Remember

- Laravel is the application framework; Composer manages PHP packages; npm manages frontend packages; Artisan provides framework commands.
- The course is specifically the archived Laravel 11 edition. Keep that version context in mind when comparing newer tutorials.

## Try it locally

Open the starter project, identify `app`, `bootstrap`, `config`, `database`, `public`, `resources`, `routes`, and `storage`, then explain in one sentence what each directory is for.

## Related lessons

[[02 - Your First Route and View]]
