# Introduction

Heroku is a cloud platform as a service(PaaS) that facilitates the deployment of web applications that supports several programming languages, including Python.

So let's look at how we can deploy a Django application to Heroku easily in no time.

## Getting Started

Heroku refer a <code>Pipfile</code> over <code>requirements.txt</code>, but thankfully you can easily generate one with <code>pipenv</code>.

Try this:

<code><b>$ pip3 install --user pipenv</b></code> to install pipenv

<code><b>$ pipenv install gunicorn</b></code> to add gunicorn to the pipfile

<code><b>$ pipenv shell</b></code> to activate

Log in to heroku account using the following command:

```
$ heroku login
```

## Managing the Application

Now CD into your project folder. Add a few files to be able to deploy the app in heroku. The first file you need is a requirements.txt file. If there is a virtual environment setup and active type the following command on terminal to create your requirements file.

```
$ pipenv shell
$ pip freeze > requirements.txt
```

Or you can manually list all dependencies on the requirements.txt file.

The next thing Heroku web applications require is a Procfile. Inside project root folder, create a new file called Procfile and add the following content:

```
web: gunicorn backend.wsgi
```

Change my-application with the name of your Django project.

Install something called Gunicorn. Use the following command to install Gunicorn:

```
$ pip install gunicorn
```

Add gunicorn to your requirements.txt file as well.

In addition you can also add a runtime.txt file to your app’s root directory that declares the exact version number to use. For example, you can create a new file runtime.txt and add the following content:

```
python-3.8.5
```

## settings.py changes

Now you need to make some changes to your settings.py file. The first thing to do is install django-heroku. It is a package that automatically configures your Django application to work on Heroku.

```
$ pip install django-heroku
```

Now, add the following statement to the top of settings.py file:

```
import django_heroku
```

Then add the following to the bottom of settings.py:

```
# Activate Django-Heroku.
django_heroku.settings(locals())
```

## Creating heroku app

Now create a new heroku app. Type the following command on your terminal:

```
$ heroku create djangotodo-app
```

It should be unique and not taken by anyone. Heroku will inform if the name already exists.

This command will create the heroku app with the name you provided. Now visit heroku dashboard on browser to see the app. Also see the default page of the application by using the link in the terminal. The link looks something like this:

```
https://djangotodo-app.herokuapp.com
```

## Deploying the Django project

We will use git to deploy our project to heroku. CD to your project root folder and initialize the git using following command:

```
$ git init
```
You can add .gitignore file to your project. You can visit .gitignore.io to create .gitignore file for your project
Now add and commit the files to git:

```
$ git add --all
$ git commit -m 'initial commit'
```

Before you can push your project, you need to set your remote to heroku.

```
$ heroku git:remote -a djangotodo-app
```

Now, you can push your project to heroku:

```
$ git push heroku master
```

Then, migrate the database:
```
$ heroku run python3 manage.py migrate
```
<br>

## Settings.py: Modify settings.py as per the instructions below:

1.Set debug as False.

```
DEBUG = False
```

2. Modify allowed hosts.

ALLOWED_HOSTS = ['*']

3. To disable Django’s static file handling and allow WhiteNoise to take over add ‘nostatic’ to the top of your ‘INSTALLED_APPS’ list.

```
INSTALLED_APPS = [
    'whitenoise.runserver_nostatic',
    'django.contrib.staticfiles',
    # ...
]
```

4. Add WhiteNoise to the MIDDLEWARE list. The WhiteNoise middleware should be placed directly after the Django SecurityMiddleware (if you are using it) and before all other middleware:

```
MIDDLEWARE = [
 'django.middleware.security.SecurityMiddleware',
 'whitenoise.middleware.WhiteNoiseMiddleware',
 # ...
]
```

5.  Update your database settings.

```
import dj_database_url

DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql_psycopg2',
        'NAME': '<database_name>',
        'USER': '<user_name>',
        'PASSWORD': '<password>',
        'HOST': 'localhost',
        'PORT': '',
    }
}

db_from_env = dj_database_url.config(conn_max_age=500)
DATABASES['default'].update(db_from_env)
```

6.  To serve files directly from their original locations (usually in STATICFILES_DIRS or app static subdirectories) without needing to be collected into STATIC_ROOT by the collectstatic command; set WHITENOISE_USE_FINDERS to True.

```
WHITENOISE_USE_FINDERS = True
```

7. WhiteNoise comes with a storage backend that automatically takes care of compressing your files and creating unique names for each version so they can safely be cached forever. To use it, just add this to your settings.py:

```
STATICFILES_STORAGE = 'whitenoise.storage.CompressedManifestStaticFilesStorage'
```
<br>

### Final modified Contents of settings.py:

```
import django_heroku
import dj_database_url

...

DEBUG = False

ALLOWED_HOSTS = ['127.0.0.1', '.herokuapp.com']

INSTALLED_APPS = [
    'whitenoise.runserver_nostatic',
    
    #...
    
]

MIDDLEWARE = [
    'django.middleware.security.SecurityMiddleware',
    'whitenoise.middleware.WhiteNoiseMiddleware',
    
    #...
]
...

DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql_psycopg2',
        'NAME': '<database_name>',
        'USER': '<username>',
        'PASSWORD': '<password>',
        'HOST': 'localhost',
        'PORT': '',
    }
}

WHITENOISE_USE_FINDERS = True
...

db_from_env = dj_database_url.config(conn_max_age=500)
DATABASES['default'].update(db_from_env)

STATICFILES_STORAGE = 'whitenoise.storage.CompressedManifestStaticFilesStorage'
```