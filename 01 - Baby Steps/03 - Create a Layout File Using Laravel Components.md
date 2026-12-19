---
title: "Day 03 - Create a Layout File Using Laravel Components"
course: "30 Days to Learn Laravel"
course_version: "Laravel 11"
episode: 3
section: "Baby Steps"
status: "not-started"
source: "https://laracasts.com/series/30-days-to-learn-laravel-11/episodes/3"
---

# Day 03 — Create a Layout File Using Laravel Components

> [!info] Course source
> Jeffrey Way · 30 Days to Learn Laravel · Episode 03 · 11m 29s  
> [Watch this lesson on Laracasts](https://laracasts.com/series/30-days-to-learn-laravel-11/episodes/3)

## Learning goal

Remove repeated page markup by creating a shared layout component and passing page content through a slot.

## What the lesson covers

Builds a small multi-page layout and extracts repeated markup into a reusable Blade component.

## Important concepts

- Repeated HTML across pages is a maintenance problem: a shared layout keeps navigation, document structure, and common styling in one place.
- Blade anonymous components can be stored in `resources/views/components` and invoked with an `x-` tag.
- The default component slot represents the content placed between the component tags.
- A layout component can provide the document shell while each page supplies its own heading and body.
- Components support composition: a page can be built from smaller reusable view pieces.

## Laravel example

> [!example] Illustrative code
> The code below is a study example showing the relevant Laravel 11 concept. It is not a verbatim transcript or a claim that Jeffrey typed this exact code.

```blade
{{-- resources/views/components/layout.blade.php --}}
<!doctype html>
<html lang="en">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>{{ $title ?? 'Job Board' }}</title>
</head>
<body>
    <nav>
        <a href="/">Home</a>
        <a href="/about">About</a>
        <a href="/contact">Contact</a>
    </nav>

    <main>{{ $slot }}</main>
</body>
</html>
```

```blade
{{-- resources/views/home.blade.php --}}
<x-layout title="Home">
    <h1>Home page</h1>
    <p>Welcome.</p>
</x-layout>
```

## Common mistakes and important details

- A component file name and component tag must match Laravel’s naming conventions: `layout.blade.php` becomes `<x-layout>`.
- The `$slot` is not a global variable; it represents the content passed between the component tags.
- Do not copy the entire HTML document into every page after creating a layout component.
- Escape ordinary user-provided text with `{{ }}`. Avoid `{!! !!}` unless the HTML is trusted and intentionally rendered.

## Remember

- Use a layout component for shared page structure; use smaller components for repeated interface elements.
- Slots let a component receive flexible content from its caller.

## Try it locally

Move the navigation and document shell out of two page templates into one layout component. Confirm that both pages render the same shell.

## Related lessons

[[02 - Your First Route and View]] · [[04 - Make a Pretty Layout Using TailwindCSS]]
