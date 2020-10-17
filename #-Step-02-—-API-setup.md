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

Serializers converts model instances to JSON so that the frontend can work with the received data easily. We will create a <code><b>todo/serializers.py</b></code> file:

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

