## Linter Setup

Install pylint:

```
$ sudo pip3 install pylint 
```

On Visual Studio Code, to enable linters other than the default PyLint, open the Command Palette (Ctrl+Shift+P) and select the Python: Select Linter command. This command adds "python.linting.<linter>Enabled": true to your settings, where <linter> is the name of the chosen linter. See Specific linters for details.

Enabling a linter prompts you to install the required packages in your selected environment for the chosen linter.

Run linting#
To perform linting:

* Linting runs automatically when you save a file.
* Open the Command Palette (Ctrl+Shift+P), then enter and select Python: Run Linting.
<br>
<br>

## (OPTION#1) DB setup with docker

Open terminal and type the following command

```
docker run -d --name backend -e POSTGRES_USER=postgres -e POSTGRES_PASSWORD=postgres -d -p 5432:5432 postgres
```

### Additional useful docker commands
#### List containers with commands below;
```sh
$ docker container ls -a

# Start certain container
$ docker start <container ID>

# Stop specific container
$ docker stop <container>

# Remote inactive containers
$ docker container prune -a

# Remove containers
$ docker rm <container ID>

# Remove images
$ docker rmi <image ID>

# Delete volumes
$ docker volume rm <volume ID>
```
<br>
<br>

## (OPTION#2) DB setup with Linux

Open terminal and type the following command

```
sudo -u postgres createuser -s railsdevuser
sudo -u postgres psql
postgres=# \password railsdevuser
Enter new password:
Enter it again:
\q
```
<br>
<br>

## Backend Setup

Create the project’s directory

```
$ mkdir django-todo
``` 

Navigate into the directory:

```
$ cd django-todo
```

Install Pipenv using pip and activate a new virtual environment:

```
$ pip3 install pipenv
$ pipenv shell
```

Install Django using Pipenv then create a new project called backend:

```
$ pip3 install dj-database-url gunicorn whitenoise django-heroku psycopg2 djangorestframework django-cors-headers dj_database_url
$ django-admin startproject backend
```

Once virtual environment is active, install Django with <code><b>pip</b></code>. We will also install the <code><b>psycopg2</b></code> package that will allow us to use the database we configured:

```
$ cd backend
$ pip install psycopg2
```

<br>
<br>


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

This is currently configured to use SQLite as a database. Change this so that our PostgreSQL database is used instead.

Change the engine so that it uses the postgresql_psycopg2 backend instead of the sqlite3 backend.

```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': 'postgres',
        'USER': 'postgres',
        'PASSWORD': 'postgres',
        'HOST': '127.0.0.1',
        'PORT': '5432',
    }
}
```

Move files to root as below;

```
/django-todo
├── Pipfile
├── Pipfile.lock
├── Procfile
├── backend
│   ├── __init__.py
│   ├── asgi.py
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
├── manage.py
├── requirements.txt
├── runtime.txt
└── todo
    ├── __init__.py
    ├── admin.py
    ├── apps.py
    ├── migrations
    │   ├── 0001_initial.py
    │   └── __init__.py
    ├── models.py
    ├── serializers.py
    ├── tests.py
    └── views.py
```


Nvigate into the newly created backend folder and start a new application called todo:

```
$ python manage.py startapp todo
$ python manage.py migrate
$ python manage.py runserver
```

You should see an instance of a Django application running on this address — http://localhost:8000

<br>
<br>




## Test Database

After creating the database structure, create an administrative account by typing:

```
$ python manage.py createsuperuser
```

You will be asked to select a username, provide an email address, and choose and confirm a password for the account.

Once an admin account is set up, test that the database by starting up the Django development server:

```
$ python manage.py runserver
```

On the web browser, visit your server’s domain name or IP address followed by :8000 to reach default Django root page:

```
http://server_domain_or_IP:8000
```