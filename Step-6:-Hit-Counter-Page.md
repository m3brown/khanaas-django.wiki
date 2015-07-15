Our last activity is to track how many times the different Character pages have been visited.  This is typically something you'd rely on something like Google Analytics for, so this is really just an excuse to showcase a few concepts:

- This gives us an opportunity for slightly more sophisticated handling of database records
- We want the metrics to be available only for administrators

### Create a hit counter for each character

1. Add `hit_count` to the database model by adding this line below the img_url declaration in `api/models.py`:

    ```python
    hit_count = models.IntegerField(default=0)
    ```

1. Activate the new DB changes on our database

    ```shell
    #vagrant ssh
    ./manage.py makemigrations api
    ./manage.py migrate
    ```
    - Take a look at the new migration file `api/migrations/0002_character_hit_count.py`, which defines the database changes required to update from the previous table layout.

1. Add the hit counter to our template `api/templates/api/khanaas_template.html`

    - Add the following to the `content` block:
    
        ```HTML+Django
        <div id='metrics'>
            You are visitor number {{ hit_count }}
        </div>
        ```

    - Add these styles to the `style` block:

        ```css
        div#metrics { font-family:"Helvetica Neue",Helvetica,Arial,sans-serif; padding: 1em; position: absolute; bottom: 0; color: white}
        ```

1. We need to update `get_character_view` in `api/views.py` to utilize our new hit_count field.

  - First, let's make sure the hit count increments when a page is visited.  We can do that by adding the following lines to `get_character_view`:

    ```python
    # increment the hit counter
    character_obj.hit_count += 1
    character_obj.save()
    ```

1. We also want the number to be passed to the HTML template.  To do so add hit count to the `context` variable in `get_character_view`:

    ```python
    'hit_count': character_obj.hit_count,
    ```

1. Try visiting the kirk page, or another character you created, and you'll notice the counter in the bottom left of the page.


### Create a test for the hitcounter.

1. Add the following to the `ViewTest` class in `api/tests.py`

    ```python
    def test_hitcount(self):
        new_char = Character()
        new_char.name = 'name'
        new_char.img_url = 'url.jpg'
        new_char.save()

        self.assertEqual(Character.objects.first().hit_count, 0)

        resp = self.client.get('/name/test')
        self.assertEqual(Character.objects.first().hit_count, 1)

        resp = self.client.get('/name/test')
        self.assertEqual(Character.objects.first().hit_count, 2)
    ```

1. Run the tests and make sure they pass

    ```shell
    # vagrant ssh
    ./manage.py test
    ```

#### Test Challenge

Create a test that, given two Character objects, ensures the hit_counter increments only for the Character that is visited

### Create a review page

The last activity is to create a "review" page where we can see all the characters, sorted by view count.

1. Add the following to `api/urls.py`:

    ```python
    url(r'^metrics$', view='metrics', name='metrics'),
    ```

1. Add the following to `api/views.py`:

    ```python
    def metrics(request):
        context = {
            'characters' : Character.objects.order_by('-hit_count')
        }
        return render(request, 'api/metrics.html', context)
    ```

1. Create a new template at `api/templates/api/metrics.html`
    - You may find it helpful to use `api/templates/api/create.html` as a reference
    - The `style` block should contain the following:

        ```css
        table, th, td { border: 1px solid black; border-collapse: collapse; text-align: center;}
        ```

    - The `content` block should have this code:

        ```HTML+Django
        <h2>{% block "title" %}Metrics{% endblock %}</h2>

        <table>
            <tr>
                <th>Hit Count</th>
                <th>Character</th>
                <th>Image</th>
            </tr>
            {% for character in characters %}
            <tr>
                <td id="hits">{{ character.hit_count }}</td>
                <td id="name">{{ character.name }}</td>
                <td id="img"><img src="{{ character.img_url }}" style="height: 200px;" /></td>
            </tr>
            {% endfor %}
        </table>
        ```

1. You should now be able to view the overview page at [[http://localhost:8000/metrics]]

1. Add a link to the metrics page from `api/templates/api/khanaas_template.html` by changing the hit-count text to a link:

    ```HTML+Django
    <a href="{% url "api:metrics" %}">You are visitor number {{ hit_count }}</a>
    ```

1. Go to the kirk page, or your favorite character, and you'll notice the text in the bottom left is now a link to the metrics page.

Congratulations, you're done!  If you find any issues, or you have suggestions for improvement, please create a [issue](https://github.com/m3brown/khanaas-django/issues) in this Github repo.