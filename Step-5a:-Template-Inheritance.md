We've created two templates so far, `khanaas_template.html` and `create.html`.  Both of these templates look like regular html pages, with a few variables thrown in.  This isn't really making good use of the functionality Django Templates offer, so let's refactor the pages to use template inheritance.

### Create a base template to simplify the other templates

1. Create a new template file: `api/templates/api/base.html`

    ```HTML+Django
    <html>
        <head>
            <title>KhanAAS - {% block "title" %}Default Title{% endblock %}</title>

            {% comment %}
                Normally you'd use {% block %} to import your global CSS and JS in
                the base.html header.  For this example we're just using <style>
            {% endcomment %}
            <style>
                {% block "style" %}{% endblock %}
            </style>
        </head>

        <body background="{% block "body_background" %}{% endblock %}">
            {% comment %}
                Ideally you'd have some standard content in the base.html body, such
                as a header/menu before the content, or a footer after the content
            {% endcomment %}
            {% block "content" %}This is the body{% endblock %}
        </body>
    </html>
    ```
    - This template introduces a new feature called "blocks".  Another template can "extend" this base.html template and replace the content in some, all, or none of the blocks.

1. Backup/move the existing `api/templates/api/khanaas_template.html` to a new file.

1. Create a new `api/templates/api/khanaas_template.html` with this content:

    ```HTML+Django
    {% extends "api/base.html" %}

    {% block "title" %}{{ phrase }}{% endblock %}

    {% block "style" %}
        span#message { font-family:"Helvetica Neue",Helvetica,Arial,sans-serif; padding-left: .2em; font-weight: bold; color: white; font-size: 10em; display: inline-block; white-space: nowrap; }
        body { background-size: 100%; margin-top:40px; }
    {% endblock %}

    {% block "body_background" %}{{ img_url }}{% endblock %}

    {% block "content" %}
        <span id="message">{{ phrase|upper }} </span>
    {% endblock %}
    ```
    - The first thing you should notice is the top line stated that we're extending `api/base.html`
    - All of the content on the page has been refactored to fit inside the `{% block %}` elements we defined in the base.html

1. Now let's backup and refactor `api/templates/api/create.html`, which should look like this:

    ```HTML+Django
    {% extends "api/base.html" %}

    {% block "content" %}
    <h2>{% block "title" %}Create New Character{% endblock %}</h2>
    <form action="/create" method="post">
        {% csrf_token %}
        <table>
            {{ form.as_table }}
        </table>
        <input type="submit" value="Submit" />
    </form>
    {% endblock %}
    ```

    - We've completely decoupled the business logic from the layout.  For example, if we decided to add a footer to all of our pages, we only have to make a change to `base.html`
    - Note that the title block is defined inside the content block, so the same text can be used for the `<h2>` header here and the `<title>` block in base.html

**You're now ready for our last excercise: [[Step 6: Hit Counter Page]]**