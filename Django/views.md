# Django Views

> — Views are Python functions that receive an HTTP request and return an HTTP response (like an HTML page). They live in `views.py` inside your app folder and are triggered by URL patterns.

---

## What is a View?

In Django, a **view** is a Python function that:

- Takes an **HTTP request** as input
- Processes it (fetches data, runs logic, etc.)
- Returns an **HTTP response** (usually an HTML page, but can be JSON, redirect, etc.)

A Django website is made up of many views, each handling a specific task — showing a homepage, listing members, processing a form, etc.

---

## Where Do Views Live?

Every app has its own `views.py` file. When you created the `members` app, Django generated a default `views.py`:

**`my_tennis_club/members/views.py`:**

```python
from django.shortcuts import render

# Create your views here.
```

This is just a placeholder. You replace it with your own view functions.

---

## Writing Your First View

Replace the default content with a simple view:

**`my_tennis_club/members/views.py`:**

```python
from django.shortcuts import render
from django.http import HttpResponse

def members(request):
    return HttpResponse("Hello world!")
```

**Breaking it down:**

- `from django.http import HttpResponse` — imports the class used to send back a simple text/HTML response
- `def members(request):` — defines a function called `members` that accepts a request object
- `return HttpResponse("Hello world!")` — sends the string "Hello world!" back to the browser

> **Note:** The name of the view function (`members`) does not have to match the app name. You can call it whatever makes sense for the context.

---

## How Does the View Get Called?

A view by itself does nothing — it needs a **URL** to trigger it. When a user visits a URL in their browser:

1. Django checks `urls.py` to find which view handles that URL
2. Django calls the matching view function
3. The view runs its logic and returns a response
4. The response goes back to the user's browser

This connection between URLs and views is set up in `urls.py` — covered in the next topic.

---

## Types of Responses

A view can return different types of responses:

- **HttpResponse** — plain text or HTML content
- **render()** — renders an HTML template with data
- **JsonResponse** — returns JSON data (for APIs)
- **redirect()** — sends the user to a different URL

The "Hello world!" example uses `HttpResponse` for simplicity, but in real projects you'll mostly use `render()` to return full HTML pages.

---

## Quick Reference

```python
# views.py — basic view structure
from django.http import HttpResponse

def my_view(request):
    return HttpResponse("Response content here")
```

```python
# views.py — view that renders a template
from django.shortcuts import render

def my_view(request):
    return render(request, 'my_template.html', {'key': 'value'})
```

---

## File Location

```
myproject/
├── manage.py
├── myproject/
│   └── settings.py
└── members/          <-- your app
    ├── views.py      <-- view functions go here
    ├── models.py
    └── ...
```

---

## Source

Based on [W3Schools Django Views](https://www.w3schools.com/django/django_views.php).
