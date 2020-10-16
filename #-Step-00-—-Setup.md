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

This is currently configured to use SQLite as a database. Change this so that our PostgreSQL database is used instead.

Change the engine so that it uses the postgresql_psycopg2 backend instead of the sqlite3 backend.

```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql_psycopg2',
        'NAME': 'backend',
        'USER': 'postgres',
        'PASSWORD': 'postgres',
        'HOST': 'localhost',
        'PORT': '5432',
    }
}
```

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