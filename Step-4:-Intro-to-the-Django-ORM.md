### Intro to the Django Database ORM
Django has a very easy to use ORM for interfacing with the database.  In this activity, we will use the Django ORM to manage our pages and background images.

- Create a database table for managing name and image URL for a page:
  - Add the following to `api/models.py`:

      ```python
      class Character(models.Model):
      name = models.CharField(max_length=50)
      hits = models.IntegerField(default=0, editable=False) # TODO we should add this in a later exercise
      img_url = models.CharField(max_length=100)

      def __unicode__(self):
          return self.name
      ```

  - Create a definition for the database changes, called a '[migration](https://docs.djangoproject.com/en/1.8/topics/migrations/)':

      ```shell
      vagrant ssh -c './manage.py makemigrations api'
      ```

  - Apply the migration on the database:

      ```shell
      vagrant ssh -c './manage.py migrate'
      ```

      - If you login to the database, you will see there is an api_character table:
          - Login to the dbshell: `vagrant ssh -c './manage.py dbshell'`
          - In the psql prompt, run `\dt` to list the tables, notice `api_character` is listed

  - Even though the table was created in the database, the Character table is NOT listed in http://localhost:8000/admin
    - Add the following code to 'api/admin.py' to activate our Character model in the Django admin console:

      ```python
      admin.site.register(Character)
      ```

    - Reload the admin page, and note that 'Character' is now available for viewing and editing
      - Create a 'kirk' character, and set the 'img_url' to 'http://khanaas.com/images/kirk.jpg'

- Add a generic implementation of kirk_view() to 'api/views.py':

    ```python
    def get_character_view(request, input_character, input_phrase):
    # Get the character by 'name', if it exists (case insensitive)
    # If a match is not found, return a 404 page
    character_obj = get_object_or_404(Character, name__iexact=input_character)

    last_char = input_phrase[-1]
    context = {
        # Tweak the input phrase by repeating the last character
        'phrase' : input_phrase + (last_char * 5),
        'img_url': character_obj.img_url
    }
    return render(request, 'khanaas.html', context)
    ```

- Lastly, adjust the URL path in 'api/urls.py' to point to `get_character_view()` instead of `kirk_view()`:

    ```python
    url(r'^(?P<input_character>[\w]+)/(?P<input_phrase>[\w]+)$', 'get_character_view'),
    ```

- The kirk URL should work the same as it did before, test it out: http://localhost:8000/kirk/yourphrasehere
- Once you get kirk working, using the Django admin console to add a page for Spock (http://localhost:8000/spock/yourphrasehere)
  - Image URL for Spock: http://khanaas.com/images/spock.jpg