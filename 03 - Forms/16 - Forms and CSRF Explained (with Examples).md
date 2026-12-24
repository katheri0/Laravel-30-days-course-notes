---
title: "Day 16 - Forms and CSRF Explained (with Examples)"
course: "30 Days to Learn Laravel"
course_version: "Laravel 11"
episode: 16
section: "Forms"
status: "not-started"
source: "https://laracasts.com/series/30-days-to-learn-laravel-11/episodes/16"
---

# Day 16 — Forms and CSRF Explained (with Examples)

> [!info] Course source
> Jeffrey Way · 30 Days to Learn Laravel · Episode 16 · 23m 52s  
> [Watch this lesson on Laracasts](https://laracasts.com/series/30-days-to-learn-laravel-11/episodes/16)

## Learning goal

Create a form that submits to Laravel safely and understand why state-changing requests require CSRF protection.

## What the lesson covers

Introduces form submission, request data, route organization, and cross-site request forgery protection.

## Important concepts

- A browser form submits data to a route using an HTTP method such as GET or POST.
- GET is for retrieving resources; POST is commonly used to create a resource.
- Laravel’s web middleware checks a CSRF token on state-changing browser requests.
- Blade’s `@csrf` directive inserts the hidden token field.
- Input values are available through the request object, and validation should happen before persistence.
- Route ordering matters when a static URI such as `/jobs/create` could be mistaken for a wildcard such as `/jobs/{job}`.

## Laravel example

> [!example] Illustrative code
> The code below is a study example showing the relevant Laravel 11 concept. It is not a verbatim transcript or a claim that Jeffrey typed this exact code.

```php
// routes/web.php
Route::get('/jobs/create',function() {
return view('jobs.create');
});
  
Route::post('/jobs', function () {
Job::create([
'employer_id' => 1,//<- this is hardcoded , not good .
'title' => request('title'),
'salary' => request('salary'),
'company' => request('company'),
]);
return redirect('/jobs');
});
```

```blade
<form method="POST" action='/jobs'>
    @csrf

    <label for="title">Job title</label>
    <input id="title" name="title" type="text">
    <input id="salary " name="salary" type="text">
    <input id="company " name="company" type="text">
    <button type="submit">Create job</button>
</form>
```

## Common mistakes and important details

- Do not omit `@csrf` from forms handled by the web middleware group.
- Do not use GET to create, update, or delete records.
- A form’s `name` attribute determines the request input key; an `id` is mainly for labels and DOM interaction.
- Place specific routes such as `/jobs/create` before broad wildcard routes such as `/jobs/{job}` when route matching could conflict.

## Remember

- CSRF helps ensure a state-changing request came from a page generated for the user’s session.
- Use the appropriate HTTP method and include the CSRF token in browser forms.

## Try it locally

Build a create-course form with a POST route and `@csrf`. Inspect the browser request and confirm Laravel rejects a request missing the token.

## Related lessons

[[15 - Understanding Database Seeders]] · [[17 - Always Validate. Never Trust the User.]]
