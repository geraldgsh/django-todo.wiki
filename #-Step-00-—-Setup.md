## Setting up

Create the project’s directory

```
$ mkdir django-react-todo
``` 

Navigate into the directory:

```
$ cd django-react-todo
```

Install Django using Pipenv then create a virtual environment to store Django project’s Python requirements by typing:

```
$ pipenv install django
$ virtualenv myprojectenv
```

This will install a local copy of Python and pip into a directory called backendenv within project directory.

Before we install applications within the virtual environment, activate it by typing:

```
source backendenv/bin/activate
```

Once virtual environment is active, install Django with <code><b>pip</b></code>. We will also install the <code><b>psycopg2</b></code> package that will allow us to use the database we configured:

```
pip install django psycopg2
```

Start a Django project within backend directory. This will create a child directory of the same name to hold the code itself, and will create a management script within the current directory. Add the dot at the end of the command so that this is set up correctly:

```
django-admin.py startproject backend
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

## Migrate the Database and Test

Set up the initial database structure:

```
cd ~/backend
python manage.py makemigrations
python manage.py migrate
```

After creating the database structure, create an administrative account by typing:

```
python manage.py createsuperuser
```

You will be asked to select a username, provide an email address, and choose and confirm a password for the account.

Once an admin account is set up, test that the database by starting up the Django development server:

```
python manage.py runserver
```

On the web browser, visit your server’s domain name or IP address followed by :8000 to reach default Django root page:

```
http://server_domain_or_IP:8000
```