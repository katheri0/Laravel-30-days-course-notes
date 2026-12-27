---
title: "Day 23 - 6 Steps to Authorization Mastery"
course: "30 Days to Learn Laravel"
course_version: "Laravel 11"
episode: 23
section: "Authentication"
status: "not-started"
source: "https://laracasts.com/series/30-days-to-learn-laravel-11/episodes/23"
---

# Day 23 — 6 Steps to Authorization Mastery

> [!info] Course source
> Jeffrey Way · 30 Days to Learn Laravel · Episode 23  
> [Watch this lesson on Laracasts](https://laracasts.com/series/30-days-to-learn-laravel-11/episodes/23)

## Learning goal

Separate identity from permissions and enforce access rules around application resources.

## What the lesson covers

Introduces authorization techniques for deciding whether an authenticated user is allowed to perform a particular action.

## Important concepts

- Authentication establishes the user’s identity; authorization evaluates the user’s permission to act.
- A simple ownership rule can compare the signed-in user to the owner of a resource.
- Gates define authorization logic for actions that may not map neatly to one model.
- Policies organize authorization rules around a model or resource.
- Controller authorization can use `$this->authorize()` or `Gate::authorize()` depending on the setup.
- Blade can hide or show interface elements with `@can`, but server-side authorization must still protect the action.

## Laravel example

> [!example] Illustrative code
> The code below is a study example showing the relevant Laravel 11 concept. It is not a verbatim transcript or a claim that Jeffrey typed this exact code.

```php
// Example ownership check in a controller
public function edit(Job $job)
{
    abort_unless($job->employer->user->is(auth()->user()), 403);

    return view('jobs.edit', ['job' => $job]);
}
```

```php
// Example policy-style authorization
$this->authorize('update', $job);
```

```blade
@can('update', $job)
    <a href="{{ route('jobs.edit', $job) }}">Edit job</a>
@endcan
```

## Common mistakes and important details

- Hiding an Edit button is not security. A user can still send a request directly.
- Authentication middleware alone does not prove the user owns the record.
- Avoid scattering slightly different ownership checks through many controllers; centralize repeated rules in a policy.
- Return 403 for a user who is authenticated but forbidden; a missing resource is typically 404.

## Remember

- Authorization is permission checking after identity is known.
- Policies and gates centralize rules; enforce them on the server for every protected action.

## Try it locally

Write an authorization rule for updating a course: only its owner may edit it. Apply the rule to the controller action, not only the Blade button.

## Related lessons

[[22 - Make a Login and Registration System From Scratch - Part 2]] · [[24 - How to Preview and Send Email Using Mailable Classes]]
