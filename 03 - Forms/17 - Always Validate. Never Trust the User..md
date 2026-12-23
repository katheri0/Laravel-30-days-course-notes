---
title: "Day 17 - Always Validate. Never Trust the User."
course: "30 Days to Learn Laravel"
course_version: "Laravel 11"
episode: 17
section: "Forms"
status: "not-started"
source: "https://laracasts.com/series/30-days-to-learn-laravel-11/episodes/17"
---

# Day 17 — Always Validate. Never Trust the User.

> [!info] Course source
> Jeffrey Way · 30 Days to Learn Laravel · Episode 17  
> [Watch this lesson on Laracasts](https://laracasts.com/series/30-days-to-learn-laravel-11/episodes/17)

## Learning goal

Validate incoming request data before creating or updating application records.

## What the lesson covers

Adds server-side validation and demonstrates that browser input must be treated as untrusted.

## Important concepts

- Client-side validation improves usability but can be bypassed; server-side validation is mandatory.
- Laravel’s `$request->validate()` evaluates rules and redirects back with errors when validation fails.
- Validated data can be obtained from the validation result or `$request->validated()` when using a Form Request.
- Blade’s `@error` directive displays a field-specific validation message.
- Validation rules express constraints such as required, string, email, max, unique, and numeric.
- Validation and authorization are different: valid data does not imply the current user is allowed to perform the action.

## Laravel example

> [!example] Illustrative code
> The code below is a study example showing the relevant Laravel 11 concept. It is not a verbatim transcript or a claim that Jeffrey typed this exact code.

```php
public function store(Request $request)
{
    $validatedAttributes = $request->validate([
        'title' => ['required', 'string', 'max:255'],
        'salary' => ['required', 'string', 'max:50'],
    ]);

    Job::create($validatedAttributes);

    return redirect()->route('jobs.index');
}
```

```blade
<input name="title" value="{{ old('title') }}">

@error('title')
    <p class="text-red-600">{{ $message }}</p>
@enderror
```

## Common mistakes and important details

- Never trust `required` or `maxlength` in HTML as the only validation layer.
- Do not pass every request field directly into `create()`; use validated data and protect mass assignment.
- Validation rules should match the database column type and business rules.
- Do not display raw exception messages or unescaped user input as validation feedback.

## Remember

- Validate all incoming data on the server.
- Persist only the fields that passed validation and are intended for that operation.

## Try it locally

Add validation to a course creation endpoint: title required, slug unique, and duration a positive integer. Show field errors in Blade.

## Related lessons

[[16 - Forms and CSRF Explained (with Examples)]] · [[18 - Editing, Updating, and Deleting a Resource]]
