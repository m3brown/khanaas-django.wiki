## The Django Database ORM

In the previous activity, we created a Kirk page that was hard coded into our view and template.  Wouldn't it make sense to have views and templates that worked for more than just 'Kirk'?  In this activity, we will store Kirk **and Spock** as records in a database table, removing the need to mention them in our code.

Django has a very easy to use [ORM](https://en.wikipedia.org/wiki/Object-relational_mapping) for interfacing with the database.  In this activity, we will use the [Django ORM](https://docs.djangoproject.com/en/1.8/topics/db/) to manage our pages and background images.

### Create the database table definition

1. Add the following to `api/models.py`:

    ```python
    class Character(models.Model):
        name = models.CharField(max_length=50, unique=True)
        img_url = models.CharField(max_length=100)

        # This tells Django Admin (and other things) how to display each object
        # (e.g. 'Kirk' rather than 'Character object')
        def __unicode__(self):
            return self.name
    ```

1. Generate a definition for the changes required to create the new database model, called a '[migration](https://docs.djangoproject.com/en/1.8/topics/migrations/)':

    ```shell
    #vagrant ssh
    ./manage.py makemigrations api
    ```
    - Notice a new folder was created: `khanaas/migrations`, which contains the generated file `0001_intial.py`

1. Apply the migration on the database:

    ```shell
    #vagrant ssh
    ./manage.py migrate
    ```

    - If you login to the database, you will see there is an api_character table:
        - Login to the database shell: 

        ```
        #vagrant ssh 
        ./manage.py dbshell
        ```

        - In the psql prompt, run `\dt` to list the tables, notice the `api_character` table is listed

1. Even though the table was created in the database, the Character table is NOT listed in [[http://localhost:8000/admin]]
    - Add the following code to 'api/admin.py' to activate our Character model in the Django admin console:

    ```python
    from api.models import Character
    admin.site.register(Character)
    ```

    - Reload the admin page, and note that 'Characters' is now available for viewing and editing
      - Create a 'kirk' character, and set the 'img_url' to 'http://khanaas.com/images/kirk.jpg'

### Implement a generic replacement for kirk_view()

Now that you have kirk's information available in your database, let's rewrite our code to utilize that data source.

1. Add a generic implementation of kirk_view() to 'api/views.py':

    ```python
    # Place these imports at the top of the file
    from django.shortcuts import get_object_or_404
    from api.models import Character

    # This should look similar to kirk_view(), but it also takes the parameter 'input_character'
    def get_character_view(request, input_character, input_phrase):
        # Get the character from the database by 'name' ('__iexact' means case insensitive)
        # If a match is not found, return a 404 page
        character_obj = get_object_or_404(Character, name__iexact=input_character)

        last_char = input_phrase[-1]
        context = {
            # Tweak the input phrase by repeating the last character
            'phrase' : input_phrase + (last_char * 5),
            'img_url': character_obj.img_url
        }

        return render(request, 'api/khanaas_template.html', context)
    ```

1. In 'api/urls.py', comment out the URL path for `kirk_view` and replace with the following for our new `character_view`:

    ```python
    # The new URL has two regex variables to catch: 'input_character' and 'input_phrase'
    url(r'^(?P<input_character>[\w]+)/(?P<input_phrase>[\w]+)$', 'get_character_view'),
    ```

1. The kirk URL should work the same as it did before, test it out: [[http://localhost:8000/kirk/yourphrasehere]]
    - Once you get kirk working, using the Django admin console to add a page for Spock ([[http://localhost:8000/spock/yourphrasehere]])
      - Image URL for Spock: http://khanaas.com/images/spock.jpg

**Continue to the next activity, where you'll create a page for submitting new character images: [[Step 5: Intro to Django Forms]]**