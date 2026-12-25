---
title: "Day 21 - Make a Login and Registration System From Scratch: Part 1"
course: "30 Days to Learn Laravel"
course_version: "Laravel 11"
episode: 21
section: "Authentication"
status: "not-started"
source: "https://laracasts.com/series/30-days-to-learn-laravel-11/episodes/21"
---

# Day 21 — Make a Login and Registration System From Scratch: Part 1

> [!info] Course source
> Jeffrey Way · 30 Days to Learn Laravel · Episode 21  
> [Watch this lesson on Laracasts](https://laracasts.com/series/30-days-to-learn-laravel-11/episodes/21)

## Learning goal

Understand the pieces required before writing the authentication controller logic.

## What the lesson covers

Begins a manual authentication implementation by building the form and route structure for registration and login.

## Important concepts

- Authentication answers “who is the user?”; authorization answers “what may this user do?”.
- Registration and login need separate GET routes to display forms and POST routes to process submissions.
- A session allows the server to remember an authenticated user across requests.
- A dedicated controller such as `RegisteredUserController` or `SessionController` keeps the routes file focused.
- Forms should include CSRF protection and server-side validation.

## Laravel example

> [!example] Illustrative code
> The code below is a study example showing the relevant Laravel 11 concept. It is not a verbatim transcript or a claim that Jeffrey typed this exact code.

```php
Route::get('/register', [RegisteredUserController::class, 'create'])
    ->middleware('guest')
    ->name('register');

Route::post('/register', [RegisteredUserController::class, 'store'])
    ->middleware('guest');

Route::get('/login', [SessionController::class, 'create'])
    ->middleware('guest')
    ->name('login');

Route::post('/login', [SessionController::class, 'store'])
    ->middleware('guest');
```

```blade
<form method="POST" action="/register">
    @csrf
    <input name="name" autocomplete="name">
    <input name="email" type="email" autocomplete="email">
    <input name="password" type="password" autocomplete="new-password">
    <button type="submit">Create account</button>
</form>
```

## Common mistakes and important details

- A form page route and its submission route have different jobs; do not merge their responsibilities without a clear reason.
- Do not store plaintext passwords. Password hashing belongs in the registration processing logic.
- Use `guest` middleware for login/register pages when authenticated users should not revisit them.
- Do not assume a user is authenticated merely because the registration form submitted successfully.

## Remember

- Authentication involves routes, forms, validated input, password handling, and session state.
- Separating controllers makes the flow easier to reason about.

## Try it locally

Map the GET and POST routes for registration and login. Identify which middleware should apply to each route before implementing the controller.

## Related lessons

[[20 - Starter Kits, Breeze, and Middleware]] · [[22 - Make a Login and Registration System From Scratch - Part 2]]
