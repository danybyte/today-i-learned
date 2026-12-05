
# Django Users & Admin Panel

## 1. Django Admin Panel

Django has a built-in administration panel called **Django Admin**, which allows us to manage database information without having to build a separate user interface.

To access it, the following route must be defined in the main `urls.py` file:

```
from django.contrib import admin
from django.urls import path

urlpatterns = [
    path("admin/", admin.site.urls),
]
```

### Creating a Superuser

To access the Admin Panel, we first need to create a Superuser:

```
python manage.py createsuperuser
```

Then, we can log in using the created Username and Password at the following URL:

```
http://127.0.0.1:8000/admin/
```

## 2. User Model

Django provides a default User Model for managing users.

To use it:

```
from django.contrib.auth.models import User
```

Creating a new user:

```
user = User.objects.create_user(
    username="username",
    email="user@example.com",
    password="abc12345678"
)
```

We can also use the ORM to retrieve user information:

```
users = User.objects.all()
```

## 3. User Types

There are three important user access types in Django:

|Type|Description|
|---|---|
|Regular User|A normal user|
|Staff User|Allowed to access the Admin Panel, with limited access based on Permissions|
|Superuser|Has all Permissions|

Two important attributes in the User Model:

- `is_staff`: Allows access to the Admin Panel.
    
- `is_superuser`: Provides full access to Permissions.
    

## 4. Registering Models in Admin

To display our Models in the Admin Panel, we need to register them in the `admin.py` file.

```
from django.contrib import admin
from .models import Article

admin.site.register(Article)
```

To customize how information is displayed:

```
@admin.register(Article)
class ArticleAdmin(admin.ModelAdmin):
    list_display = ("title", "created_at")
    search_fields = ("title",)
    list_filter = ("created_at",)
```

- `list_display`: Fields to display.
    
- `search_fields`: Fields that can be searched.
    
- `list_filter`: Fields that can be filtered.
    

## 5. Permissions & Groups

Django provides two important features for managing user access:

**Permissions:** Define which operations a user is allowed to perform.

Four default Permissions are available for each Model:

- `add`: Adding information.
    
- `change`: Editing information.
    
- `delete`: Deleting information.
    
- `view`: Viewing information.
    

**Groups:** Allow us to group users together and assign shared Permissions to them.

For example, we can create an Editor group and give its members permission to edit Articles.

## Summary

- `createsuperuser`: Creates an administrative user.
    
- `User.objects.create_user()`: Creates a new user.
    
- `admin.site.register()`: Registers a Model in the Admin Panel.
    
- `authenticate()`: Checks login credentials.
    
- `login()`: Logs a user in.
    
- `logout()`: Logs a user out.
    
- `Permissions`: Manages user access.
    
- `Groups`: Groups users together.