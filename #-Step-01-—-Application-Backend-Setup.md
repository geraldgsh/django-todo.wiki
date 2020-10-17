## Registering the Todo application

Register the todo application as an installed app so that Django can recognize it. Open the backend/settings.py file and update the INSTALLED_APPS section as so:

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
    'todo' # add this
  ]
```
<br>
<br>

## Defining the Todo model

