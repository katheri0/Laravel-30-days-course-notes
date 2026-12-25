---
title: "Day 18 - Editing, Updating, and Deleting a Resource"
course: "30 Days to Learn Laravel"
course_version: "Laravel 11"
episode: 18
section: "Forms"
status: "not-started"
source: "https://laracasts.com/series/30-days-to-learn-laravel-11/episodes/18"
---

# Day 18 — Editing, Updating, and Deleting a Resource

> [!info] Course source
> Jeffrey Way · 30 Days to Learn Laravel · Episode 18  
> [Watch this lesson on Laracasts](https://laracasts.com/series/30-days-to-learn-laravel-11/episodes/18)

## Learning goal

Use the correct HTTP methods and route patterns to modify and remove existing records.

## What the lesson covers

Extends CRUD by building the edit, update, and delete flows for a resource.

## Important concepts

- CRUD means Create, Read, Update, and Delete.
- A typical resource uses GET for the edit form, PATCH or PUT for updating, and DELETE for deletion.
- HTML forms only support GET and POST natively; Laravel uses method spoofing via `@method()` for PUT, PATCH, and DELETE.
- Route model binding can resolve a record from a URL parameter.
- A successful update or deletion usually redirects to an appropriate page with a flash message.

## Laravel example

> [!example] Illustrative code
> The code below is a study example showing the relevant Laravel 11 concept. It is not a verbatim transcript or a claim that Jeffrey typed this exact code.

```php
  
// edit page for jobs
Route::get('/jobs/{id}/edit', function($id) {
  
$job = Job::find($id);
return view('jobs.edit', ['job'=> $job]);
});
  
// Update page for jobs
Route::patch('/jobs/{id}', function($id) {
// validate
request()->validate([
'title' =>['required','min:3'],
'salary' =>['required'],
'comapny' =>['required']
]);
// autharize (on hold for now)
  
// update
$job = Job::findOrFail($id);
  
$job->update([
'title' => request('title'),
'salary' => request('salary'),
'company' => request('company'),
]);
  
// redirect
return redirect('/jobs');
  
});
  
// Delete page for jobs
Route::delete('/jobs/{id}', function($id) {
// autharize (on hold for now)
// delete
Job::findOrFail($id)->delete();
// redirect
return redirect('/jobs');
  
});
```

```blade
<form method="POST" action="jobs/{{$job->id}}">
    @csrf
    @method('PATCH')
    <input name="title" value="{{ old('title', $job->title) }}">
    <button type="submit">Save changes</button>
</form>

<form method="POST" action="jobs/">
    @csrf
    @method('DELETE')
    <button type="submit">Delete</button>
</form>
```

## Common mistakes and important details

- Do not use a normal anchor link for a destructive action; anchors issue GET requests.
- Do not forget both `@csrf` and `@method()` in spoofed-method forms.
- Validate update input just as carefully as create input.
- Do not assume that route model binding authorizes the user to edit the bound record.

## Remember

- Use separate routes/actions for displaying an edit form and processing the update.
- HTTP method spoofing allows Laravel to handle resourceful methods through standard HTML forms.

## Try it locally

Implement edit, update, and delete for `Course`. Confirm the delete action is submitted as DELETE and not GET.

## Related lessons

[[17 - Always Validate. Never Trust the User.]] · [[19 - Routes Reloaded - 6 Essential Tips]]
