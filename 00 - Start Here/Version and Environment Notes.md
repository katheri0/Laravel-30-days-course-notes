# Version and Environment Notes

## Course version

This vault follows **30 Days to Learn Laravel**, the archived **Laravel 11** course by Jeffrey Way. The course page lists 30 episodes and says the series was last updated May 9, 2024.

Laravel evolves. A command, starter kit, directory, or configuration shown in a Laravel 11 lesson may differ in a newer release. When following the lesson, prefer the course’s code and Laravel 11 documentation. When working in a newer app, verify the equivalent API in that app’s installed version.

## Ubuntu and DDEV

The instructor may use a different local development environment. You do not need to reproduce that environment exactly.

For an Ubuntu/DDEV workflow:

- Run PHP and Artisan commands in the environment where your project’s PHP dependencies are installed. With DDEV, this commonly means `ddev exec php artisan ...` or the equivalent DDEV command for your project.
- Run Composer commands in the same project/container context used for PHP.
- Run npm commands where the project’s Node toolchain is configured. Depending on your DDEV setup, this may be the host or container.
- Keep `.env` local and do not commit secrets.
- Check `php artisan --version`, `php -v`, `composer --version`, `node --version`, and `npm --version` before diagnosing tooling problems.

Example DDEV commands (only if the project is configured for DDEV):

```bash
ddev start
ddev exec php artisan --version
ddev exec php artisan route:list
ddev exec php artisan migrate
```

## Version differences to watch

- Laravel 11 changed aspects of the default application skeleton and middleware configuration. Do not blindly copy older instructions that refer to an `app/Http/Kernel.php` file if it is not present in your Laravel 11 app.
- Starter kits and Breeze installation options can change across releases.
- Tailwind CSS major versions may use different setup and configuration conventions.
- Artisan generator commands are version-sensitive; check `php artisan list` in your application.
- Queue and database setup commands may differ depending on the installed version and existing migrations.

## Practical rule

When a command from the video fails, do not assume you made a mistake. First check the Laravel version, package version, project skeleton, and whether the relevant service is running.
