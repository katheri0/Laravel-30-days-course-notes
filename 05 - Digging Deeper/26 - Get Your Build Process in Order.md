---
title: "Day 26 - Get Your Build Process in Order"
course: "30 Days to Learn Laravel"
course_version: "Laravel 11"
episode: 26
section: "Digging Deeper"
status: "not-started"
source: "https://laracasts.com/series/30-days-to-learn-laravel-11/episodes/26"
---

# Day 26 — Get Your Build Process in Order

> [!info] Course source
> Jeffrey Way · 30 Days to Learn Laravel · Episode 26  
> [Watch this lesson on Laracasts](https://laracasts.com/series/30-days-to-learn-laravel-11/episodes/26)

## Learning goal

Understand how source assets become browser-ready assets in development and production.

## What the lesson covers

Reviews Vite and the frontend build pipeline for compiling CSS and JavaScript in a Laravel application.

## Important concepts

- Vite provides a modern frontend development server and production build pipeline.
- Source CSS and JavaScript commonly live in `resources`; compiled assets are written to the build output used by the application.
- `@vite()` connects Blade templates to the Vite dev server or production manifest.
- `npm run dev` starts the development server with fast feedback; `npm run build` creates optimized production assets.
- The PHP and JavaScript dependency systems are separate and both may need installation in a new checkout.

## Laravel example

> [!example] Illustrative code
> The code below is a study example showing the relevant Laravel 11 concept. It is not a verbatim transcript or a claim that Jeffrey typed this exact code.

```bash
npm install
npm run dev
```

For a production build:

```bash
npm run build
```

In the Blade layout:

```blade
@vite(['resources/css/app.css', 'resources/js/app.js'])
```

## Common mistakes and important details

- If the manifest is missing, run the configured production build or start the Vite dev server as appropriate.
- Do not edit compiled files in `public/build` as if they were source files; update the source assets and rebuild.
- Do not run npm commands in a different project directory from the `package.json` you intend to build.
- Make sure deployed production assets and the Vite manifest are included in the deployment process.

## Remember

- Vite handles frontend assets; Composer handles PHP packages.
- Use `dev` while developing and `build` to generate production assets.

## Try it locally

Inspect `package.json`, identify the CSS and JavaScript entry points, run a production build, and locate the generated manifest.

## Related lessons

[[25 - Queues Are Easier Than You Think]] · [[27 - From Design to Blade]]
