---
title: "Day 25 - Queues Are Easier Than You Think"
course: "30 Days to Learn Laravel"
course_version: "Laravel 11"
episode: 25
section: "Digging Deeper"
status: "not-started"
source: "https://laracasts.com/series/30-days-to-learn-laravel-11/episodes/25"
---

# Day 25 — Queues Are Easier Than You Think

> [!info] Course source
> Jeffrey Way · 30 Days to Learn Laravel · Episode 25  
> [Watch this lesson on Laracasts](https://laracasts.com/series/30-days-to-learn-laravel-11/episodes/25)

## Learning goal

Understand asynchronous job dispatch, queue drivers, and workers.

## What the lesson covers

Introduces queues as a way to move slow work, such as sending mail, out of the immediate web request.

## Important concepts

- A synchronous task runs during the current request; a queued task is stored for a worker to process later.
- Queues improve perceived response time for work that does not need to finish before returning a response.
- A queue connection determines where queued jobs are stored, such as a database or Redis.
- A worker process listens for and executes queued jobs.
- Mailables and jobs can implement `ShouldQueue` to be processed asynchronously.

## Laravel example

> [!example] Illustrative code
> The code below is a study example showing the relevant Laravel 11 concept. It is not a verbatim transcript or a claim that Jeffrey typed this exact code.

```php
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Mail\Mailable;

class JobPosted extends Mailable implements ShouldQueue
{
    // Mailable definition...
}
```

```bash
# Configure a queue connection in .env, then create/run its storage as needed
php artisan make:queue-table
php artisan migrate
php artisan queue:work
```

The exact queue-table generator command depends on the Laravel version and the files already present in the application.

## Common mistakes and important details

- Dispatching a queued task does not execute it immediately; a worker must be running.
- Do not confuse the queue connection with the worker process.
- Queue workers are long-running processes; restart/deploy them appropriately when code changes.
- Jobs should be safe to retry. Avoid non-idempotent side effects that would cause duplicate charges or repeated actions.

## Remember

- Queues move work outside the web request.
- The application dispatches; a worker consumes and executes the queued task.

## Try it locally

Queue a confirmation email and observe the difference between dispatching the message and having a worker process it.

## Related lessons

[[24 - How to Preview and Send Email Using Mailable Classes]] · [[26 - Get Your Build Process in Order]]
