---
title: "Day 04 - Make a Pretty Layout Using TailwindCSS"
course: "30 Days to Learn Laravel"
course_version: "Laravel 11"
episode: 4
section: "Baby Steps"
status: "not-started"
source: "https://laracasts.com/series/30-days-to-learn-laravel-11/episodes/4"
---

# Day 04 — Make a Pretty Layout Using TailwindCSS

> [!info] Course source
> Jeffrey Way · 30 Days to Learn Laravel · Episode 04  
> [Watch this lesson on Laracasts](https://laracasts.com/series/30-days-to-learn-laravel-11/episodes/4)

## Learning goal

Understand how utility-first styling can shape a Blade interface without creating a large custom stylesheet.

## What the lesson covers

Uses Tailwind utility classes to improve the appearance of the simple multi-page Laravel layout.

## Important concepts

- Tailwind CSS provides low-level utility classes such as spacing, color, typography, layout, and responsive variants.
- Classes are composed directly in markup, making the visual intent close to the element being styled.
- Responsive prefixes such as `sm:`, `md:`, and `lg:` apply utilities at configured breakpoints and above.
- Laravel’s Vite integration builds frontend assets; the Blade `@vite` directive includes the generated assets.
- Reusable Blade components help prevent long class strings from being duplicated across the application.

## Laravel example

> [!example] Illustrative code
> The code below is a study example showing the relevant Laravel 11 concept. It is not a verbatim transcript or a claim that Jeffrey typed this exact code.

```blade
<div class="mx-auto max-w-5xl px-6 py-12">
    <h1 class="text-3xl font-bold tracking-tight text-gray-900">
        Find your next opportunity
    </h1>

    <p class="mt-4 max-w-2xl text-gray-600">
        Browse roles from teams that are building useful things.
    </p>

    <a href="/jobs" class="mt-6 inline-flex rounded-lg bg-blue-600 px-4 py-2 font-semibold text-white hover:bg-blue-700">
        Browse jobs
    </a>
</div>
```

In a Vite-enabled Blade layout, include the entry points configured by the project:

```blade
@vite(['resources/css/app.css', 'resources/js/app.js'])
```

## Common mistakes and important details

- Tailwind classes must be discoverable by the build scanner. Constructing class names dynamically from arbitrary fragments can cause classes to be omitted from production CSS.
- Do not assume every Tailwind version uses the same configuration file or setup. Follow the project’s installed version.
- Do not use styling as a substitute for semantic HTML. Choose elements based on meaning and interaction.
- A development server (`npm run dev`) and a production build (`npm run build`) serve different purposes.

## Remember

- Tailwind styles are built from utility classes; Vite manages the frontend asset build in this course project.
- Keep semantic markup and visual styling as separate concerns.

## Try it locally

Style a navigation bar and a job card using spacing, typography, color, hover, and responsive utility classes.

## Related lessons

[[03 - Create a Layout File Using Laravel Components]] · [[05 - Style the Currently Active Navigation Link]]
