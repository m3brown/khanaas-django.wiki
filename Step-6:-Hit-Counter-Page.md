Our last activity is to track how many times the different Character pages have been visited.  This is typically something you'd rely on something like Google Analytics for, so this is really just an excuse to showcase a few concepts:

- This gives us an opportunity for slightly more sophisticated handling of database records
- We want the metrics to be available only for administrators

# TODO create base.html template in an earlier activity

### Create a hit counter for each character

1. Add `hit_count` to the database model by adding this line below the img_url declaration in `api/models.py`:

    ```python
    hit_count = models.IntegerField(default=0)
    ```

1. Activate the new DB changes on our database

    ```shell
    vagrant ssh -c './manage.py makemigrations api'
    vagrant ssh -c './manave.py migrate'
    ```

1. Add the hit counter to our template `api/templates/api/khanaas_template.html`

    - Add the following at the end of the `<body>` section of `api/templates/api/khanaas_template.html`:

    ```html
    <div id='metrics' style="position: absolute; bottom: 0; padding: 1em;">
        You are visitor number {{ hit_count }}
    </div>
    ```

    - Add these styles to the `<style>` block to make it look decent:

    ```html
    <style>
        div#metrics { font-family:"Helvetica Neue",Helvetica,Arial,sans-serif; padding: 1em; color: white;}
    </style>
    ```

1. we want the counter to increment when a page is visited.  We can do that by adding the following lines in `get_character_view` in `api/views.py`:

    ```python
    # increment the hit counter
    character_obj.hit_count += 1
    character_obj.save()
    ```

1. Try visiting the kirk page, or another character you created, and you'll notice the counter in the bottom left of the page.

### Create a review page

1. Add the following to `api/views.py`:

    ```python
    def metrics(request):
        context = {
            'characters' : Character.objects.order_by('-hit_count')
        }
        return render(request, 'api/metrics.html', context)
    ```

1. Add the following to `api/urls.py`:

    ```python
    url(r'^metrics$', view='metrics', name='metrics'),
    ```

1. Create a new template at `api/templates/api/metrics.html`:
    - The `style` block should contain the following:
    ```html
    table, th, td { border: 1px solid black; border-collapse: collapse; text-align: center;}
    ```

    - The `content` block should have this code:
    ```html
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

### Make the metrics page require a login

1. Use login_required to restrict access to the `metrics` view in `api/views.py`:
    - Add `@login_required` the metrics function, so it looks like this:

    ```python
    @login_required
    def metrics(request):
        context = {
            'characters' : Character.objects.order_by('-hit_count')
        }
        return render(request, 'api/metrics.html', context)
    ```

    - You'll also need to import login_required at the top of `api/views.py`:

    ```python
    from django.contrib.auth.decorators import login_required
    ```

### Create a login page to redirect to if the user is not logged in

1. Create a new template for the login page, `api/templates/api/login.html`.  The `content` block should look like this:

    ```html
    <h2>{% block "title" %}Sign In{% endblock %}</h2>
    <form action="{% url "login" %}" method="post">{% csrf_token %}
        {{ form.as_p }}
        <input type="hidden" name="next" value="{{ next }}">
        <p><input type="submit" value="Sign In"></p>
    </form>
    ```

1. Add a url path for the login page in `khanaas/urls.py`:
    - Note: **not** `api/urls.py`

    ```python
    url(r'^accounts/', 'django.contrib.auth.views.login', {'template_name': 'api/login.html'}, name="login"),
    ```

1. Logout from the site.  The easiest way to do this is to go to [[http://localhost:8000/admin]] and click the logout button in the top right corner.

1. Go to [[http://localhost:8000/metrics]] and you should be redirected to a login page.  After logging back in, you should be redirected back to the metrics page.