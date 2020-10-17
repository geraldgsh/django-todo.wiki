## Setting up the APIs

Install the <code><b>djangorestframework</b></code> and <code><b>django-cors-headers</b></code> using Pipenv:

```
$ pipenv install djangorestframework django-cors-headers
```

Add <code><b>rest_framework</b></code> and <code><b>corsheaders</b></code> to the list of installed applications, so open the <code><b>backend/settings.py</b></code> file and update the <code><b>INSTALLED_APPS</b></code> and <code><b>MIDDLEWARE</b></code> sections accordingly:

```python
# backend/settings.py

# Application definition
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'corsheaders',            # add this
    'rest_framework',         # add this
    'todo',
  ]

MIDDLEWARE = [
    'corsheaders.middleware.CorsMiddleware',    # add this
    'django.middleware.security.SecurityMiddleware',
    'django.contrib.sessions.middleware.SessionMiddleware',
    'django.middleware.common.CommonMiddleware',
    'django.middleware.csrf.CsrfViewMiddleware',
    'django.contrib.auth.middleware.AuthenticationMiddleware',
    'django.contrib.messages.middleware.MessageMiddleware',
    'django.middleware.clickjacking.XFrameOptionsMiddleware',
]
```

Add this code snippet to the bottom of the <code><b>backend/settings.py</b></code> file:

```python
# we whitelist localhost:3000 because that's where frontend will be served
CORS_ORIGIN_WHITELIST = (
     'localhost:3000/'
 )
```
<br>
Django-cors-headers is a python library that will help in preventing the errors that we would normally get due to CORS. rules. In the <code><b>CORS_ORIGIN_WHITELIST</b></code> snippet, we whitelisted <code><b>localhost:3000</b></code> because we want the frontend (which will be served on that port) of the application to interact with the API.
<br>
<br>

## Creating serializers for the Todo model

Serializers converts model instances to JSON so that the frontend can work with the received data easily. Create a <code><b>todo/serializers.py</b></code> file:

```
$ touch todo/serializers.py
```

Open the serializers.py file and update it with the following code:

```python
# todo/serializers.py

from rest_framework import serializers
from .models import Todo

class TodoSerializer(serializers.ModelSerializer):
  class Meta:
    model = Todo
    fields = ('id', 'title', 'description', 'completed')
```

In the code snippet above, we specified the model to work with and the fields we want to be converted to JSON.
<br>
<br>

## Creating the View

Create a <code><b>TodoView</b></code> class in the <code><b>todo/views.py</b></code> file, so update it with the following code:

```python
# todo/views.py

from django.shortcuts import render
from rest_framework import viewsets          # add this
from .serializers import TodoSerializer      # add this
from .models import Todo                     # add this

class TodoView(viewsets.ModelViewSet):       # add this
  serializer_class = TodoSerializer          # add this
  queryset = Todo.objects.all()              # add this
```

The <code><b>viewsets</b></code> base class provides the implementation for CRUD operations by default, what we had to do was specify the serializer class and the query set.

Navigate to <code><b>backend/urls.py</b></code> file and completely replace it with the code below. This code specifies the URL path for the API:

```python
# backend/urls.py

from django.contrib import admin
from django.urls import path, include                 # add this
from rest_framework import routers                    # add this
from todo import views                            # add this

router = routers.DefaultRouter()                      # add this
router.register(r'todos', views.TodoView, 'todo')     # add this

urlpatterns = [
    path('admin/', admin.site.urls),         path('api/', include(router.urls))                # add this
]
```

This is the final step that completes the building of the API, CRUD operations can now perform  on the Todo model. The router class allows the following queries:

* <code><b>/todos/</b></code> - This returns a list of all the Todo items (Create and Read operations can be done here).
* <code><b>/todos/id</b></code> - this returns a single Todo item using the id primary key (Update and Delete operations can be done here).

Restart the server and visit this address — http://localhost:8000/api/todos:

```
$ python manage.py runserver
```

Users can also perform DELETE and UPDATE operations on specific Todo items using their id primary keys. To do this, users will visit an address with this structure <code><b>/api/todos/id</b></code>. Let’s try with this address — http://localhost:8000/api/todos/1: