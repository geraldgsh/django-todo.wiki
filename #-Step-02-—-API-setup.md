## Setting up the APIs

Install the <code><b>djangorestframework</b></code> and <code><b>django-cors-headers</b></code> using Pipenv:

```
$ pipenv install djangorestframework django-cors-headers
```

Add <code><b>rest_framework</b></code> and <code><b>corsheaders</b></code> to the list of installed applications, so open the <code><b>backend/settings.py</b></code> file and update the <code><b>INSTALLED_APPS</b></code> and <code><b>MIDDLEWARE</b></code> sections accordingly: