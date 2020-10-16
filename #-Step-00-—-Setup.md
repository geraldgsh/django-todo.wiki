## Setting up

Create the project’s directory

```
$ mkdir django-react-todo
``` 

Navigate into the directory:

```
$ cd django-react-todo
```

Install Django using Pipenv then create a new project called backend:

```
$ pipenv install django
$ django-admin startproject backend
```

## Configure the Django Database Settings

Open the main Django project settings file located within the child project directory:

```
nano ~/backend/backend/settings.py
````

Towards the bottom of the file, you will see a DATABASES section that looks like this:

```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.sqlite3',
        'NAME': os.path.join(BASE_DIR, 'db.sqlite3'),
    }
}
```