A few items to note:
1. Vagrant maps the git repo directory as a shared directory on the Linux machine.  As a result, we can run commands on the Linux side, but edit the files on your local Mac/Windows side.
2. We can quickly execute commands on the virtual machine using the command `vagrant ssh -c 'command-to-run'`

Django provides a convenience command to start a new project.  Let's create a new Django project in the same directory as this git repo.

```shell
vagrant ssh -c 'django-admin startproject khanaas .'
```
   - Notice the new file 'manage.py' and a directory called 'khanaas'

### Configure the Django Project

As this project was created from scratch, we need to do some administrative tasks: Wire our project up to the PostgreSQL database, and create an admin user.

1. Create `khanaas/local_settings.py` and paste the following database settings: 

    ```python
    DATABASES = {
        'default': {
            'ENGINE': 'django.db.backends.postgresql_psycopg2',
            'NAME': 'khanaas',
            'USER': 'khan',
            'PASSWORD': '', # no password needed for dev
        }
    }
    ```

1. Place the following at the bottom of khanaas/settings.py

    ```python
    from khanaas.local_settings import *
    ```

1. Initialize the Django database tables

    ```shell
    vagrant ssh -c './manage.py migrate'
    ```

1. Create a superuser account for yourself

    ```shell
    # You will be prompted for a username, email, and password
    vagrant ssh -c './manage.py createsuperuser'
    ```

1. Check out the database via postgresql shell
   - Activate the shell with `vagrant ssh -c './manage.py dbshell'`
     - `manage.py dbshell` is effectively shorthand for `psql -U khan -d khanaas`
   - Show a list of the tables in the database: `\dt`
   - Show the list of users in the database: `select * from auth_user;`
   - Type 'Control-D' to exit the postgresql shell

### Demo runtestserver

Now that we've configured our Django project, let's start it up and see how it works.

1. Open up a new terminal window and run `vagrant ssh -c './manage.py runserver 0.0.0.0:8000'`
   - Leave this running in the background for the remainder of the project
1. You can test the app on your local computer by visiting [[http://localhost:8000]]
1. You can view the admin interface by visiting [[http://localhost:8000/admin]]
   - Notice you can view **and edit** records in the database
   - Try adding your first and last name to your user account: [[http://localhost:8000/admin/auth/user/1]]
     - Note: The save button is annoying in the bottom right corner of the page.

### Create an API App

Let's create a simple Hello World page just to get a real page working

1. Create a new django app called 'api': `vagrant ssh -c './manage.py startapp api'`
1. Enable the api app by adjusting a couple files:
   - Add `'api'` to the INSTALLED_APPS array in `khanaas/settings.py`:
   - Forward requests to the api by adding the following to the urlpatterns array in `khanaas/urls.py`:

       ```python
       url(r'^', include('api.urls', namespace='api')),
       ```

1. Create a 'hello world' view by adding the following to `api/views.py`:

    ```python
    from django.http import HttpResponse # Put this at the top of the file
    def hello_world_view(request):
       return HttpResponse("Hello, world, this is khan aas")
    ```

1. Create a url path to the new view by creating `api/urls.py` with the following content:

    ```python
    from django.conf.urls import patterns, url

    urlpatterns = patterns('api.views',
                           url(r'^hello$', 'hello_world_view'),
                          )
    ```

1. View the page at [[http://localhost:8000/hello]]


**Once you get your hello world page working, you're ready to continue to [[Step 3: Implementing the KhanAAS page]]**