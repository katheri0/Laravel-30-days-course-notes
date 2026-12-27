---
title: "Day 22 - Make a Login and Registration System From Scratch: Part 2"
course: "30 Days to Learn Laravel"
course_version: "Laravel 11"
episode: 22
section: "Authentication"
status: "not-started"
source: "https://laracasts.com/series/30-days-to-learn-laravel-11/episodes/22"
---

# Day 22 — Make a Login and Registration System From Scratch: Part 2

> [!info] Course source
> Jeffrey Way · 30 Days to Learn Laravel · Episode 22  
> [Watch this lesson on Laracasts](https://laracasts.com/series/30-days-to-learn-laravel-11/episodes/22)

## Learning goal

Implement safe registration, login, and logout behavior using Laravel’s authentication APIs.

## What the lesson covers

Completes the manual registration and sign-in logic, including hashing passwords and establishing an authenticated session.

## Important concepts

- Hash passwords with Laravel’s `Hash` facade rather than encrypting or storing raw text.
- `Auth::attempt()` checks credentials and starts an authenticated session when successful.
- Regenerate the session after successful login to mitigate session fixation.
- Logout should clear authentication, invalidate the old session, and regenerate the CSRF token.
- A failed login should return a safe validation-style error without revealing whether the email or password was the incorrect part.

## Laravel example

> [!example] Illustrative code
> The code below is a study example showing the relevant Laravel 11 concept. It is not a verbatim transcript or a claim that Jeffrey typed this exact code.

```php
use Illuminate\Support\Facades\Auth;
use Illuminate\Support\Facades\Hash;

// Registration: after validating the submitted fields
$user = User::create([
    'name' => $validated['name'],
    'email' => $validated['email'],
    'password' => Hash::make($validated['password']),
]);

Auth::login($user);
$request->session()->regenerate();

return redirect()->intended('/');
```

```php
// Login
if (! Auth::attempt($request->only('email', 'password'))) {
    return back()->withErrors([
        'email' => 'The provided credentials do not match our records.',
    ])->onlyInput('email');
}

$request->session()->regenerate();
return redirect()->intended('/');
```

```php
// Logout
Auth::logout();
$request->session()->invalidate();
$request->session()->regenerateToken();
```

## Common mistakes and important details

- Never compare a plaintext password directly to a stored hash; use Laravel authentication APIs.
- Do not forget to regenerate the session after login.
- Logout should invalidate the session, not merely redirect to the home page.
- Only retain safe form input after failed authentication; never repopulate a password field.

## Remember

- Hash on registration; authenticate with `Auth::attempt()`; regenerate the session after login; invalidate it on logout.
- Use generic login errors to avoid unnecessarily disclosing account details.

## Try it locally

Trace the registration/login/logout sequence and identify where the session ID changes, where the password hash is created, and where the session is invalidated.

## Related lessons

[[21 - Make a Login and Registration System From Scratch - Part 1]] · [[23 - 6 Steps to Authorization Mastery]]
