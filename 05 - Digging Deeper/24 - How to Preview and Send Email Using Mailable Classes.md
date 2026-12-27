---
title: "Day 24 - How to Preview and Send Email Using Mailable Classes"
course: "30 Days to Learn Laravel"
course_version: "Laravel 11"
episode: 24
section: "Digging Deeper"
status: "not-started"
source: "https://laracasts.com/series/30-days-to-learn-laravel-11/episodes/24"
---

# Day 24 — How to Preview and Send Email Using Mailable Classes

> [!info] Course source
> Jeffrey Way · 30 Days to Learn Laravel · Episode 24 · 13m 37s  
> [Watch this lesson on Laracasts](https://laracasts.com/series/30-days-to-learn-laravel-11/episodes/24)

## Learning goal

Represent an email as a reusable class that defines its subject and rendered content.

## What the lesson covers

Creates a Mailable class for a job-posted confirmation and demonstrates configuring, previewing, and sending email.

## Important concepts

- A Mailable class encapsulates an email’s envelope and content.
- The envelope describes metadata such as the subject; the content specifies the view and data.
- A Blade email view controls the message body.
- `Mail::to(...)->send(...)` sends a Mailable synchronously.
- Local development should use a safe mail testing provider or log driver rather than emailing real recipients accidentally.

## Laravel example

> [!example] Illustrative code
> The code below is a study example showing the relevant Laravel 11 concept. It is not a verbatim transcript or a claim that Jeffrey typed this exact code.

```bash
php artisan make:mail JobPosted
```

```php
// app/Mail/JobPosted.php
use Illuminate\Mail\Mailable;

class JobPosted extends Mailable
{
    public function __construct(public Job $job) {}

    public function envelope(): Envelope
    {
        return new Envelope(subject: 'Your job has been posted');
    }

    public function content(): Content
    {
        return new Content(view: 'mail.job-posted');
    }
}
```

```php
Mail::to($employer->user->email)->send(new JobPosted($job));
```

## Common mistakes and important details

- Do not hard-code credentials in `config` files or commit mail provider secrets.
- A Mailable class must be given the data its view needs; do not assume unrelated view variables are globally available.
- For development, use a mail testing inbox or log driver to avoid sending accidental external mail.
- Synchronous email sending can slow a web request; queues are introduced in the next lesson.

## Remember

- A Mailable packages the email’s subject and body.
- Use a dedicated Blade view for maintainable email markup and test the message before delivery.

## Try it locally

Create an `AccountCreated` Mailable with a dedicated Blade view and preview the rendered output using a local mail testing setup.

## Related lessons

[[23 - 6 Steps to Authorization Mastery]] · [[25 - Queues Are Easier Than You Think]]
