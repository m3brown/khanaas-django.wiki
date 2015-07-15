#### Before we get started, a few items to note

1. Vagrant maps the git repo directory as a shared directory on the Linux machine.  As a result, we can run commands on the Linux side, but edit the files with your favorite Mac/Windows tools.
1. We can login to the virtual machine to run commands by running `vagrant ssh`.
 - Throughout this tutorial, actions that should be executed on the virtual machine will have a `# vagrant ssh` comment above the command.

### Create the Django Project

1. If you don't already have a terminal window open from the previous step, open a terminal window and `cd` to the `khanaas-django` github repository you created in the previous step.

1. SSH into the vagrant box

    ```shell
    vagrant ssh
    ```

1. Django provides a convenience command to start a new project.  Let's use it to start a new Django project called `khanaas`

    ```shell
    # vagrant ssh
    django-admin startproject khanaas .
    ```
   - Notice the new file 'manage.py' and a directory called 'khanaas'

### Configure the Django Project

Since this project was created from scratch, we need to do some administrative tasks: Wire our project up to the PostgreSQL database, and create an admin user.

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

1. Place the following at the bottom of khanaas/settings.py to activate the local_settings.py file you just created:

    ```python
    from khanaas.local_settings import *
    ```

1. Initialize the standard Django database tables, such as the User table:

    ```shell
    # vagrant ssh
    ./manage.py migrate
    ```

1. Create a superuser account for yourself:

    ```shell
    # vagrant ssh
    # You will be prompted for a username, email, and password
    ./manage.py createsuperuser
    ```

1. Let's take a minute to check out the database via postgresql shell
   - Activate the shell

        ```shell
        # vagrant ssh
        ./manage.py dbshell
        ```
   - Show a list of the tables in the database: `\dt`
   - Show the list of users in the database: `select * from auth_user;`
   - Type 'Control-D' to exit the postgresql shell

### Run the Django webserver

Now that we've configured our Django project, let's start it up and see how it works.

1. Open up a **second** terminal window and run

    ```shell
    # vagrant ssh
    ./manage.py runserver 0.0.0.0:8000
    ```
   - Leave this running in the separate terminal for the remainder of the project.  Note that if a syntax error crashes this process, you can hit <up-arrow> then <enter> to restart it.
1. Test the app on your local computer by visiting [[http://localhost:8000]]
1. View the admin interface by visiting [[http://localhost:8000/admin]]
   - Notice you can view **and edit** records in the database
   - Try adding your first and last name to your user account: [[http://localhost:8000/admin/auth/user/1]]
     - Note: The save button is annoyingly in the bottom right corner of the page.

### Create a Hello World page

We can't really have a tutorial without creating a 'hello world' page...

1. Create a new django app called 'api':
    ```shell
    # vagrant ssh
    ./manage.py startapp api
    ```

1. Enable the api app by adjusting a couple files:
   - Add `'api'` to the INSTALLED_APPS array in `khanaas/settings.py`:
   - Forward requests to the api by adding the following to the urlpatterns array in `khanaas/urls.py`:

       ```python
       url(r'^', include('api.urls', namespace='api')),
       ```

1. Create a path to our hello world by creating `api/urls.py` with the following content:

    ```python
    from django.conf.urls import patterns, url

    urlpatterns = patterns('api.views',
                           url(r'^hello$', 'hello_world_view'),
                          )
    ```

1. Implement the `hello_world_view` page referenced above by adding the following to `api/views.py`:

    ```python
    from django.http import HttpResponse # Put this at the top of the file
    def hello_world_view(request):
       return HttpResponse("Hello, world!")
    ```

1. View the page at [[http://localhost:8000/hello]]


**Once you get the hello world page working, continue to [[Step 3: Implementing the KhanAAS page]]**